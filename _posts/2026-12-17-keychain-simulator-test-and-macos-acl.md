---
layout: post
title: "키체인이 안 되는 두 가지 경우 — iOS 시뮬레이터 패키지 테스트의 -34018과 macOS 최초 실행 시 암호 요구"
date: 2026-12-17
categories: [iOS, macOS]
description: "Swift Package 유닛 테스트를 iOS 시뮬레이터에서 돌리면 키체인 저장·조회·삭제가 모두 실패하고, macOS 앱은 처음 실행할 때 키체인 암호를 묻는다. 두 현상의 원인을 코드 서명 entitlement와 macOS의 두 가지 키체인 구현(파일 기반 / Data Protection), ACL과 파티션 개념으로 설명하고, 키체인 추상화와 의존성 주입, kSecUseDataProtectionKeychain으로 해결한 과정을 정리한다. Data Protection 키체인으로 옮긴 뒤 RSA 키 저장이 실패한 문제를 시스템 로그로 추적해 키 생성 속성까지 고친 과정과, 항목이 실제로 저장되는 위치도 함께 다룬다."
---

같은 키체인 코드를 iOS와 macOS 모듈에서 쓰다가 서로 다른 두 문제를 만났다.

1. **iOS**: Swift Package의 유닛 테스트를 시뮬레이터에서 돌리면 `SecItemAdd`, `SecItemCopyMatching`, `SecItemDelete`가 전부 실패한다.
2. **macOS**: 앱을 처음 실행하면 키체인 접근 팝업이 뜨고 암호를 요구한다.

둘 다 키체인 쿼리 자체는 문제가 없었다. 원인은 **어떤 프로세스가 어떤 키체인에 접근하는가**였다.

대상 코드는 RSA 키쌍과 AES 키·IV를 키체인에 저장하는 Store 두 개다.

```swift
// AES 키·IV: kSecClassGenericPassword
let addQuery: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrAccount as String: tag,
    kSecValueData as String: data
]

// RSA 키: kSecClassKey
let addQuery: [String: Any] = [
    kSecClass as String: kSecClassKey,
    kSecAttrApplicationTag as String: tag.data(using: .utf8)!,
    kSecValueRef as String: key
]
```

---

## 1. iOS 시뮬레이터: 패키지 테스트에서 키체인이 안 되는 이유

### 증상

`Package.swift`의 `.testTarget`을 iOS 시뮬레이터에서 실행하면 키체인 호출이 모두 `-34018`을 반환한다.
`-34018`은 `errSecMissingEntitlement`다. 이름 그대로 **호출한 프로세스에 키체인을 쓸 entitlement가 없다**는 뜻이다.

코드에는 이런 주석이 남아 있었다.

```swift
// kSecAttrAccessible 제거 - 시뮬레이터 -34018 에러 해결
```

`kSecAttrAccessible`은 "기기가 잠겼을 때도 읽을 수 있는가" 같은 **접근 시점**을 정하는 속성이다. 누가 접근할 수 있는지와는 관계가 없다.
그래서 이 속성을 빼도 `-34018`은 사라지지 않는다. 앱에 붙여 실행했을 때 동작했던 이유는 앱이 서명되어 있어서였다.

### 키체인은 프로세스의 코드 서명을 본다

iOS 키체인은 항목을 **access group** 단위로 나눈다. 프로세스가 어떤 group에 접근할 수 있는지는 코드 서명에 들어 있는 entitlement로 정해진다.

| entitlement | 역할 |
|---|---|
| `application-identifier` | `<TeamID>.<BundleID>`. 별도 설정이 없으면 이 값이 기본 access group이 된다 |
| `keychain-access-groups` | 추가로 접근할 group 목록. 같은 팀의 앱끼리 키체인을 공유할 때 쓴다 |

앱 타깃은 Xcode가 빌드할 때 이 entitlement를 넣어 서명한다. 시뮬레이터용 빌드도 마찬가지다.
키체인 데몬은 `SecItem*` 요청이 오면 호출한 프로세스의 entitlement를 확인하고, 없으면 `-34018`로 거절한다.

### SPM 테스트는 entitlement가 없는 프로세스에서 돈다

Swift Package의 `.testTarget`은 이 조건을 갖추지 못한다.

```
앱 타깃의 Unit Test (Host Application 지정)
  앱 프로세스 (entitlement 있음)
   └─ 테스트 번들이 앱 안에 주입되어 실행  → 키체인 OK

Swift Package의 .testTarget
  xctest 러너 프로세스 (entitlement 없음)
   └─ .xctest 번들을 로드해서 실행          → -34018
```

