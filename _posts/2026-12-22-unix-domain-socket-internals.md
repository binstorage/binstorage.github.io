---
layout: post
title: "Unix 도메인 소켓 연결의 내부 동작 — .sock 파일 경로에서 fd까지"
date: 2026-12-22
categories: [macOS]
description: "두 프로세스가 .sock 파일 경로 하나로 어떻게 연결되는지, XNU 커널 소스를 따라가며 정리한다. bind가 파일시스템에 소켓 vnode를 만들고 리슨 소켓을 매다는 과정, connect가 경로로 그 소켓을 찾아 서버 쪽 소켓을 새로 만들고 서로 연결하는 과정, accept가 새 fd를 발급하는 과정을 다룬다. lsof와 netstat 출력으로 실제 연결 쌍을 확인하는 방법, iOS App Group과 XPC와의 차이도 함께 정리한다."
---

AI 에이전트(Hermes)가 화면 제어 도구(cua-driver)를 쓰는 구조를 보다가 궁금한 점이 생겼다. 에이전트는 도구 프로세스를 자식으로 띄워 stdin/stdout으로 말하는데, 그 자식은 다시 **이미 떠 있는 별도의 데몬**과 통신한다. 부모·자식 관계도 아닌 두 프로세스가 어떻게 서로를 찾고, 어떻게 같은 연결을 공유하는가. iOS에서는 다른 프로세스와 파일을 공유하려면 같은 App Group이어야 했는데, 여기서는 그런 설정이 없었다.

답은 **Unix 도메인 소켓**이었다. 이 글은 그 연결이 커널 안에서 어떻게 만들어지는지를 XNU 소스(`apple-oss-distributions/xnu`)를 따라가며 정리한다.

## 1. 사례: 두 구간, 두 가지 통신 방식

실제로 돌고 있던 프로세스는 이렇다.

```
Hermes (python, PID 1419)
   │  ① stdin/stdout 파이프 (MCP JSON-RPC)
   ▼
cua-driver mcp     (PID 58506)   ← Hermes의 자식 프로세스
   │  ② Unix 도메인 소켓  ~/Library/Caches/cua-driver/cua-driver.sock
   ▼
cua-driver serve   (PID 58508)   ← 부모가 launchd(1)인 상주 데몬
```

`lsof`로 각 프로세스의 fd를 보면 두 구간의 방식이 다르다.

```
cua-driver mcp (58506)
  0  PIPE   ← stdin  (Hermes가 쓴다)
  1  PIPE   ← stdout (Hermes가 읽는다)
  2  PIPE   ← stderr
  9u unix   ->0x9fbf67d9aef88e34

cua-driver serve (58508)
  0,1,2  /dev/null             ← 데몬이라 표준 입출력이 비어 있다
  9u  unix  …/cua-driver.sock   ← 리슨 소켓
  10u unix  …/cua-driver.sock   ← mcp와 연결된 소켓
```

- **구간 ①은 파이프다.** 부모가 자식을 만들 때 파이프를 연결해 준다. 파이프는 fork할 때 fd가 상속되는 방식이라 **부모·자식 사이에서만** 쓸 수 있다.
- **구간 ②는 Unix 소켓이다.** `serve`는 누구의 자식도 아니다. 그래서 fd를 물려받을 방법이 없고, 대신 **파일 경로**로 서로를 찾는다.

이렇게 나눈 이유는 역할이 달라서다. MCP 클라이언트는 자식 하나를 띄워 파이프로 말하는 방식이 가장 단순하다. 반면 실제 작업(화면 캡처, 클릭)을 하는 쪽은 한 번 띄워서 계속 살려 두는 게 유리하다. 권한(TCC)을 앱 이름으로 받아야 하고, 상태를 유지해야 하고, 여러 클라이언트가 공유해야 하기 때문이다. `mcp`는 파이프를 소켓으로 바꿔 주는 중계기 역할만 한다.

그럼 "파일 경로로 찾는다"는 게 정확히 무슨 뜻인지 보자. 그 전에 fd부터 정리한다.

## 2. fd는 프로세스 안의 번호일 뿐이다

fd(file descriptor)는 **프로세스마다 따로 있는 표의 인덱스**다. XNU에서는 이렇게 이어진다.

