---
layout: post
title: "Content Filter가 System Extension에서 실행되기까지 — activationRequest부터 handleNewFlow까지"
date: 2026-12-01
categories: [macOS]
description: "코드에 번들 ID를 지정하지 않았는데도 NEFilterManager를 활성화하면 System Extension 프로세스가 올라오고 FilterDataProvider가 동작한다. OSSystemExtensionRequest 등록, saveToPreferences, nesessionmanager의 provider 탐색, launchd의 on-demand 실행, startFilter와 handleNewFlow 호출까지 순서대로 정리한다."
---

macOS에서 Content Filter를 System Extension으로 구현하면 앱 코드에는 이런 흐름만 남는다.

```swift
OSSystemExtensionManager.shared.submitRequest(activationRequest)
// ...
NEFilterManager.shared().isEnabled = true
NEFilterManager.shared().saveToPreferences { _ in }
```

`NEFilterProviderConfiguration`에 `filterDataProviderBundleIdentifier`를 지정하지 않았고 프로세스를 실행하는 코드도 없다.
그런데도 저장하는 순간 root 권한의 extension 프로세스가 올라오고 `FilterDataProvider.startFilter()`가 호출된다.
시스템이 어떤 정보로 extension을 찾아서 실행하는지 단계별로 정리한다.

---

## 1. sysextd: 설치와 승인

`submitRequest`를 받은 `sysextd`는 다음을 처리한다.

- 앱 번들의 `Contents/Library/SystemExtensions/*.systemextension`을 `/Library/SystemExtensions/<UUID>/`로 복사한다.
- 코드 서명과 Team ID, 앱이 `/Applications`에 있는지 검증한다. `/Applications` 밖에서 실행하면 `OSSystemExtensionErrorDomain Code=3`으로 실패한다.
- 이미 설치된 버전이 있으면 delegate의 `actionForReplacingExtension`으로 교체 여부를 묻는다.
- 사용자 승인이 필요하면 `requestNeedsUserApproval`이 호출된다. 사용자가 시스템 설정에서 허용해야 다음 단계로 넘어간다.
- 활성화가 끝나면 extension을 launchd에 **on-demand 데몬**으로 등록한다. 이때 Mach service 이름은 extension Info.plist의 `NEMachServiceName`이다.

이 단계에서 중요한 정보는 extension의 Info.plist에 있다.

```xml
<key>NetworkExtension</key>
<dict>
    <key>NEMachServiceName</key>
    <string>group.com.example.app.filter</string>
    <key>NEProviderClasses</key>
    <dict>
        <key>com.apple.networkextension.filter-data</key>
        <string>$(PRODUCT_MODULE_NAME).FilterDataProvider</string>
    </dict>
</dict>
```

- `NEProviderClasses`: 이 extension이 어떤 종류의 provider를 어떤 클래스로 제공하는지 선언한다.
- `NEMachServiceName`: NE 데몬이 이 extension에 접속할 주소다.

설치가 끝났다고 프로세스가 바로 뜨는 건 아니다. 등록만 되고, 누군가 Mach service에 접속할 때 launchd가 실행한다.
완료되면 delegate의 `request(_:didFinishWithResult:)`가 호출되고, 여기서 다음 단계인 필터 설정 저장을 시작한다.

---

## 2. 앱: 필터 설정 저장

```swift
func request(_ request: OSSystemExtensionRequest,
             didFinishWithResult result: OSSystemExtensionRequest.Result) {
    guard result == .completed else { return }
    enableFilterConfiguration()
}

func enableFilterConfiguration() {
    let manager = NEFilterManager.shared()
    manager.loadFromPreferences { _ in
        if manager.providerConfiguration == nil {
            let config = NEFilterProviderConfiguration()
            config.filterSockets = true
            config.filterPackets = false
            config.organization = "Example"
            config.serverAddress = "https://rules.example.com"
            manager.providerConfiguration = config
        }
        manager.isEnabled = true          // 메모리 값만 바뀐다
        manager.saveToPreferences { error in  // 여기서 시스템에 반영된다
            // ...
        }
    }
}
```

`isEnabled = true`는 `NEFilterManager` 객체의 프로퍼티만 바꾼다.
실제로 시스템에 반영되는 시점은 `saveToPreferences()`다.
이 호출은 XPC로 `nesessionmanager`에 설정을 넘기고, 처음 저장할 때는 "네트워크 콘텐츠 필터링" 허용 팝업이 뜬다.

`filterDataProviderBundleIdentifier`를 지정하지 않았다는 점을 기억해 두자. 다음 단계에서 이 값이 어떻게 채워지는지 나온다.

---

## 3. nesessionmanager: provider 찾기

`nesessionmanager`는 설정과 함께 **이 설정을 저장한 앱이 누구인지**를 기록한다.
앱이 따로 넘기지 않아도 XPC 연결 상대의 audit token에서 bundle ID와 서명 정보를 알아낸다.

필터를 켤 때는 이 정보로 provider를 찾는다.

1. 설정을 저장한 앱 번들에 포함된 extension 중 `NEProviderClasses`에 `com.apple.networkextension.filter-data` 키가 있는 것을 찾는다.
2. `filterDataProviderBundleIdentifier`가 nil이면 이렇게 찾은 extension을 사용한다. 그래서 코드에 번들 ID가 없어도 동작한다.
3. 해당 extension이 `sysextd`에 활성화된 상태인지 확인한다.
4. extension의 `NEMachServiceName`으로 접속한다.