- Host Application이 없다. 패키지 테스트는 앱 안이 아니라 시뮬레이터의 xctest 러너에 번들로 로드되어 실행된다.
- entitlement를 지정할 방법이 없다. `Package.swift`에는 entitlements 파일이나 팀 서명, host app을 설정하는 항목이 없다.

키체인에 저장하지 않는 API는 문제없이 동작한다.
`SecKeyCreateRandomKey`로 RSA 키를 만들거나 `SecKeyCreateDecryptedData`로 복호화하는 건 되고, **키체인에 넣고 꺼내는 Store만 실패한다면** 이 원인이 맞다.

### 해결 방법 고르기

| 방법 | 장단점 |
|---|---|
| 앱 프로젝트에 Host Application이 있는 테스트 타깃을 만든다 | 실제 키체인을 검증할 수 있다. 대신 패키지 단독 테스트가 아니게 된다 |
| entitlement가 없으면 `XCTSkip`으로 건너뛴다 | 임시방편이다. 테스트가 아무것도 검증하지 않는다 |
| **키체인을 프로토콜로 추상화하고 테스트에서 메모리 구현을 주입한다** | 패키지 단독으로 테스트할 수 있다. 암호화 로직은 실제 코드가 그대로 실행된다 |

세 번째를 택했다. 이때 **어느 계층을 추상화할지**가 중요하다.

- `SecItem*` 함수 자체를 감싸면 Mock이 쿼리 딕셔너리를 해석해야 한다. Mock이 복잡해지고 Mock 자체에서 버그가 나기 쉽다.
- 암호화를 담당하는 상위 프로토콜(키 생성, 암복호화)을 Mock하면, 서버와 실제로 핸드셰이크하는 테스트에서 Mock이 진짜 RSA·AES 연산을 해야 한다. 결국 실제 구현을 복사한 코드가 된다.
- **"저장 / 조회 / 삭제" 수준**으로 감싸면 바뀌는 건 키를 어디에 두느냐뿐이다. Store의 태그 조합과 실제 암복호화 로직은 테스트에서 그대로 실행된다.

### KeychainStorage 프로토콜

```swift
public protocol KeychainStorage: Sendable {
    // Data (kSecClassGenericPassword)
    func data(forAccount account: String) -> Data?
    func setData(_ data: Data, forAccount account: String)
    func removeData(forAccount account: String)

    // SecKey (kSecClassKey)
    func key(forTag tag: String, keyClass: CFString) -> SecKey?
    func setKey(_ key: SecKey, forTag tag: String)
    func removeKey(forTag tag: String)
}
```

SecKey를 Data로 바꾸지 않고 그대로 받는다. 실제 구현은 지금처럼 `kSecClassKey`로 저장하고, 메모리 구현은 SecKey 참조를 들고 있으면 된다.
`SecKeyCreateRandomKey`로 만든 키는 키체인에 넣지 않아도 메모리에서 바로 쓸 수 있는 객체다.

구현은 두 개다.

```
              KeychainStorage (protocol)
               ▲                    ▲
               │                    │
        SystemKeychain       InMemoryKeychain
        (실제 키체인, 앱)       (테스트 전용)
```

`SystemKeychain`은 각 Store 안에 있던 `SecItem*` 호출 코드를 쿼리 그대로 옮겨 한 타입에 모은 것이다. 키체인 동작은 하나도 바뀌지 않는다.

`InMemoryKeychain`은 딕셔너리 두 개에 저장한다.

```swift
final class InMemoryKeychain: KeychainStorage, @unchecked Sendable {
    private let lock = NSLock()
    private var dataItems: [String: Data] = [:]
    private var keyItems: [String: SecKey] = [:]

    func data(forAccount account: String) -> Data? {
        lock.withLock { dataItems[account] }
    }
    func setData(_ data: Data, forAccount account: String) {
        lock.withLock { dataItems[account] = data }
    }
    // removeData, key, setKey, removeKey도 같은 방식
}
```

- `Sendable`을 요구하는 프로토콜이고 클래스에 가변 상태가 있다. 그래서 lock으로 보호하고 `@unchecked Sendable`로 표시한다. `Mutex`는 iOS 18부터라 배포 타깃에 따라 쓸 수 없다.
- public 키와 private 키는 태그가 이미 다르다(`.public`, `.private`). 그래서 `keyClass`는 무시해도 된다.
- 실제 키체인과 달리 앱을 다시 실행하면 사라지고, 같은 인스턴스를 받은 Store끼리만 값을 공유한다. 테스트마다 새로 만들면 테스트 간 상태가 섞이지 않는다.