```
프로세스 (proc)
  └─ p_fd.fd_ofiles[fd]  ──►  struct fileproc
                                 └─ fp_glob  ──►  struct fileglob
                                                     └─ fg_data  ──►  vnode / socket / …
```

- `fd_ofiles`는 프로세스의 열린 파일 표다. fd 번호는 이 배열의 인덱스다 (`kern_descrip.c`의 `p->p_fd.fd_ofiles[fd] = fp`).
- `fileglob`의 `fg_data`가 실제 커널 객체를 가리킨다. 주석 그대로 "vnode or socket or SHM or semaphore"다 (`file_internal.h`).
- `socket()`을 부르면 커널은 소켓 객체를 만들고, `falloc()`으로 빈 fd 칸을 할당해 그 소켓을 연결한다 (`uipc_syscalls.c`의 `socket_common`: `falloc(p, &fp, &fd)` → `fp_set_data(fp, so)`).

그래서 **다른 프로세스의 fd에 "접근"하는 일은 없다.** 위 사례에서 `mcp`의 fd 9와 `serve`의 fd 9는 번호만 같을 뿐 전혀 다른 표의 다른 칸이다. 두 프로세스는 각자 자기 fd를 받고, 커널이 그 뒤에 있는 **소켓 객체 둘을 서로 연결**해 준다. 이 연결 과정이 핵심이다.

## 3. 서버: socket → bind → listen

서버(`serve`)가 하는 일은 세 단계다.

```c
int s = socket(AF_UNIX, SOCK_STREAM, 0);

struct sockaddr_un addr = { .sun_family = AF_UNIX };
strlcpy(addr.sun_path, "/Users/me/Library/Caches/app/app.sock", sizeof(addr.sun_path));
bind(s, (struct sockaddr *)&addr, sizeof(addr));

listen(s, SOMAXCONN);
```

### bind: 파일시스템에 소켓 파일을 만들고 소켓을 매단다

`bind()`는 커널의 `unp_bind()`(`uipc_usrreq.c`)로 들어간다. 하는 일을 순서대로 보면 이렇다.

1. 경로를 `namei()`로 **CREATE 모드로 조회**한다.
2. 그 경로에 이미 무언가가 있으면 **`EADDRINUSE`** 로 실패한다.
3. 디렉터리에 파일을 추가할 권한이 있는지 검사한다 (`vnode_authorize(dvp, …, KAUTH_VNODE_ADD_FILE, …)`).
4. **타입이 `VSOCK`인 vnode를 새로 만든다** (`VATTR_SET(&va, va_type, VSOCK)` → `vn_create()`). 권한 비트는 `ACCESSPERMS & ~umask`다.
5. **그 vnode에 이 소켓을 매단다**: `vp->v_socket = unp->unp_socket`.

5번이 핵심이다. 디스크에 생기는 `.sock` 파일은 데이터를 담는 파일이 아니다. 커널 안의 vnode가 **"이 경로로 오면 이 소켓으로 연결하라"는 포인터(`v_socket`)를 들고 있는 이름표**다. `ls -l`로 보면 첫 글자가 `s`로 나온다.

```
srw-------  1 pribit  staff  0  cua-driver.sock
```

크기가 0인 것도 같은 이유다. 이 파일을 통해 데이터가 오가지 않는다.

### listen: 접속을 받겠다고 표시한다

`listen()`은 소켓에 `SO_ACCEPTCONN` 옵션을 켜서 접속 요청을 받을 수 있는 상태로 만든다. Unix 소켓에서는 여기에 하나가 더 있다. `unp_listen()`이 **서버 프로세스의 자격증명(uid, gid 등)을 이때 저장해 둔다** (`cru2x(safecred, &unp->unp_peercred)`, `UNP_HAVEPCCACHED`). 나중에 클라이언트가 "내가 연결한 상대가 누구인가"를 물을 때 이 값을 돌려준다.

## 4. 클라이언트: connect가 경로로 소켓을 찾는 과정

클라이언트(`mcp`)는 경로만 알고 있다.

```c
int c = socket(AF_UNIX, SOCK_STREAM, 0);
connect(c, (struct sockaddr *)&addr, sizeof(addr));   // 같은 경로
```

`connect()`는 커널의 `unp_connect()`로 들어간다. 이 함수가 "경로 → 서버 소켓"을 찾아가는 과정이 이 글의 질문에 대한 답이다.