정리하면 **어떤 번들인지**는 "설정을 저장한 앱"과 "Info.plist의 provider 종류 키"로 정해진다.
반면 VPN(`NETunnelProviderManager`)은 `NETunnelProviderProtocol.providerBundleIdentifier`로 번들을 명시하는 것이 일반적이다.

---

## 4. launchd: extension 프로세스 실행 → main.swift

Mach service에 접속이 들어오면 launchd가 extension 프로세스를 **root** 권한으로 실행한다.
System Extension은 일반 실행 파일이라 `main.swift`부터 시작한다.

```swift
import Foundation
import NetworkExtension

autoreleasepool {
    NEProvider.startSystemExtensionMode()
    IPCConnection.shared.startListener()
}

dispatchMain()
```

- `NEProvider.startSystemExtensionMode()`: NE 프레임워크가 `NEMachServiceName`으로 Mach service를 열고 NE 데몬의 요청을 받을 준비를 한다.
- `IPCConnection.shared.startListener()`: 같은 Mach service 이름으로 앱과 통신할 `NSXPCListener`를 연다. Apple의 SimpleFirewall 샘플과 같은 구조다.
- `dispatchMain()`: 메인 큐를 돌리며 계속 대기한다.

**main은 필터를 실행하지 않는다.** 통신 창구만 열어두고 기다린다.
필터를 시작하는 주체는 NE 프레임워크다.

---

## 5. NE 프레임워크: Provider 생성 → startFilter 호출

연결이 성립하면 NE 프레임워크가 extension 프로세스 안에서 다음을 진행한다.

1. `NEProviderClasses["com.apple.networkextension.filter-data"]`에 적힌 클래스 이름으로 `FilterDataProvider` 인스턴스를 만든다.
2. 2단계에서 저장한 설정을 `self.filterConfiguration`에 넣어준다. 그래서 provider 안에서 `serverAddress`, `organization`을 읽을 수 있다.
3. `startFilter(completionHandler:)`를 호출한다.

```swift
class FilterDataProvider: NEFilterDataProvider {

    override func startFilter(completionHandler: @escaping (Error?) -> Void) {
        // 규칙 로드 등 초기화
        loadRules(from: filterConfiguration.serverAddress!)
        completionHandler(nil)   // 이 시점부터 필터가 동작 중이 된다
    }

    override func stopFilter(with reason: NEProviderStopReason,
                             completionHandler: @escaping () -> Void) {
        completionHandler()
    }
}
```

`completionHandler(nil)`을 호출해야 NE가 필터 시작이 끝났다고 판단한다.
에러를 넘기면 필터는 시작되지 않는다.

참고로 앱이 `saveToPreferences` 완료 후 `NSXPCConnection(machServiceName:)`으로 extension에 접속하는 시점은 `startFilter`와 순서가 보장되지 않는다.
`startFilter` 안에서 앱으로 메시지를 보내려 하면 앱이 아직 연결하지 않아서 메시지가 유실될 수 있다.

---

## 6. 필터 동작: handleNewFlow

`completionHandler(nil)` 이후부터 시스템에서 새 소켓 flow가 생길 때마다 `handleNewFlow(_:)`가 호출된다.
`filterSockets = true`이므로 브라우저뿐 아니라 모든 프로세스의 TCP/UDP flow가 대상이다.

```swift
override func handleNewFlow(_ flow: NEFilterFlow) -> NEFilterNewFlowVerdict {
    guard let socketFlow = flow as? NEFilterSocketFlow else {
        return .allow()
    }
    if shouldBlock(socketFlow) {
        return .drop()
    }
    return .allow()
}
```

- 반환값으로 `.allow()`, `.drop()`, 더 많은 데이터를 보고 판단하는 `.filterDataVerdict(...)`, 비동기 판단을 위한 `.pause()` 등을 고른다.
- 판정이 나기 전까지 해당 연결은 보류된다. 이 함수가 느리면 **시스템 전체의 네트워크 연결이 느려진다**.
- `NEFilterSocketFlow`에서 원격 엔드포인트, `sourceAppAuditToken` 등을 얻어 어떤 프로세스의 연결인지 판단할 수 있다.

---

## 정리

```
[App]                       [sysextd / nesessionmanager]        [launchd]       [Extension 프로세스]
activationRequest ────────▶ sysextd: 설치·검증·승인
                            launchd에 on-demand 등록
didFinishWithResult ◀──────
isEnabled = true
saveToPreferences ────────▶ nesessionmanager: 설정 저장
                            저장한 앱 번들에서 filter-data provider 탐색
                            NEMachServiceName 접속 ─────────▶ 프로세스 실행 ─▶ main.swift
                                                                               startSystemExtensionMode()
                                                                               dispatchMain()
                            Provider 생성 요청 ─────────────────────────────▶ FilterDataProvider()
                                                                               startFilter() → completion(nil)
                                                                               handleNewFlow() 반복
```

| 질문 | 답 |
|---|---|
| 어떤 번들을 쓰는가 | 설정을 저장한 앱 번들 안의 `filter-data` provider (`filterDataProviderBundleIdentifier`가 nil일 때) |
| 어떤 클래스를 만드는가 | extension Info.plist의 `NEProviderClasses` |
| 누가 프로세스를 띄우는가 | launchd가 `NEMachServiceName` 접속 시 on-demand로 실행 |
| 필터는 언제 시작되는가 | `isEnabled = true` 후 `saveToPreferences()`가 반영될 때 NE가 `startFilter` 호출 |