### 의존성 주입: 생성자 + 기본값

```swift
public struct AESStore {
    private let keychain: KeychainStorage

    public init(dataIdentifier: String = "com.example.encryption",
                keychain: KeychainStorage = SystemKeychain()) {
        // ...
        self.keychain = keychain
    }

    public var iv: Data? {
        get { keychain.data(forAccount: ivTag) }
        set {
            if let data = newValue { keychain.setData(data, forAccount: ivTag) }
            else { keychain.removeData(forAccount: ivTag) }
        }
    }
}
```

Store를 쓰는 actor도 같은 키체인 인스턴스를 두 Store에 넘긴다.

```swift
actor CryptorProtocolData {
    private var aesStore: AESStore
    private var rsaStore: RSAKeyStore

    init(keychain: KeychainStorage = SystemKeychain()) {
        self.aesStore = AESStore(dataIdentifier: "com.example.aes.store", keychain: keychain)
        self.rsaStore = RSAKeyStore(keyIdentifier: "com.example.rsa.store", keychain: keychain)
    }
}
```

최상위 타입은 public init을 그대로 두고, 주입용 init을 internal로 추가한다. `@testable import`로 테스트에서만 접근한다.

```swift
public init() {
    self.init(cryptorProtocolData: CryptorProtocolData())
}

init(cryptorProtocolData: CryptProtocolData) {
    self.cryptorProtocolData = cryptorProtocolData
    // ...
}
```

- 인자 없이 호출하면 기본값인 `SystemKeychain`이 들어간다. 앱 쪽 호출 코드는 바꿀 필요가 없다.
- 테스트에서는 `CryptorProtocolData(keychain: InMemoryKeychain())`를 넘긴다.
- 주입 지점을 키체인이 아니라 상위 프로토콜로 둔 이유가 있다. 내부 모듈 타입이 public API에 노출되지 않고, 나중에 암호화 계층 전체를 Mock으로 바꿀 때도 같은 init을 쓸 수 있다.

테스트 타깃은 프로토콜이 있는 모듈을 직접 import해야 하므로 의존성을 추가한다.

```swift
.testTarget(
    name: "NetworkModuleTests",
    dependencies: ["NetworkModule", "CryptoStorage"]   // 프로토콜이 있는 내부 타깃 추가
),
```

### 결과

서버 없이 도는 테스트 5개를 추가해 시뮬레이터(iOS 18.0)에서 확인했다.

- AES 키 저장 후 `resetKeys`로 삭제
- AES 암호화 → 복호화 왕복
- 키 없이 암호화하면 에러
- RSA 공개키 암호화 → 저장된 개인키로 복호화 왕복
- 키 삭제 후 RSA 복호화하면 에러

```
Executed 5 tests, with 0 failures (0 unexpected)
** TEST SUCCEEDED **
```

참고로 패키지의 배포 타깃보다 낮은 iOS 버전의 시뮬레이터는 `xcodebuild`가 destination에서 제외한다. 배포 타깃이 17.4라면 17.0이나 17.2 시뮬레이터로는 테스트를 실행할 수 없다.

---

## 2. macOS: 처음 실행할 때 키체인 암호를 요구하는 이유

macOS 모듈도 같은 구조로 바꿨다. 이 모듈은 Store가 `throws` 기반이었기 때문에 프로토콜도 `throws`로 정의했고, 메모리 구현에 에러를 주입하는 옵션을 넣었다.

그런데 macOS에서는 테스트보다 실제 사용자 환경에서 더 큰 문제가 있었다. **앱을 처음 실행하면 키체인 팝업이 뜨고 암호를 요구한다.**
이유를 알려면 macOS의 키체인이 하나가 아니라는 것부터 봐야 한다.

### macOS에는 키체인 구현이 두 개 있다