```
connect("…/cua-driver.sock")
  │
  ├─ ① namei(LOOKUP)              경로를 따라가 vnode를 찾는다
  │                                 (없으면 ENOENT)
  ├─ ② vp->v_type == VSOCK ?       소켓 파일인가
  │                                 (아니면 ENOTSOCK)
  ├─ ③ vnode_authorize(WRITE_DATA) 이 파일에 쓰기 권한이 있는가
  │                                 (없으면 EACCES)
  ├─ ④ so2 = vp->v_socket          vnode에 매달린 리슨 소켓을 꺼낸다
  │                                 (비어 있으면 ECONNREFUSED)
  ├─ ⑤ so2에 SO_ACCEPTCONN ?       listen 중인가
  │     so3 = sonewconn(so2)        서버 쪽에 새 소켓을 하나 만든다
  │                                 (안 되면 ECONNREFUSED)
  ├─ ⑥ 자격증명 기록                클라이언트 자격증명 → so3에
  │                                 서버 자격증명(listen 때 저장) → 클라이언트 소켓에
  └─ ⑦ unp_connect2(so, so3)       두 소켓이 서로를 가리키게 연결
```

하나씩 보면 이렇다.

**① 경로 조회.** 일반 파일을 열 때와 똑같은 `namei()`다. 그래서 심볼릭 링크도 따라가고(`FOLLOW`), 경로 중간 디렉터리의 실행 권한 검사도 똑같이 받는다.

**② 타입 확인.** 찾은 vnode가 `VSOCK`이 아니면 `ENOTSOCK`이다. 같은 경로에 일반 파일을 만들어 두고 connect하면 이 에러가 난다.

**③ 쓰기 권한.** `vnode_authorize(vp, NULL, KAUTH_VNODE_WRITE_DATA, ctx)`. **소켓에 접속하려면 그 소켓 파일에 쓰기 권한이 있어야 한다.** 위 사례의 파일은 `srw-------`이라 소유자만 접속할 수 있다. 결국 Unix 소켓의 1차 접근 제어는 **평범한 파일 권한**이다.

**④ 리슨 소켓 꺼내기.** bind 때 매단 `vp->v_socket`을 꺼낸다. 이게 "경로로 상대를 찾는다"의 실체다. 경로는 **커널 안의 리슨 소켓을 찾기 위한 주소록**이고, 실제로 붙는 대상은 그 vnode가 가리키는 소켓 객체다.

**⑤ 서버 쪽 새 소켓.** 클라이언트가 리슨 소켓 자체에 붙는 게 아니다. `sonewconn()`(`uipc_socket2.c`)이 리슨 소켓을 본떠 **서버 쪽 소켓(so3)을 새로 만든다**. 리슨 소켓은 계속 다음 접속을 기다리는 용도로 남는다. 새 소켓은 리슨 소켓의 대기 큐에 들어간다. 큐가 `so_qlimit`(listen의 backlog)을 넘으면 만들지 못하고 `ECONNREFUSED`가 된다.

**⑥ 자격증명.** 커널은 연결 시점에 **클라이언트의 자격증명을 서버 쪽 소켓(so3)에 복사**하고, **listen 때 저장해 둔 서버의 자격증명을 클라이언트 소켓에 복사**한다. 그래서 양쪽 모두 `getpeereid()`나 `getsockopt(LOCAL_PEERCRED)`로 "상대가 어떤 uid인가"를 알 수 있다. `LOCAL_PEERPID`로 상대 PID도 얻을 수 있다. 파일 권한 다음 단계의 검사를 서버가 직접 하고 싶을 때 쓰는 값이다.

**⑦ 서로 연결.** `unp_connect2()`가 두 소켓의 제어 블록(`unpcb`)이 서로를 가리키게 만든다.

```c
unp->unp_conn  = unp2;   // 클라이언트 → 서버 쪽 소켓
unp2->unp_conn = unp;    // 서버 쪽 소켓 → 클라이언트
```

그리고 `soisconnected()`가 서버 쪽 소켓을 **완료 큐(`so_comp`)로 옮기고 리슨 소켓을 깨운다**(`sorwakeup(head)`). 이제 서버의 `accept()`가 이 소켓을 가져갈 수 있다.

이후 클라이언트가 `write()`하면 커널은 `unp_conn`을 따라가 **상대 소켓의 수신 버퍼에 바로 데이터를 넣는다.** 네트워크 스택도, 파일도 거치지 않는다.

## 5. 서버: accept가 새 fd를 발급한다

서버의 `accept()`(`uipc_syscalls.c`의 `accept_nocancel`)는 이렇게 동작한다.

1. 리슨 소켓에 `SO_ACCEPTCONN`이 있는지 확인한다.
2. 완료 큐 `so_comp`가 비어 있으면 잠들어 기다린다. 4장의 ⑦에서 깨운 게 바로 이 대기다.
3. 큐에서 소켓 하나를 꺼낸다 (`TAILQ_FIRST(&head->so_comp)` → `TAILQ_REMOVE`).
4. **`falloc()`으로 서버 프로세스에 새 fd를 할당**하고 그 소켓을 연결한다 (`fp_set_data(fp, so)`).

정리하면 한 번의 연결에서 소켓 객체는 셋, fd는 둘이 생긴다.

| 소켓 | 만든 곳 | 가진 프로세스의 fd |
|---|---|---|
| 리슨 소켓 | 서버의 `socket()` + `bind()` + `listen()` | 서버 fd 9 |
| 클라이언트 소켓 | 클라이언트의 `socket()` | 클라이언트 fd 9 |
| 서버 쪽 연결 소켓 | 커널의 `sonewconn()` (connect 도중) | 서버 fd 10 (`accept()`가 발급) |

## 6. 직접 확인하기: lsof와 netstat

### lsof: 프로세스별로 열린 소켓

```bash
lsof -U -a -p 58506    # -U: Unix 소켓만, -a: 조건 AND, -p: 이 PID만
lsof -U -a -p 58508
```

```
COMMAND     PID   USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
cua-drive 58506 pribit    9u  unix 0xb8cd472f5a30401d      0t0      ->0x9fbf67d9aef88e34

cua-drive 58508 pribit    9u  unix 0xd8d1567377f0e551      0t0      /Users/pribit/Library/Caches/cua-driver/cua-driver.sock
cua-drive 58508 pribit   10u  unix 0x9fbf67d9aef88e34      0t0      /Users/pribit/Library/Caches/cua-driver/cua-driver.sock
```

| 열 | 뜻 |
|---|---|
| `FD` | 그 프로세스 안의 fd 번호. `u`는 읽기/쓰기 |
| `DEVICE` | 이 소켓을 식별하는 커널 객체 값 |
| `NAME` | `->0x…`면 **연결된 상대의 값**, 경로면 그 소켓이 묶인 이름 |

`mcp` fd 9가 가리키는 상대 `0x9fbf…`가 `serve` fd 10의 `DEVICE`와 같다. **두 fd가 한 연결의 양 끝**이라는 뜻이다. `serve` fd 10에도 경로가 보이는 이유는 4장의 ⑤에서 본 것처럼, `sonewconn()`으로 만든 소켓이 리슨 소켓의 주소를 복사해 갖기 때문이다 (`unp3->unp_addr = dup_sockaddr(unp2->unp_addr)`).

### netstat: 커널의 Unix 소켓 표

`lsof`는 프로세스 기준이다. `netstat`은 커널이 가진 Unix 소켓 전체 표를 보여 줘서 양쪽을 한 번에 대조할 수 있다.

```bash
netstat -f unix -n | grep -E "9fbf|b8cd|d8d1"
```

```
Address          Type   Inode             Conn             Addr
9fbf67d9aef88e34 stream 0                 b8cd472f5a30401d …/cua-driver.sock   ← serve fd 10
b8cd472f5a30401d stream 0                 9fbf67d9aef88e34                     ← mcp fd 9
d8d1567377f0e551 stream 8c49a325afcbe33f  0                …/cua-driver.sock   ← serve fd 9 (리슨)
```

- `9fbf…`의 `Conn`은 `b8cd…`이고, `b8cd…`의 `Conn`은 `9fbf…`다. 4장 ⑦의 `unp_conn` 두 줄이 그대로 보이는 것이다.
- `d8d1…`은 `Inode`가 있고(파일시스템의 vnode에 묶임) `Conn`이 0이다(상대 없음). 이게 리슨 소켓이다.

### 이 주소값의 정체