| | 파일 기반 키체인 | Data Protection 키체인 |
|---|---|---|
| 형태 | `~/Library/Keychains/login.keychain-db` 같은 파일 | iOS와 같은 구현 (macOS 10.15부터 `SecItem` API로 사용) |
| 접근 제어 | **항목마다 ACL**, 파티션 목록 | **access group**과 코드 서명 entitlement |
| 잠금 | 키체인 파일 단위로 잠기고 풀림. 로그인 암호로 풀림 | 사용자 로그인 세션과 함께 풀림 |
| 사용자에게 묻는가 | 묻는다 (허용 팝업, 키체인 암호) | 묻지 않는다. entitlement가 없으면 `-34018` |
| `SecItem*`에서 선택하는 법 | 기본값 | `kSecUseDataProtectionKeychain: true` (또는 `kSecAttrSynchronizable: true`) |

핵심은 마지막 줄이다. macOS에서는 **아무것도 지정하지 않으면 `SecItem*`가 파일 기반 키체인으로 간다.**
iOS 코드를 그대로 가져와 macOS에서 쓰면 쿼리가 같아도 전혀 다른 키체인에 저장된다.

`kSecAttrAccessGroup`이나 `kSecAttrAccessible`을 지정해도 Data Protection 키체인으로 가지 않는다. 이 속성들은 Data Protection 키체인의 개념이고, 파일 기반 키체인은 이것들로 접근을 제어하지 않는다.

### 파일 기반 키체인의 접근 원리: ACL

파일 기반 키체인의 각 항목에는 **access 객체**(`SecAccess`)가 붙어 있다. access 객체는 ACL 항목 여러 개로 이루어진다.

```
키체인 항목 "com.example.aes.store.data"
 └─ SecAccess
     ├─ ACL 항목 1
     │   ├─ 허용 작업 (authorization): decrypt  ← 값 읽기
     │   ├─ 신뢰하는 앱 목록: [ 이 항목을 만든 앱 ]   ← 코드 서명 요구사항으로 식별
     │   └─ 신뢰 목록에 없는 앱이 요청하면: 사용자에게 확인
     ├─ ACL 항목 2
     │   ├─ 허용 작업: ACL 변경
     │   └─ 조건: 키체인 암호 필요
     └─ ...
 └─ 파티션 목록: [ "teamid:ABCDE12345" ]
```

- **허용 작업**: 값 읽기(decrypt), 삭제, 키로 서명, ACL 변경 같은 작업 단위로 따로 정한다.
- **신뢰하는 앱 목록**: 기본값은 항목을 만든 앱 하나다. 앱은 경로가 아니라 **코드 서명의 지정 요구사항**(designated requirement)으로 식별한다. 그래서 서명이 같으면 앱을 업데이트해도 같은 앱으로 본다.
- **확인 방식**: 목록에 없는 앱이 요청하면 "〈앱〉이(가) 키체인에 저장된 '〈항목〉' 기밀 정보를 사용하려고 합니다" 팝업이 뜬다. "항상 허용"을 누르면 그 앱이 ACL에 추가된다. ACL을 바꾸는 작업이라 키체인 암호를 묻는다.

### 파티션: macOS 10.12부터 추가된 한 겹

ACL 위에 **파티션 목록**이 하나 더 있다. 항목을 만든 앱의 서명 주체가 들어간다.

| 서명 | 파티션 ID 예 |
|---|---|
| 팀 인증서로 서명 (Developer ID, Apple Development) | `teamid:<TeamID>` |
| Apple 바이너리 | `apple:` 또는 `apple-tool:` |
| ad-hoc 서명 / 서명 없음 | `cdhash:<해시>` (바이너리마다 바뀜) |

ACL에서 허용된 앱이라도 **파티션이 다르면 키체인 암호를 요구한다.**
ad-hoc 서명(Sign to Run Locally)으로 빌드하면 빌드할 때마다 cdhash가 바뀐다. 그래서 개발 중에 빌드할 때마다 암호를 묻는 일이 생긴다.

### 그래서 암호를 묻는 경우

파일 기반 키체인에서 키체인 암호를 묻는 경우는 크게 두 가지다.

1. **ACL이나 파티션이 맞지 않는다.**
   - 같은 이름의 항목을 다른 프로세스가 먼저 만들었다. 같은 Store 코드를 쓰는 다른 앱, 서명이 다른 이전 빌드, 실제 키체인에 쓰던 테스트 러너(xctest) 등이 해당한다.
   - 앱이 연결을 시작할 때 기존 키를 지우는데(`SecItemDelete`), 그 항목이 남의 것이면 권한을 물어본다.
2. **login 키체인이 잠겨 있다.**
   - login 키체인은 로그인할 때 사용자 암호로 풀린다. 관리자가 암호를 재설정했거나 AD/MDM 환경에서 로그인 암호와 키체인 암호가 어긋나면, 키체인이 잠긴 채로 남는다.
   - 이 상태에서 접근하면 "'login' 키체인을 사용하려고 합니다. 키체인 암호를 입력하십시오"가 뜬다.