이 16진수 값은 소켓의 제어 블록(`unpcb`) 주소에서 나온 것이다. 다만 커널 주소를 그대로 노출하지 않으려고 **해시한 값**을 내보낸다. `socket_info.c`에서 연결 상대 값은 `unsi_conn_pcb = VM_KERNEL_ADDRHASH(unp->unp_conn)`, 자기 값은 `soi_pcb = VM_KERNEL_ADDRHASH(so->so_pcb)`다. 실제 주소는 아니지만 같은 객체는 항상 같은 값으로 나오기 때문에 짝을 맞추는 데는 충분하다.

나머지 fd(6~8)는 `6u`와 `8u`가 같은 값이고 `7u`와 서로를 가리킨다. 프로세스가 자기 자신과 만든 `socketpair()`로, 비동기 런타임이 내부 스레드를 깨우는 용도로 보인다. 프로세스 간 통신과는 관계없다.

## 7. 경로가 주소록이라서 생기는 동작

4장에서 본 구조를 알면 Unix 소켓의 흔한 현상들이 설명된다.

**서버가 죽은 뒤에도 `.sock` 파일은 남는다.** 소켓이 닫히면 커널은 vnode의 `v_socket`을 비운다 (`unp_detach()`의 `unp->unp_vnode->v_socket = NULL`). 하지만 파일 자체는 지우지 않는다. 이 상태에서 클라이언트가 connect하면 ① ② ③은 통과하고 ④에서 `v_socket`이 비어 있어 **`ECONNREFUSED`** 가 된다. "파일은 있는데 연결이 거부된다"는 이 상황이다.

**서버가 다시 시작할 때 먼저 `unlink()`하는 이유.** 남은 파일이 있으면 3장의 bind가 `EADDRINUSE`로 실패한다. 그래서 Unix 소켓 서버들은 보통 bind 전에 같은 경로의 파일을 지운다. 다만 이러면 다른 서버 인스턴스가 이미 떠 있는 경우에도 그 파일을 지워 버린다. 그래서 pid 파일을 옆에 두거나(사례의 도구도 소켓 옆에 `cua-driver.pid`를 둔다) 먼저 connect를 시도해 보는 식으로 기존 서버가 살아 있는지 확인한 뒤 지우는 방법을 함께 쓴다.

**연결된 뒤에는 파일을 지워도 통신이 계속된다.** 연결은 ⑦의 `unp_conn` 포인터로 유지된다. 파일 경로는 ④에서 리슨 소켓을 찾을 때만 쓰인다. 파일을 지우면 **새 연결만 못 들어온다.**

**경로 길이 제한.** `sockaddr_un`의 `sun_path`는 macOS에서 104바이트다 (`sys/un.h`). 깊은 경로에 소켓을 만들 수 없는 이유다.

## 8. iOS App Group과 무엇이 다른가

iOS에서 앱과 익스텐션이 파일을 공유하려면 같은 App Group을 선언하고 공유 컨테이너(`group.…`)를 써야 한다. Unix 소켓도 마찬가지다. 그런데 사례에서는 아무 설정 없이 연결됐다. 차이는 **샌드박스**다.

4장의 connect 흐름에서 경로 검사는 두 겹이다.

- **③ 파일 권한** (`vnode_authorize`): uid와 파일 모드 비트로 판단한다.
- **MAC 정책 훅**: `unp_connect()`에는 `mac_vnode_check_uipc_connect()`, `unp_bind()`에는 `mac_vnode_check_uipc_bind()` 호출이 있다. App Sandbox 같은 MAC 정책은 이런 훅에서 "이 프로세스가 이 경로의 소켓에 붙어도 되는가"를 추가로 판단한다.

| | iOS 앱 / 샌드박스 macOS 앱 | 사례의 두 프로세스 |
|---|---|---|
| 샌드박스 | 켜짐. 자기 컨테이너 밖 경로는 정책이 막는다 | 꺼짐. 코드 서명 entitlement에 `com.apple.security.app-sandbox`가 없다 |
| 소켓 파일을 둘 수 있는 곳 | 양쪽 모두 접근이 허용된 곳 = **App Group 공유 컨테이너** | 사용자 권한이 닿는 곳 어디든 (`~/Library/Caches/…`) |
| 접근 조건 | 같은 App Group entitlement (같은 Team ID) + 파일 권한 | 같은 uid + 파일 권한 |