팝업 문구를 보면 어느 경우인지 구분할 수 있다. 어느 경우든 공통점이 있다. **파일 기반 키체인은 접근 판단을 사용자에게 넘기는 구조**라는 것이다.

### 해결 방법

#### 쓰면 안 되는 방법

- `kSecUseAuthenticationUI: kSecUseAuthenticationUIFail`: 팝업은 안 뜬다. 대신 `errSecInteractionNotAllowed`로 실패하므로 키를 저장하거나 읽을 수 없다.
- 사용자에게 "항상 허용"을 누르게 하기: 첫 팝업은 여전히 뜬다.

#### 방법 A. Data Protection 키체인으로 옮기기 (적용한 방법)

모든 쿼리에 한 줄을 추가한다.

```swift
let addQuery: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecUseDataProtectionKeychain as String: true,   // 추가
    kSecAttrAccount as String: account,
    kSecValueData as String: data,
    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly
]
```

add뿐 아니라 get과 delete에도 넣어야 한다. 하나라도 빠지면 그 쿼리는 파일 기반 키체인을 보게 된다.

Data Protection 키체인에는 항목별 ACL이 없다. 접근은 iOS와 똑같이 코드 서명의 `keychain-access-groups` / `application-identifier`로 판단하므로 **사용자에게 묻지 않는다.** 대신 조건이 있다.

- **팀 서명과 프로비저닝 프로필이 있어야 한다.** macOS에서 `keychain-access-groups`와 `application-identifier`는 프로필로 허가받아야 하는 entitlement다. 배포 빌드에 들어갔는지는 이렇게 확인한다.

  ```sh
  codesign -d --entitlements - --xml MyApp.app | plutil -p - | grep -A2 keychain
  security cms -D -i MyApp.app/Contents/embedded.provisionprofile | plutil -p - | grep -A2 keychain
  ```

- **entitlement가 없는 프로세스는 `-34018`이 난다.** `swift test`의 xctest 러너나 로컬 서명(Sign to Run Locally)한 Debug 빌드가 해당한다. 그래서 테스트에서는 1장의 메모리 구현을 주입하는 구조가 계속 필요하다.
- **사용자 로그인 세션 안에서 동작한다.** 로그인 세션이 없는 launchd 데몬 같은 프로세스에서는 쓸 수 없다.
- **파일 기반 키체인에 남은 이전 항목은 옮겨지지 않는다.** 다시 조회하지 않으므로 동작에는 영향이 없다.

entitlement가 없는 테스트 프로세스에서 `SystemKeychain`을 직접 호출해 보면, 팝업 없이 곧바로 `-34018`이 돌아온다. 쿼리가 파일 기반 키체인이 아니라 Data Protection 키체인으로 간다는 확인이다.

```
setData error = deleteFailed(tag: "com.example.probe....", status: -34018)
```

#### 함정: 키를 만들 때도 같은 옵션이 필요하다

쿼리에 옵션을 다 넣고, entitlement와 프로비저닝 프로필이 들어간 앱으로 실행했는데도 연결이 되지 않았다. 콘솔에는 이런 경고만 남았다.

```
SWIFT TASK CONTINUATION MISUSE: GELBS(data:) leaked its continuation without resuming it.
This may cause tasks waiting on it to remain suspended forever.
```

경고가 난 곳은 키체인과 상관없는 요청 메서드였다. 원인을 찾으려고 앱의 시스템 로그에서 `Security` 호출 순서를 봤다.

```sh
# zsh에서는 log가 셸 내장 명령과 겹치므로 전체 경로로 호출한다
/usr/bin/log show --last 10m --style compact --predicate 'process == "MyApp"' \
  | grep -E "\(Security\) Sec(Item|Key)|MISUSE"
```

```
SecItemDelete                        ┐
SecItemDelete                        │ resetKeys: AES 키·IV, RSA 공개키·개인키 삭제
SecItemDelete                        │
SecItemDelete                        ┘
SecKeyCopyPublicKey                  ┐ 키쌍 생성, 공개키 Base64 변환
SecKeyCopyExternalRepresentation     ┘
SecItemDelete                        ┐ 공개키 저장
SecItemAdd                           ┘
SecKeyCopyAttributes
                                     ← 개인키 저장(Delete → Add)이 없다
MISUSE: GELBS(data:) leaked its continuation
```

이 순서에서 두 가지를 알 수 있다.

- **entitlement는 정상이다.** `-34018`이었다면 공개키를 저장하기 전의 `SecItemDelete`에서 throw해서 `SecItemAdd`까지 가지 못한다.
- **공개키의 `SecItemAdd`가 실패했다.** 키쌍 저장은 공개키 다음에 개인키를 저장하는데, 개인키 저장이 한 번도 실행되지 않았다.

원인은 키를 만드는 쪽에 있었다. macOS의 `SecKeyCreateRandomKey`도 `kSecUseDataProtectionKeychain`을 보고 어느 키체인용 키를 만들지 정한다. 지정하지 않으면 파일 기반 키체인용 키가 만들어진다.
파일 기반 키체인을 쓰던 동안에는 키와 키체인의 방식이 같아서 문제가 없었다. 쿼리만 Data Protection 키체인으로 바꾸면서 둘이 어긋난 것이다.

```swift
let attributes: [String: Any] = [
    kSecAttrKeyType as String: kSecAttrKeyTypeRSA,
    kSecAttrKeySizeInBits as String: keySize,
    kSecUseDataProtectionKeychain as String: true   // 추가
]
let privateKey = SecKeyCreateRandomKey(attributes as CFDictionary, &error)
```

이 한 줄을 넣자 공개키와 개인키 모두 저장되고 핸드셰이크가 진행됐다. 이 옵션을 넣어도 entitlement가 없는 테스트 프로세스에서 키 생성과 암복호화는 그대로 동작한다.
실패할 때의 정확한 `OSStatus`는 확인하지 못했다. 원인은 로그의 호출 순서와, 이 속성을 추가하자 해결됐다는 사실로 판단한 것이다.

정리하면, macOS에서 Data Protection 키체인으로 옮길 때는 **`SecItem*` 쿼리와 `SecKeyCreateRandomKey` 속성 양쪽에** `kSecUseDataProtectionKeychain`을 넣어야 한다.

#### 에러를 가린 범인: continuation 안의 `Task`

키 저장 실패가 에러로 올라오지 않고 엉뚱한 메서드의 경고로만 보인 데는 이유가 있었다. 요청 메서드들이 모두 이런 구조였다.

```swift
let result = try await withCheckedThrowingContinuation { con in
    Task {
        let (id, body) = try await firstRequest()   // ① 여기서 throw되면
        await registerCallBack(con: con, callBackID: id)   // ② 콜백 등록이 안 되고
        try await webModule.send(text: body)
    }                                               // ③ Task가 에러를 조용히 버린다
}
```

- `Task { }` 안에서 throw된 에러는 아무도 받지 않는다. continuation은 resume되지 않은 채 해제되고, 이때 `CheckedContinuation`이 MISUSE 경고를 출력한다.
- 호출한 쪽은 에러도 응답도 받지 못하고 계속 기다린다.
- 이 앱에서는 키 저장 실패가 이렇게 버려졌다. 그 결과 핸드셰이크 응답에서 받아야 할 OTP seed가 설정되지 않았고, 다음 요청(`GELBS`)이 seed가 없어 throw하면서 그 메서드 이름으로 경고가 찍혔다.

가장 먼저 떠오르는 수정은 `Task` 안을 do/catch로 감싸는 것이다.

```swift
Task {
    do {
        let (id, body) = try await firstRequest()
        await registerCallBack(con: con, callBackID: id)   // con을 붙잡은 콜백이 등록됨
        try await webModule.send(text: body)                // 여기서 throw되면
    } catch {
        con.resume(throwing: error)                         // con을 resume하지만 콜백은 남아 있다
    }
}
```

`firstRequest()`에서 실패하는 경우는 이것으로 해결된다. 하지만 **콜백을 등록한 뒤 `send`가 실패하면** 같은 continuation을 resume할 수 있는 경로가 두 개가 된다. catch에서 한 번 resume했는데, 나중에 남은 콜백이 호출되면 두 번째 resume이 일어난다.
`CheckedContinuation`은 두 번 resume하면 경고가 아니라 **크래시**(fatal error)가 난다. 지금은 실패한 요청에 서버가 응답할 일이 거의 없어 드러나지 않지만, 연결이 끊길 때 남은 콜백을 모두 에러로 resume하는 처리를 넣는 순간 터진다.