그러니까 App Group이 필요한 이유는 소켓 자체의 규칙 때문이 아니다. **샌드박스가 컨테이너 밖 경로를 막기 때문에, 양쪽이 모두 볼 수 있는 경로를 만들어 주는 장치**가 App Group이다. 샌드박스를 켠 macOS 앱도 소켓 파일을 `~/Library/Group Containers/<TeamID>.<group>/` 안에 둬야 하는 이유가 같다.

샌드박스가 없다고 무엇이든 되는 것은 아니다. 사례의 도구는 소켓 통신은 자유롭게 하지만, 화면 캡처나 다른 앱 조작처럼 민감한 기능은 **TCC**(개인정보 보호 권한)가 따로 막는다. 그래서 그 기능을 쓰는 데몬을 별도 앱 번들로 띄워 앱 이름으로 권한을 받는다.

## 9. XPC와 비교

macOS의 다른 대표적인 IPC인 XPC는 [XPC 연결의 내부 동작]({% post_url 2026-09-08-xpc-connection-internals %})에서 다뤘다. 상대를 찾는 방법이 가장 큰 차이다.

| | Unix 도메인 소켓 | XPC |
|---|---|---|
| 상대를 찾는 방법 | **파일 경로** → vnode의 `v_socket` | **서비스 이름** → launchd가 Mach 포트를 돌려준다 |
| 이름을 등록하는 곳 | 파일시스템 (`bind`) | launchd (`bootstrap_check_in`) |
| 서버가 없을 때 | `ECONNREFUSED` (파일만 남은 경우) | launchd가 서버를 on-demand로 실행할 수 있다 |
| 접근 제어 | 파일 권한 + MAC 정책, 연결 후 `LOCAL_PEERCRED`로 상대 확인 | 서비스 등록 범위, 연결 후 audit token·코드 서명으로 상대 확인 |
| 데이터 경로 | 커널 소켓 버퍼 (바이트 스트림) | Mach 메시지 (구조화된 메시지) |
| 이식성 | POSIX라 Linux 등에서도 동일 | Apple 플랫폼 전용 |

사례의 도구가 XPC 대신 Unix 소켓을 쓴 이유는 추측이지만, 같은 코드로 Windows·Linux까지 지원하는 도구라는 점과 관계가 있을 것이다. 바이너리 안에 Windows(UIA)와 Linux(AT-SPI) 구현도 함께 들어 있다.

## 10. 정리

| 단계 | 호출 | 커널에서 일어나는 일 | 실패할 때 |
|---|---|---|---|
| 소켓 생성 | `socket()` | 소켓 객체 생성, `falloc()`으로 fd 할당 | `EMFILE` |
| 이름 붙이기 | `bind(path)` | `VSOCK` vnode 생성, `vp->v_socket = so` | 파일이 이미 있으면 `EADDRINUSE` |
| 대기 | `listen()` | `SO_ACCEPTCONN` 켜기, 서버 자격증명 저장 | — |
| 접속 | `connect(path)` | `namei`로 vnode 조회 → 타입·쓰기 권한 확인 → `v_socket`으로 리슨 소켓 → `sonewconn`으로 서버 쪽 소켓 생성 → `unp_conn` 상호 연결 | `ENOENT` / `ENOTSOCK` / `EACCES` / `ECONNREFUSED` |
| 수락 | `accept()` | 완료 큐에서 꺼내 `falloc()`으로 새 fd 할당 | — |
| 통신 | `read()`/`write()` | `unp_conn`을 따라 상대 소켓 버퍼에 직접 적재 | — |

- `.sock` 파일은 데이터가 지나가는 통로가 아니라 **리슨 소켓을 찾기 위한 이름표**다.
- fd는 프로세스마다 따로 있는 번호다. 두 프로세스는 각자 fd를 받고, 커널이 그 뒤의 소켓 객체를 서로 연결한다.
- 누가 접속할 수 있는지는 **소켓 파일의 쓰기 권한**과 MAC 정책(샌드박스)이 정한다. iOS의 App Group은 샌드박스 안에서 양쪽이 볼 수 있는 경로를 만들어 주는 장치다.
- 실제 연결은 `lsof -U`의 `->` 값과 `netstat -f unix`의 `Conn` 열로 짝을 맞춰 확인할 수 있다.