그래서 resume하는 주체를 하나로 정한다. 콜백을 등록한 뒤라면 콜백 매니저에서 **콜백을 꺼낸 쪽만** resume하고, 등록 전이라면 continuation을 직접 resume한다.

```swift
let result = try await withCheckedThrowingContinuation { con in
    Task {
        var callBackID: String?
        do {
            let (id, body) = try await firstRequest()
            await registerCallBack(con: con, callBackID: id)
            callBackID = id
            try await webModule.send(text: body)
        } catch {
            if let id = callBackID {
                // 이미 등록됨 → 콜백을 꺼낸 쪽만 resume (이중 resume 방지)
                await callBackManager.popCallBack(callbackID: id)?(nil, error)
            } else {
                // 등록 전 실패 (키 생성·저장, 암호화 등)
                con.resume(throwing: error)
            }
        }
    }
}
```

- 콜백 매니저는 actor이고, `popCallBack`은 딕셔너리에서 꺼내면서 지운다. 응답 수신 경로와 이 catch가 동시에 콜백을 꺼내려 해도 한쪽만 값을 받는다. 그래서 resume은 항상 한 번만 일어난다.
- 응답이 먼저 와서 콜백이 이미 소비됐다면 `popCallBack`이 `nil`을 돌려주고, 아무것도 하지 않는다. 그 경우는 응답 경로에서 이미 resume된 것이다.
- 콜백 등록을 전송보다 먼저 하는 순서는 그대로 둔다. 전송 후에 등록하면 응답이 먼저 도착했을 때 콜백을 찾지 못할 수 있다.

이렇게 고치자 키 저장 실패가 경고 없이 `saveFailed(tag:status:)` 같은 실제 에러로 호출한 쪽에 전달됐다.

이 수정으로도 해결되지 않는 경우가 있다. 연결되지 않은 상태에서 `webSocket?.send(...)`가 에러 없이 넘어가거나 서버가 응답하지 않으면, 콜백이 남은 채 계속 기다린다. 이건 요청별 타임아웃이나, 연결이 끊길 때 남은 콜백을 정리하는 처리가 따로 필요하다.

MISUSE 경고가 보이면 경고에 찍힌 메서드보다 **그 앞에서 조용히 실패한 작업**을 먼저 의심하는 게 좋다.

#### 방법 B. 키체인에 저장하지 않기

이 키들은 핸드셰이크마다 새로 만드는 **세션 키**다. 연결을 시작할 때마다 기존 키를 지우고 RSA 키쌍을 새로 만들고, AES 키는 서버 응답으로 받는다.
앱을 다시 실행하면 어차피 새로 핸드셰이크하므로 키를 실행 간에 보존할 이유가 없다면, 메모리 구현을 실제 구현으로 쓰는 것이 가장 단순하다.
키체인 API를 아예 부르지 않으니 팝업이 뜰 여지가 없다. 이번에는 키체인 저장을 유지하기로 해서 방법 A를 택했다.

### 처음 실행하는 상황을 테스트하려면

- **가장 확실한 방법**: 새 macOS 사용자 계정을 만든다. login 키체인이 완전히 새것인 상태에서 배포와 같은 방식(팀 서명 + 프로필)으로 만든 빌드를 실행해 본다. 시스템 확장 허용이나 VPN 구성 추가 팝업은 키체인과 별개다.
- **지금 계정에서**: Data Protection 키체인에는 아직 해당 항목이 없으므로, 새 빌드의 첫 실행이 곧 처음 실행하는 상황이다. 단, 로컬 서명 빌드로 테스트하면 `-34018`이 나므로 반드시 팀 서명 빌드로 확인한다.

같은 앱 안에 `kSecUseDataProtectionKeychain` 없이 `SecItem*`를 부르는 코드가 또 있다면, 그 코드는 여전히 파일 기반 키체인을 쓴다. `kSecAttrAccessGroup`만 지정한 코드도 마찬가지다. 팝업이 계속 뜨면 팝업에 표시된 항목 이름으로 어느 코드인지 찾는다.

### 앱 그룹이 있는데 왜 -34018이 나나

프로비저닝 프로필에 앱 그룹과 `keychain-access-groups`가 다 있는데 `-34018`이 난다면, 먼저 **어느 프로세스가 호출했는지** 확인해야 한다.

- 키체인은 프로필이 아니라 **실행 중인 바이너리의 서명**에 들어간 entitlement를 본다. 프로필은 "이 entitlement를 넣어도 된다"는 허가일 뿐이다.
- `swift test`의 xctest 러너, 프로필 없이 서명된 테스트용 앱, 로컬 서명 Debug 빌드는 프로필에 무엇이 있든 entitlement가 없다.
- 쿼리에 `kSecAttrAccessGroup`을 지정하지 않으면 `keychain-access-groups`의 첫 번째 값이 기본 group이 된다. 앱 그룹은 여러 프로세스가 키를 공유할 때 group을 명시해야 의미가 있다.

실행한 바이너리의 entitlement는 이렇게 확인한다.

```sh
codesign -d --entitlements - --xml MyApp.app | plutil -p - | grep -E "keychain|application-identifier" -A2
```

결과가 비어 있으면 `-34018`이 맞다. 값이 다 있는데도 실패한다면 `-34018`이 아니라 다른 지점에서 실패하는 것이다. 앞의 키 생성 문제가 그런 경우였다.

### 어디에 저장되나

Data Protection 키체인은 사용자별 데이터베이스 파일로 저장된다.

```
~/Library/Keychains/
├── login.keychain-db              ← 파일 기반 login 키체인 (이제 조회하지 않음)
└── <Mac UUID>/                    ← Data Protection 키체인
    ├── keychain-2.db              ← 항목이 저장되는 SQLite DB
    ├── keychain-2.db-wal          ← 최근 쓰기 로그
    └── user.kb                    ← 항목 암호화 키를 보호하는 사용자 키백
```

- **구분:** 항목은 access group 단위로 나뉜다. `kSecAttrAccessGroup`을 지정하지 않았으므로 앱의 `keychain-access-groups` 첫 번째 값(`<TeamID>.<BundleID>` 형태)에 들어간다.
- **암호화:** 항목마다 따로 암호화된다. 그 키는 `user.kb` 키백으로 보호되고, 키백은 사용자 로그인과 Secure Enclave에 묶여 있다.
- **접근 시점:** `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`를 지정했으므로 잠금이 풀려 있을 때만 읽을 수 있고, 다른 기기로 백업되거나 이전되지 않는다.
- **접근 제어:** 같은 access group entitlement를 가진, 같은 팀으로 서명된 프로세스만 접근할 수 있다. 항목별 ACL도 팝업도 없다.

확인할 때 주의할 점이 있다.

- `security find-generic-password` 같은 `security` 명령어는 파일 기반 키체인만 본다. 그래서 Data Protection 키체인 항목은 보이지 않는다.
- 키체인 접근 앱에서 서드파티 access group의 항목이나 `kSecClassKey`가 보이는지는 OS 버전에 따라 다르다.
- 가장 확실한 확인 방법은 앱 코드에서 `SecItemCopyMatching`으로 조회해 보는 것이다.
- 파일 기반 login 키체인에 남은 예전 항목은 새 코드가 조회하지 않으므로 그대로 둬도 된다. 지워도 새 코드의 동작에는 영향이 없다.

---

## 정리

| | iOS 시뮬레이터 패키지 테스트 | macOS 최초 실행 |
|---|---|---|
| 현상 | 키체인 호출이 모두 `-34018` | 키체인 허용 팝업, 암호 요구 |
| 원인 | 테스트 프로세스(xctest 러너)에 키체인 entitlement가 없음 | 기본값인 파일 기반 키체인을 사용. 항목 ACL·파티션·잠금 상태를 사용자에게 물음 |
| 해결 | 키체인을 `KeychainStorage`로 추상화하고 테스트에서 메모리 구현을 주입 | `kSecUseDataProtectionKeychain: true`로 Data Protection 키체인 사용 (entitlement 기반, 묻지 않음) |
| 남는 조건 | 실제 키체인 동작은 Host App이 있는 타깃에서만 검증 가능 | 팀 서명과 프로필이 필수. 없으면 `-34018` |
| 놓치기 쉬운 것 | — | `SecKeyCreateRandomKey` 속성에도 같은 옵션을 넣어야 키를 저장할 수 있음 |
| 디버깅 | `SecItem*` 반환값 확인 | `/usr/bin/log show`로 `Security` 호출 순서 확인. continuation 안의 `Task`가 에러를 삼키지 않는지 확인 |

두 문제는 결국 같은 질문으로 모인다. **키체인은 쿼리가 아니라 호출한 프로세스의 코드 서명을 보고 판단한다.**
iOS와 macOS의 Data Protection 키체인은 그 판단을 entitlement로 하고, macOS의 파일 기반 키체인은 ACL을 보고 모자라면 사용자에게 묻는다.
