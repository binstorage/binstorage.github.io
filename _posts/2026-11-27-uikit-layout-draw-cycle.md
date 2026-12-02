---
layout: post
title: "UIKit의 레이아웃과 드로잉 사이클, Metal"
date: 2026-11-27 10:00:00 +0900
categories: [iOS]
description: "UIView의 frame이나 제약을 바꿔도 화면은 그 자리에서 바뀌지 않는다. 변경은 표시만 해 두고, 런루프가 한 바퀴 돌고 Core Animation 트랜잭션이 커밋될 때 제약 갱신, 레이아웃, 드로잉 순서로 한꺼번에 처리된다. 각 단계에서 어떤 메서드가 어떤 순서와 방향으로 불리는지, setNeeds와 IfNeeded가 어떻게 다른지, draw(_:)를 피해야 하는 이유는 무엇인지, 커밋 뒤 렌더 서버에서 어떤 일이 일어나는지 정리한다. 마지막으로 Metal이 앱에서 GPU로 직접 그려 렌더 서버에 넘기는 경로를 CALayer와 비교하고, Metal이 빨라지는 조건과 그렇지 않은 조건을 짚는다."
---

`view.frame`을 바꾸면 화면이 바로 바뀌는 것처럼 보인다. 그런데 그 다음 줄에서 하위 뷰의 frame을 읽으면 아직 옛날 값이 나온다. 제약의 `constant`를 바꾸고 `UIView.animate`로 감쌌는데 애니메이션이 안 되기도 한다.

둘 다 원인이 같다. **UIKit은 변경을 즉시 처리하지 않는다.** 처리가 필요하다고 표시만 해 두고, 나중에 한 번에 처리한다.

이 글은 그 "나중"이 언제인지, 그때 무슨 일이 어떤 순서로 일어나는지 정리한다.

---

## 전체 그림

화면이 바뀌는 과정은 크게 네 구간이다.

| 구간 | 하는 일 | 어디서 |
|---|---|---|
| 1. 변경 | frame, 제약, 색 등을 바꾸고 **dirty 표시**만 함 | 앱 (이벤트 처리 중) |
| 2. 사이클 | 표시된 것들을 모아 **제약 갱신 → 레이아웃 → 드로잉** 순서로 처리 | 앱 (런루프가 잠들기 직전) |
| 3. 커밋 | 완성된 레이어 트리를 **렌더 서버로 보냄** | 앱 → 렌더 서버 |
| 4. 렌더 | 레이어를 합성해서 **다음 VSync에 화면에 표시** | 렌더 서버, GPU |

```
[이벤트 처리]  터치, 타이머, 네트워크 콜백 ...
     │   frame/제약/상태 변경 → setNeedsXxx 로 표시만 함
     ▼
[런루프가 잠들기 직전]
     │
     ├─ ① Update Constraints   자식 → 부모
     ├─ ② Layout               부모 → 자식
     ├─ ③ Display (draw)       표시된 뷰만
     ▼
[CATransaction commit]  → 렌더 서버
     ▼
[렌더 서버, GPU]  → 합성 → VSync에 맞춰 화면에 표시
```

앱이 직접 하는 일은 2번까지다. 이 글의 대부분은 2번 구간을 다룬다.

---

## 왜 즉시 처리하지 않나

버튼 하나를 눌렀을 때 이런 코드가 실행된다고 하자.

```swift
titleLabel.text = "완료"           // 라벨 크기가 바뀜 → 부모 레이아웃도 바뀜
subtitleLabel.isHidden = true     // 스택뷰 레이아웃이 바뀜
heightConstraint.constant = 120   // 제약이 바뀜
view.backgroundColor = .systemGreen
```

변경할 때마다 레이아웃을 다시 계산하고 다시 그리면, 같은 뷰 트리를 네 번 계산하게 된다. 그 중 세 번은 바로 다음 변경으로 덮이니 버려지는 계산이다.

그래서 UIKit은 변경 시점에는 **"이 뷰는 레이아웃을 다시 해야 함"이라는 플래그만 세운다.** 그리고 이벤트 처리가 모두 끝난 뒤 플래그가 선 뷰들만 한 번씩 처리한다. 이벤트 핸들러에서 frame을 열 번 바꿔도 레이아웃은 한 번만 일어난다.

| 메서드 | 하는 일 |
|---|---|
| `setNeedsUpdateConstraints()` | "제약을 다시 갱신해야 함" 표시 |
| `setNeedsLayout()` | "레이아웃을 다시 해야 함" 표시 |
| `setNeedsDisplay()` | "내용을 다시 그려야 함" 표시 |

셋 다 **표시만 하고 바로 반환한다.** 아무것도 계산하지 않는다.

---

## "나중"은 언제인가: 런루프와 CATransaction

메인 스레드는 런루프를 돈다. 이벤트가 오면 처리하고, 할 일이 없으면 잠든다.

```
┌─▶ 타이머, 소스(터치 이벤트 등) 처리
│        │
│        ▼
│   BeforeWaiting  ◀── 여기서 Core Animation이 커밋
│        │
│        ▼
│   잠듦 (다음 이벤트까지)
│        │
└────────┘
```

Core Animation은 메인 런루프에 **잠들기 직전(BeforeWaiting)과 종료(Exit)** 시점에 불리는 observer를 등록해 둔다. 이 observer가 그동안 쌓인 변경을 묶은 **암시적 트랜잭션(implicit transaction)을 커밋**한다.

커밋 과정에서 레이어 트리 전체를 훑으며 다음을 처리한다.

1. 레이아웃이 필요한 레이어 → `layoutSublayers` → (뷰의 레이어면) `UIView.layoutSubviews`
2. 다시 그려야 하는 레이어 → `display` → (뷰의 레이어면) `UIView.draw(_:)`
3. 완성된 레이어 트리를 렌더 서버로 전송

UIView는 자기 레이어의 delegate다. 그래서 레이어 쪽에서 "레이아웃 해라", "그려라"라는 요청이 오면 그게 뷰의 `layoutSubviews`, `draw(_:)`로 이어진다.

크래시 로그나 Instruments의 콜스택에서 `CA::Transaction::commit()` 아래에 `layoutSubviews`가 보이는 이유가 이것이다.

### 확인: 다음 줄에서는 아직 옛날 값이다

```swift
heightConstraint.constant = 300
print(childView.frame.height)     // 아직 이전 값
```

제약만 바뀌었고 레이아웃은 아직 일어나지 않았기 때문이다. 지금 바로 값이 필요하면 `layoutIfNeeded()`로 레이아웃을 당겨와야 한다. 이건 뒤에서 다룬다.

---

## ① Update Constraints: 제약 갱신

Auto Layout을 쓸 때만 의미가 있는 단계다.

| | 메서드 |
|---|---|
| 오버라이드 | `UIView.updateConstraints()`, `UIViewController.updateViewConstraints()` |
| 예약 | `setNeedsUpdateConstraints()` |
| 즉시 실행 | `updateConstraintsIfNeeded()` |

### 하는 일

제약을 **추가, 제거, 수정**만 한다. 아직 frame은 정해지지 않는다. 바뀐 제약은 Auto Layout 엔진에 들어가고, 실제로 푸는 것은 다음 레이아웃 단계다.

### 방향: 자식 → 부모

이 단계는 **자식부터** 처리한다.

```
UIWindow
 └ rootView                 ③ 마지막
     └ cardView             ②
         └ titleLabel       ① 먼저
```

부모의 크기가 자식에 따라 정해질 수 있기 때문이다. 라벨의 글자가 바뀌면 라벨의 고유 크기(intrinsic content size)가 바뀌고, 그 라벨을 감싸는 카드의 크기도 따라 바뀐다. 자식의 제약이 먼저 확정돼야 부모가 그걸 보고 자기 제약을 정할 수 있다.

### 오버라이드할 때

```swift
override func updateConstraints() {
    if needsRebuild {
        NSLayoutConstraint.deactivate(oldConstraints)
        NSLayoutConstraint.activate(newConstraints)
        needsRebuild = false
    }
    super.updateConstraints()    // 마지막에 반드시 호출
}
```

- `super.updateConstraints()`는 **마지막에** 호출한다. 호출하지 않으면 런타임 예외가 난다.
- 대부분의 경우 이 메서드는 필요 없다. 제약을 바꾸는 코드 바로 그 자리에서 바꾸는 게 더 읽기 쉽다. Apple 문서도 **제약 변경이 매우 잦아서 한 번에 모아야 할 때만** 쓰라고 한다.

### intrinsic content size

라벨, 버튼, 이미지뷰처럼 내용에 따라 크기가 정해지는 뷰는 `intrinsicContentSize`를 가진다. 커스텀 뷰에서 이 값이 바뀌었다면 엔진에 알려야 한다.

```swift
var count = 0 {
    didSet { invalidateIntrinsicContentSize() }
}

override var intrinsicContentSize: CGSize {
    CGSize(width: 20 + count * 8, height: 24)
}
```

`invalidateIntrinsicContentSize()`도 즉시 계산하지 않는다. 다음 레이아웃 사이클에서 엔진이 새 값을 읽는다.

---

## ② Layout: frame 정하기

| | 메서드 |
|---|---|
| 오버라이드 | `UIView.layoutSubviews()` |
| 예약 | `setNeedsLayout()` |
| 즉시 실행 | `layoutIfNeeded()` |
| VC 훅 | `viewWillLayoutSubviews()`, `viewDidLayoutSubviews()` |

### 하는 일

각 뷰의 **최종 `bounds`와 `center`(= `frame`)를 정한다.** 이 단계가 끝나야 frame 값을 믿을 수 있다.

### 방향: 부모 → 자식

제약 갱신과 반대로 **부모부터** 처리한다.

```
UIWindow
 └ rootView                 ① 먼저
     └ cardView             ②
         └ titleLabel       ③ 마지막
```

자식의 위치는 부모 좌표계 기준이다. 부모의 크기가 정해져야 그 안에서 자식을 어디에 둘지 계산할 수 있다.

### super.layoutSubviews()가 하는 일

Auto Layout을 쓰는 뷰에서 `super.layoutSubviews()`는 **엔진이 푼 값을 하위 뷰들의 frame에 실제로 반영**한다.

```swift
override func layoutSubviews() {
    super.layoutSubviews()       // 여기서 하위 뷰 frame이 제약대로 정해짐

    // 이 아래부터는 하위 뷰 frame이 확정된 상태
    gradientLayer.frame = bounds
    badge.layer.cornerRadius = badge.bounds.height / 2
}
```

그래서 커스텀 조정은 **`super` 호출 뒤에** 한다. 앞에 하면 바로 `super`가 덮어쓴다.

`CALayer`는 Auto Layout을 모른다. 직접 추가한 서브레이어(`CAGradientLayer`, `CAShapeLayer` 등)의 frame은 이렇게 `layoutSubviews`에서 맞춰 주는 게 일반적이다.

### 뷰 컨트롤러에서는

뷰 컨트롤러의 루트 뷰가 레이아웃될 때 `layoutSubviews` 앞뒤로 VC 훅이 불린다.

```
viewController.viewWillLayoutSubviews()
rootView.layoutSubviews()            ← 직계 하위 뷰 frame 확정
viewController.viewDidLayoutSubviews()
(그 다음 하위 뷰들의 layoutSubviews로 내려감)
```

| 시점 | frame 값 |
|---|---|
| `viewDidLoad` | 아직 정해지지 않음 (스토리보드/xib 크기이거나 0) |
| `viewWillAppear` | 정해졌을 수도, 아닐 수도 있음. 믿으면 안 됨 |
| `viewWillLayoutSubviews` | 루트 뷰 크기는 정해짐, 하위 뷰는 아직 |
| `viewDidLayoutSubviews` | 루트 뷰의 직계 하위 뷰까지 정해짐 |

`viewDidLoad`에서 `view.bounds.width`로 뭔가를 계산하면 기기마다 값이 틀리는 이유가 이것이다.

`viewDidLayoutSubviews`는 회전, 키보드, 멀티태스킹 크기 변경 등으로 **여러 번** 불린다. 한 번만 해야 하는 작업을 여기에 두면 안 된다.

### 레이아웃이 예약되는 경우

직접 `setNeedsLayout()`을 부르지 않아도 UIKit이 대신 표시하는 경우가 많다.

| 상황 | 표시되는 뷰 |
|---|---|
| `bounds`의 **크기**가 바뀜 | 그 뷰 |
| 하위 뷰 추가 (`addSubview`) | 추가된 뷰와 부모 |
| 하위 뷰 제거 | 부모 |
| 제약 변경, intrinsic size 무효화 | 영향받는 뷰들 |
| 회전, 창 크기 변경, trait 변경 | 루트부터 |

크기는 그대로고 **위치만 바뀌면 그 뷰의 `layoutSubviews`는 불리지 않는다.** 자기 안의 하위 뷰 배치는 자기 크기에만 달려 있기 때문이다.

### 주의: 레이아웃 안에서 레이아웃을 유발하면

```swift
override func layoutSubviews() {
    super.layoutSubviews()
    frame.size.height = contentHeight   // ❌ 자기 크기를 바꿈 → 다시 setNeedsLayout
}
```

`layoutSubviews` 안에서 **자기 자신의** 크기를 바꾸면 다시 레이아웃이 예약된다. 운이 좋으면 값이 수렴해서 두 번 돌고 끝나지만, 아니면 무한히 돈다. 자기 크기는 부모가 정하는 것이다. 자기 크기를 바꾸고 싶으면 `intrinsicContentSize`나 제약으로 부모에게 요청한다.

하위 뷰의 frame은 바꿔도 된다. 그게 `layoutSubviews`의 원래 역할이다.

---

## ③ Display: 내용 그리기

| | 메서드 |
|---|---|
| 오버라이드 | `UIView.draw(_ rect: CGRect)` |
| 예약 | `setNeedsDisplay()`, `setNeedsDisplay(_ rect:)` |
| 즉시 실행 | 없음 (레이어의 `displayIfNeeded()`는 있지만 거의 쓰지 않음) |

### 하는 일

뷰의 **내용을 비트맵으로 그린다.** 이 비트맵을 backing store라고 하고, 레이어의 `contents`가 된다.

여기서 핵심은 **레이아웃과 드로잉은 별개**라는 점이다.

| 바뀐 것 | 레이아웃 | 드로잉 |
|---|---|---|
| 위치 | 부모가 다시 배치 | 다시 그리지 않음. 같은 비트맵을 옮김 |
| 크기 | 다시 함 | 기본적으로 다시 그리지 않음. 같은 비트맵을 늘림 |
| 그리는 내용(색, 경로, 텍스트) | 영향 없음 | `setNeedsDisplay()` 필요 |

크기가 바뀌었는데 그림이 늘어나 보이는 경우가 있다. `contentMode`의 기본값이 `.scaleToFill`이라서, 이전 비트맵을 새 크기에 맞게 늘리기 때문이다.

```swift
contentMode = .redraw    // bounds가 바뀌면 자동으로 setNeedsDisplay()
```

`.redraw`로 두면 크기가 바뀔 때마다 다시 그린다.

### draw(_:)는 오버라이드한 뷰에서만 의미가 있다

UIKit은 `draw(_:)`를 오버라이드하지 않은 뷰에는 **backing store를 만들지 않는다.** 그런 뷰는 `backgroundColor` 같은 레이어 속성만으로 화면에 나온다.

그래서 `draw(_:)`가 없는 뷰에 `setNeedsDisplay()`를 불러도 아무 일도 일어나지 않는다.

### draw(_:)는 비싸다

`draw(_:)`를 오버라이드하는 순간 두 가지 비용이 생긴다.

**메모리.** 뷰 크기만큼의 비트맵이 생긴다.

```
가로 pt × 세로 pt × scale² × 4바이트

375 × 812 × 3² × 4 ≈ 11MB   (3x 기기, 전체 화면 크기 뷰 하나)
```

**CPU.** 그리기는 CPU(Core Graphics)에서 메인 스레드로 실행된다. 다시 그릴 때마다 비트맵 전체를 새로 채운다.

반면 레이어 속성은 렌더 서버가 GPU로 합성할 때 처리한다. 앱의 메인 스레드는 값만 바꾸고 끝난다.

| 하고 싶은 것 | `draw(_:)` 대신 |
|---|---|
| 배경색, 모서리, 테두리 | `backgroundColor`, `layer.cornerRadius`, `layer.borderWidth` |
| 그림자 | `layer.shadow*` + `layer.shadowPath` |
| 그라데이션 | `CAGradientLayer` |
| 선, 도형, 진행 링 | `CAShapeLayer` (`strokeEnd` 애니메이션도 GPU에서) |
| 이미지 | `UIImageView` |

`draw(_:)`는 차트처럼 **그리는 내용 자체가 복잡하고 레이어로 쪼개기 어려울 때** 쓴다.

### 그릴 때 주의할 것

```swift
override func draw(_ rect: CGRect) {
    // UIKit이 이미 현재 컨텍스트를 준비해 둠
    let path = UIBezierPath(ovalIn: bounds.insetBy(dx: 2, dy: 2))
    tintColor.setStroke()
    path.lineWidth = 4
    path.stroke()
}
```

- `draw(_:)`를 **직접 호출하지 않는다.** 그릴 컨텍스트가 없다. 다시 그리고 싶으면 `setNeedsDisplay()`를 부른다.
- `rect`는 다시 그려야 하는 영역이다. `setNeedsDisplay(_ rect:)`로 일부만 무효화하면 그 영역만 넘어온다. 그리기가 비싸다면 이 영역 밖은 건너뛰도록 짤 수 있다.
- 그리기 안에서 레이아웃을 바꾸거나 `setNeedsLayout()`을 부르지 않는다. 이미 레이아웃이 끝난 뒤다.

---

## setNeeds와 IfNeeded

세 단계 모두 같은 패턴의 메서드 쌍을 가진다.

| | 표시만 (나중에) | 지금 바로 (표시돼 있으면) | 직접 호출 |
|---|---|---|---|
| 제약 | `setNeedsUpdateConstraints()` | `updateConstraintsIfNeeded()` | ❌ `updateConstraints()` |
| 레이아웃 | `setNeedsLayout()` | `layoutIfNeeded()` | ❌ `layoutSubviews()` |
| 드로잉 | `setNeedsDisplay()` | — | ❌ `draw(_:)` |

- **setNeeds**: 표시만 하고 반환한다. 다음 사이클에 처리된다. 기본으로 이걸 쓴다.
- **IfNeeded**: 표시된 게 있으면 **지금 동기적으로** 처리한다. 표시된 게 없으면 아무것도 안 한다.
- **직접 호출**: 하지 않는다. 시스템이 부르는 메서드다.

`layoutIfNeeded()`는 레이아웃 전에 제약 갱신도 함께 처리한다. 제약 갱신이 레이아웃의 앞 단계이기 때문이다.

### layoutIfNeeded가 필요한 경우 1: 바로 frame을 읽어야 할 때

```swift
heightConstraint.constant = 300
view.layoutIfNeeded()
print(childView.frame.height)     // 이제 새 값
```

### layoutIfNeeded가 필요한 경우 2: 제약 애니메이션

```swift
heightConstraint.constant = 300
UIView.animate(withDuration: 0.3) {
    self.view.layoutIfNeeded()
}
```

`UIView.animate`는 **블록 안에서 바뀐** 애니메이션 가능 속성(frame, alpha 등)을 애니메이션으로 만든다.

제약 `constant`는 애니메이션 가능 속성이 아니다. 블록 안에서 바꿔도 그 시점에는 frame이 바뀌지 않는다. 실제 frame 변경은 블록이 끝난 뒤, 런루프 끝의 레이아웃 단계에서 일어난다. 그때는 애니메이션 블록 밖이니 그냥 순간 이동한다.

`layoutIfNeeded()`를 블록 안에서 부르면 **frame 변경이 블록 안에서 일어난다.** 그래서 애니메이션이 된다.

### 어느 뷰에 불러야 하나

`layoutIfNeeded()`는 **받는 뷰와 그 하위 트리**만 레이아웃한다.

```
rootView                  ← 여기서 불러야 함
 ├ headerView             ← 높이 제약이 바뀐 뷰
 └ contentView            ← headerView 높이에 따라 위치가 바뀌는 뷰
```

`headerView` 높이가 바뀌면 그 형제인 `contentView`의 위치도 바뀐다. 이 둘의 frame을 정하는 건 공통 부모인 `rootView`의 레이아웃이다. `headerView.layoutIfNeeded()`를 부르면 `headerView` 내부만 레이아웃하고 `contentView`는 움직이지 않는다.

제약이 걸친 뷰들의 **공통 조상**에 불러야 한다. 보통은 뷰 컨트롤러의 `view`에 부르면 된다.

---

## iOS 26: updateProperties와 자동 관찰

iOS 26에서 UIKit에 단계가 하나 추가됐다.

| | 메서드 |
|---|---|
| 오버라이드 | `UIView.updateProperties()`, `UIViewController.updateProperties()` |
| 예약 | `setNeedsUpdateProperties()` |
| 즉시 실행 | `updatePropertiesIfNeeded()` |

**레이아웃 직전**에 불리며, 색이나 텍스트, 이미지처럼 **레이아웃과 상관없는 속성**을 갱신하는 자리다. 지금까지는 이런 갱신을 `layoutSubviews`에 같이 넣는 경우가 많았는데, 그러면 속성만 바뀌어도 레이아웃 전체가 다시 돌았다. 이제 둘을 나눌 수 있다.

```
trait 갱신 → updateProperties → updateConstraints → layoutSubviews → draw
```

함께 추가된 것이 **`@Observable` 자동 추적**이다. `updateProperties()`, `layoutSubviews()`, `draw(_:)` 안에서 `@Observable` 객체의 속성을 읽으면 UIKit이 그 의존성을 기억한다. 나중에 그 속성이 바뀌면 해당 메서드를 다시 부르도록 자동으로 표시한다.

```swift
@Observable final class BadgeModel {
    var count = 0
}

final class BadgeView: UIView {
    let model: BadgeModel
    private let label = UILabel()

    override func updateProperties() {
        super.updateProperties()
        label.text = "\(model.count)"      // 읽는 순간 의존성 등록
        isHidden = model.count == 0
    }
}

model.count = 3   // → BadgeView에 setNeedsUpdateProperties()가 자동으로 걸림
```

`didSet`에서 `setNeedsXxx`를 직접 부르던 코드를 없앨 수 있다. 원리는 같다. **변경 시점에는 표시만 하고, 처리는 다음 사이클에 한 번** 한다. 표시를 누가 하느냐만 바뀌었다.

자동 추적은 iOS 26부터 기본으로 켜져 있다. iOS 18에서도 Info.plist에 `UIObservationTrackingEnabled`를 `YES`로 넣으면 쓸 수 있다(`updateProperties`는 iOS 26부터).

---

## 커밋 이후: 렌더 서버

레이아웃과 드로잉이 끝나면 앱이 할 일은 끝난다. `CATransaction`이 커밋되면서 **레이어 트리**(각 레이어의 위치, 크기, 투명도, 변환, `contents` 비트맵, 진행 중인 애니메이션 정보)가 인코딩되어 별도 프로세스인 **렌더 서버**로 전달된다.

```
앱 프로세스                         렌더 서버                    디스플레이
─────────────                      ──────────                   ──────────
layout → display → commit  ─────▶  레이어 트리 디코딩
                                   GPU로 합성(composite)  ─────▶  다음 VSync에 표시
```

렌더 서버가 하는 일:

- 모든 앱과 시스템 UI의 레이어를 받아 **GPU로 합성**한다.
- `UIView.animate`나 `CABasicAnimation`의 **중간 프레임을 직접 계산**한다. 앱은 "0.3초 동안 A에서 B로"라는 정보만 보낸다. 그래서 애니메이션 중에 메인 스레드가 잠깐 막혀도 애니메이션 자체는 계속 움직인다.
- 디스플레이의 VSync(60Hz면 16.7ms, ProMotion 120Hz면 8.3ms마다)에 맞춰 프레임을 내보낸다.

### 트랜지션 애니메이션 중에 하위 뷰가 바뀌면

`transitioningDelegate`로 커스텀 트랜지션을 만들면, 애니메이터는 보통 presented VC의 `view` 전체를 움직인다. 아래로 내려가며 닫히는 dismiss 애니메이션을 보자.

```swift
// UIViewControllerAnimatedTransitioning
func animateTransition(using context: UIViewControllerContextTransitioning) {
    let presentedView = context.view(forKey: .from)!
    let animator = UIViewPropertyAnimator(duration: 0.3, curve: .easeInOut) {
        presentedView.transform = CGAffineTransform(translationX: 0, y: context.containerView.bounds.height)
    }
    animator.addCompletion { position in
        context.completeTransition(position == .end)
    }
    animator.startAnimation()
}
```

그런데 이 애니메이션이 진행되는 도중에 presented VC 쪽에서 상태가 갱신될 수 있다. 예를 들어 서버 응답이 와서 제목이 바뀌는 경우다.

```swift
// presented VC, 애니메이션 도중
func updateUI(with state: State) {
    titleLabel.text = state.title
    view.setNeedsLayout()
}

override func viewDidLayoutSubviews() {
    super.viewDidLayoutSubviews()
    // titleLabel, 배지 등 하위 뷰 frame 계산
}
```

애니메이터가 애니메이션으로 만드는 것은 블록에서 바꾼 `presentedView.transform` 하나다. 제목 변경과 `setNeedsLayout()`은 블록 밖에서 일어났으니 트랜지션 애니메이션에 끌려 들어가지 않는다. 처리는 평소처럼 다음 커밋에서 일어난다.

```
titleLabel.text 변경, view.setNeedsLayout()     ← 표시만 함
  (UILabel은 text가 바뀌면 스스로 다시 그리기도 표시)
──── 커밋 ────
① Layout : viewWillLayoutSubviews → view.layoutSubviews → viewDidLayoutSubviews
           → 하위 뷰 frame 확정
② Display: 내용이 바뀐 titleLabel만 다시 그림
           (frame만 바뀐 뷰는 다시 그리지 않고 비트맵을 옮김)
③ Commit : 레이어 트리를 렌더 서버로
──── 렌더 서버, 다음 VSync ────
④ 합성: presented view는 지금 프레임의 transform 값으로,
        하위 레이어는 새 frame으로 합성
```

④가 핵심이다. 하위 레이어의 위치는 **부모 좌표계 기준**이다. 렌더 서버는 presented view의 레이어에 지금 프레임의 애니메이션 값을 적용하고, 그 변환을 하위 트리 전체에 똑같이 적용한다. 그래서 제목은 view 안에서 새 위치와 새 내용으로 바뀌고, 동시에 view와 함께 내려가는 상태로 보인다.

| | 애니메이션 | 화면에 나타나는 방식 |
|---|---|---|
| presented view의 `transform` | 있음 (애니메이터 블록에서 변경) | 렌더 서버가 프레임마다 중간값 계산 |
| 하위 뷰 frame | 없음 (커밋 때 레이아웃) | 그 프레임부터 바로 새 값. 내려가는 view에 얹혀서 보임 |
| 하위 뷰 내용 (텍스트) | 없음 | 다시 그린 비트맵이 같은 프레임에 반영 |

트랜지션 애니메이션과 하위 뷰 변경이 **같은 프레임에 함께 합성**되니 둘이 어긋나 보이지 않는다. 트랜지션 자체도 영향을 받지 않는다. 레이아웃은 하위 뷰의 `bounds`, `center`를 바꿀 뿐, presented view의 `transform` 애니메이션을 지우거나 다시 시작하지 않는다.

이동 transform은 view의 크기를 바꾸지 않는다. 그래서 트랜지션 때문에 UIKit이 레이아웃을 예약하지는 않는다. 이 상황에서 레이아웃이 도는 것은 **직접 부른 `setNeedsLayout()` 때문**이다.

#### 주의: 애니메이션 중 frame을 읽으면 최종값이다

애니메이터 블록이 실행되는 순간 `presentedView.transform`의 **모델 값은 바로 최종값으로 바뀌고**, 중간값은 렌더 서버가 그린다. 그래서 트랜지션 도중 `view.frame`을 읽으면 화면에 보이는 위치가 아니라 **도착 위치**(화면 아래)가 나온다. 이 상태에서 `viewDidLayoutSubviews`가 돌면, 계산은 화면에 보이는 위치가 아니라 최종 위치를 기준으로 한다. 지금 화면에 보이는 값이 필요하면 `view.layer.presentation()?.frame`을 읽는다.

#### interactive 트랜지션은 조금 다르다

손가락으로 끄는 dismiss처럼 `UIViewControllerInteractiveTransitioning`에서 애니메이터를 일시정지해 두고 `fractionComplete`로 진행시키는 경우, 렌더 서버가 애니메이션을 스스로 진행시키지 않는다. pan 이벤트마다 메인 스레드가 진행도를 바꾸고, 그 값이 커밋돼야 화면이 갱신된다.

- 같은 런루프에서 진행도 변경과 `updateUI`가 함께 처리되면, **한 번의 커밋으로 같이 나간다.**
- 앞에서 "애니메이션 중에 메인 스레드가 막혀도 애니메이션은 계속 움직인다"고 했는데, interactive 트랜지션은 예외다. 그 프레임의 레이아웃이 무거우면 **끌기가 손가락을 늦게 따라온다.**

### 히치(hitch)는 어디서 생기나

한 프레임 안에 앱의 작업이 끝나지 않으면 그 프레임은 이전 화면을 그대로 보여 준다. 스크롤이 뚝뚝 끊기는 현상이다.

| 단계 | 느려지는 원인 |
|---|---|
| 이벤트 처리 | 메인 스레드에서 동기 I/O, 무거운 계산 |
| 제약 갱신, 레이아웃 | 복잡한 제약, 셀마다 제약 재생성, `layoutSubviews`의 무거운 작업 |
| 드로잉 | 큰 뷰의 `draw(_:)`, 큰 이미지 디코딩 |
| 렌더 서버 | 오프스크린 렌더링(마스크, `shadowPath` 없는 그림자), 과도한 투명 레이어 겹침 |

앞의 세 단계는 앱의 **커밋 히치**, 마지막은 **렌더 히치**로 구분된다. Instruments의 Animation Hitches 템플릿에서 둘을 나눠 볼 수 있다.

---

## Metal: 앱이 GPU에 직접 그리기

여기까지 본 경로는 두 가지다. 하나 더 있다.

| 경로 | 누가 그리나 | 렌더 서버가 받는 것 | 화면 반영 시점 |
|---|---|---|---|
| `draw(_:)` | 앱의 **CPU**가 비트맵을 그림 | 비트맵 | CATransaction 커밋 |
| 레이어 속성 (`backgroundColor`, `transform` …) | 렌더 서버가 **GPU**로 그리며 합성 | 레이어별 속성 | CATransaction 커밋 |
| Metal (`CAMetalLayer`, `MTKView`) | 앱이 **GPU**로 텍스처에 그림 | 다 그려진 텍스처 | 커밋과 **별개로** present |

세 경로 모두 마지막 합성은 렌더 서버가 GPU로 한다. **"Metal이라서 GPU를 쓴다"는 말은 차이를 설명하지 못한다.** 레이어 속성 경로도 GPU를 쓴다. 차이는 **합성 앞단에서 누가 무엇을 하느냐**에 있다.

### 예제: 흔들리는 커튼

세로 띠(세그먼트) 여러 개가 물리 계산에 따라 매 프레임 흔들리는 커튼을 두 방식으로 만든다고 하자.

**CALayer 방식.** 세그먼트 하나가 레이어 하나다.

```swift
// CADisplayLink 콜백, 매 프레임
updatePhysics(deltaTime: dt)

CATransaction.begin()
CATransaction.setDisableActions(true)        // 독립 CALayer는 속성을 바꾸면 0.25초 암시적 애니메이션이 붙음
for (i, segment) in segments.enumerated() {  // segments: [CALayer]
    segment.transform = transforms[i]
}
CATransaction.commit()
```

**Metal 방식.** 세그먼트 전체를 정점 배열 하나로 만들어 GPU에 한 번에 그리게 한다.

```swift
func draw(in view: MTKView) {
    let now = CACurrentMediaTime()
    let deltaTime = Float(min(now - lastFrameTime, 1.0 / 30.0))
    lastFrameTime = now
    let globalTime = Float(now - startTime)

    updatePhysics(deltaTime: deltaTime, globalTime: globalTime)
    let vertices = buildVertices(globalTime: globalTime)

    memcpy(vertexBuffer.contents(), vertices, vertices.count * MemoryLayout<Vertex>.stride)

    guard let drawable = currentDrawable,
          let descriptor = currentRenderPassDescriptor,
          let commandBuffer = commandQueue.makeCommandBuffer(),
          let encoder = commandBuffer.makeRenderCommandEncoder(descriptor: descriptor) else {
        return
    }

    encoder.setRenderPipelineState(pipelineState)
    encoder.setVertexBuffer(vertexBuffer, offset: 0, index: 0)
    encoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: vertices.count)
    encoder.endEncoding()

    commandBuffer.present(drawable)
    commandBuffer.commit()
}
```

### draw(in:)에서 GPU는 어디서 일하나

**`draw(in:)` 안에는 GPU가 직접 실행하는 줄이 없다.** 이 함수는 전부 CPU에서 돈다.

```swift
updatePhysics(...)                     // CPU: 물리 계산
let vertices = buildVertices(...)      // CPU: 정점 배열 생성
memcpy(vertexBuffer.contents(), ...)   // CPU: GPU도 읽을 수 있는 공유 메모리에 쓰기

encoder.setRenderPipelineState(...)    // CPU: "이 셰이더로"     ─┐
encoder.setVertexBuffer(...)           // CPU: "이 데이터로"     ├ 명령을 기록만 함
encoder.drawPrimitives(...)            // CPU: "삼각형을 그려라" ─┘
encoder.endEncoding()                  // CPU: 기록 끝

commandBuffer.present(drawable)        // CPU: "다 그리면 이 drawable을 표시해라"도 기록
commandBuffer.commit()                 // CPU: GPU에 제출. 기다리지 않고 바로 반환
```

encoder 호출은 실행이 아니라 **기록**이다. `drawPrimitives`를 부르는 순간 삼각형이 그려지는 게 아니다. CPU가 command buffer라는 할 일 목록에 명령을 적어 넣을 뿐이다. 앞에서 본 `setNeedsLayout`이 표시만 하는 것과 비슷하다.

GPU가 실제로 계산하는 코드는 Swift가 아니라 `.metal` 셰이더 파일에 있다.

```metal
vertex VertexOut vertex_main(...)     // 정점마다 GPU가 병렬 실행
fragment float4 fragment_main(...)    // 픽셀마다 GPU가 병렬 실행
```

`setRenderPipelineState(pipelineState)`는 이 두 함수를 "이걸로 그려라"라고 지정하는 줄이다. `commit()` 이후 GPU가 비동기로 다음을 처리한다.

1. `vertex_main`을 정점마다 실행해 화면상 위치를 정한다.
2. 삼각형이 덮는 픽셀을 계산한다(래스터라이징).
3. `fragment_main`을 픽셀마다 실행해 색을 정한다.
4. 결과를 drawable의 텍스처에 쓴다.

`draw(in:)`는 `commit()` 직후 끝난다. GPU 작업은 함수가 끝난 뒤에도 계속된다. 완료 시점이 필요하면 `commandBuffer.addCompletedHandler`를 쓴다.

`memcpy`도 CPU 작업이다. 다만 대상 버퍼가 `.storageModeShared`라서 GPU가 따로 복사하지 않고 같은 메모리를 읽는다. Apple Silicon은 CPU와 GPU가 메모리를 공유한다(unified memory). 흔히 "GPU 메모리에 올린다"고 하는 말은 여기서는 **"GPU가 읽을 수 있는 메모리에 CPU가 써 둔다"**는 뜻이다.

### 어디에 그리나: drawable 텍스처

```swift
guard let drawable = currentDrawable,               // ① CAMetalLayer가 빌려주는 텍스처
      let descriptor = currentRenderPassDescriptor, // ② "결과 픽셀을 ①에 써라"
```

- `currentDrawable`: `CAMetalLayer`가 가진 drawable 풀에서 하나를 빌려 온다. 그 안의 `drawable.texture`가 그릴 대상이다.
- 텍스처 크기는 화면 크기가 아니라 **`drawableSize`**, 즉 레이어 bounds × `contentsScale`이다.
- `currentRenderPassDescriptor`의 `colorAttachments[0].texture`가 이 텍스처로 설정돼 있다. `fragment_main`이 계산한 색이 여기에 기록된다.

`MTKView.framebufferOnly`의 기본값은 `true`다. 이 텍스처를 렌더 타깃으로만 쓰겠다는 뜻이고, GPU가 그에 맞게 최적화할 수 있다. 텍스처를 읽거나 복사할 일이 없으면 기본값을 그대로 둔다.

### 렌더 서버까지: 커밋을 타지 않는다

```
GPU: vertex_main → 래스터라이징 → fragment_main → drawable 텍스처에 기록
  → (GPU 작업이 끝나면) present
  → 렌더 서버가 그 텍스처를 CAMetalLayer의 내용으로 받아 다른 레이어와 합성
```

`CAMetalLayer.presentsWithTransaction`의 기본값은 `false`다. 이 경우 drawable은 **CATransaction 커밋과 상관없이**, GPU 렌더링이 끝나는 대로 렌더 서버에 넘어간다. 픽셀 데이터를 복사해 보내는 게 아니라, 앱의 GPU가 써 둔 텍스처를 렌더 서버가 그대로 가져다 쓴다.

이 글 앞부분과 연결하면 이렇다.

| | UIKit 뷰 | MTKView |
|---|---|---|
| 그리기를 부르는 것 | 레이아웃 사이클 (`setNeedsDisplay` → 커밋 때 `draw(_:)`) | MTKView 내부의 디스플레이 타이머가 매 프레임 `draw(in:)` 호출 |
| 화면 반영 | CATransaction 커밋 | `present` (커밋과 별개) |

`MTKView`는 기본적으로 `preferredFramesPerSecond`에 맞춰 메인 스레드에서 `draw(in:)`를 계속 부른다. `isPaused = true`, `enableSetNeedsDisplay = true`로 바꾸면 UIKit 뷰처럼 `setNeedsDisplay()`를 부를 때만 그리게 할 수 있다.

UI 변경과 Metal 프레임을 같은 프레임에 맞춰 보여야 할 때(예: 뷰 크기 변경과 Metal 내용이 어긋나 보일 때)만 `presentsWithTransaction = true`로 두고, 커밋과 함께 반영되게 한다.

### 비용 비교

| 비용 | CALayer | Metal |
|---|---|---|
| 물리 계산 (`updatePhysics`) | CPU, 개수에 비례 | CPU, 개수에 비례 (**같음**) |
| 앱 CPU의 그리기 준비 | 레이어 N개의 속성 설정 + 변경 표시 | 정점 배열 생성 + `memcpy` + 명령 기록 |
| 커밋 직렬화 | 변경된 레이어 N개분 | 없음 (레이어 1개, present는 커밋 밖) |
| 앱 쪽 GPU 렌더링 | 없음 | draw call 1번 (정점·픽셀 단위 병렬 연산) |
| 렌더 서버 합성 대상 | 레이어 N개 | 레이어 1개 |

정리하면 이렇다.

- **CALayer**: 앱은 레이어별 속성을 넘긴다. 미리 그려 둔 결과가 없으니 렌더 서버가 그 속성을 보고 레이어 N개를 그리며 합성한다. 개수가 늘면 앱 쪽 작업과 렌더 서버 작업이 함께 는다.
- **Metal**: 앱이 GPU로 커튼 전체를 텍스처 한 장에 **미리 그려 두고**, 렌더 서버는 그 한 장을 합성만 한다. 대신 합성 앞에 GPU 렌더링 단계가 하나 추가된다.

### 그래서 Metal이 빠른가

"GPU를 쓰니까 빠르다"가 아니다. **레이어 개수에 비례하던 비용**(속성 설정, 직렬화, 렌더 서버의 레이어별 처리)이 레이어 1개분으로 줄어드는 게 이점이다.

하지만 Metal도 CPU 비용이 0이 되지는 않는다.

- `updatePhysics`는 두 방식이 똑같다.
- `buildVertices`와 `memcpy`도 정점 수에 비례한다. 사각형 4000개면 정점이 24,000개다.

둘 다 개수에 비례한다(O(n)). 차이는 **상수**다. 레이어 객체 N개를 하나씩 건드리고 직렬화하는 것보다, 연속된 배열 하나를 채우는 쪽이 보통 훨씬 싸다. CPU 비용까지 없애려면 instancing이나 compute shader로 정점 생성과 물리 계산을 GPU로 옮겨야 한다.

개수에 따른 기대는 이렇다. 직접 측정한 수치는 아니고, 비용 구조에서 나오는 방향이다.

| 개수 | 기대 |
|---|---|
| 수백 개 | 레이어 수백 개는 실제 앱에서도 흔하다. 두 방식 모두 프레임 예산 안에 들어올 가능성이 높고, 차이도 작을 수 있다. |
| 수천 개 이상, 매 프레임 전부 변경 | CALayer 쪽 비용이 개수만큼 커져 프레임 예산에 가까워진다. Metal이 유리해진다. |

실제 차이는 같은 물리 로직으로 두 버전을 만들어 Instruments로 재야 한다. 메인 스레드 시간은 Time Profiler, GPU 쪽은 Metal System Trace로 본다.

### 커튼에 Metal을 쓴 진짜 이유: 표현력

속도보다 확실한 이유는 **모양**이다.

`CALayer`는 기본적으로 사각형이다. `transform`으로 회전, 크기, 원근은 줄 수 있지만 레이어 안쪽을 휘게 할 수는 없다. `CAShapeLayer`로 곡선을 만들 수는 있지만, 매 프레임 모양이 바뀌면 path를 새로 만들고 다시 래스터라이즈해야 해서 비싸다.

Metal에서는 정점을 원하는 만큼 두고 `vertex_main`에서 위치를 마음대로 옮길 수 있다. 천처럼 휘어지는 면, 둥근 끝 처리, `fragment_main`에서 픽셀마다 음영을 계산하는 효과가 모두 셰이더 몇 줄로 해결된다.

### 주의 1: 같은 버퍼를 매 프레임 덮어쓰면 안 된다

예제 코드는 이해를 위해 단순화했다. 그대로 쓰면 문제가 있다.

`commit()`은 GPU를 기다리지 않는다. GPU가 **이전 프레임의 `vertexBuffer`를 아직 읽고 있는데** CPU가 다음 프레임 `memcpy`로 같은 버퍼를 덮어쓸 수 있다. 그러면 화면이 순간적으로 깨진다.

보통은 버퍼를 3개 두고 돌려 쓴다(triple buffering).

```swift
let maxFramesInFlight = 3
let inFlightSemaphore = DispatchSemaphore(value: maxFramesInFlight)
var vertexBuffers: [MTLBuffer]     // 3개
var bufferIndex = 0

func draw(in view: MTKView) {
    inFlightSemaphore.wait()       // GPU가 3프레임 앞서 쓴 버퍼를 아직 쓰고 있으면 대기
    bufferIndex = (bufferIndex + 1) % maxFramesInFlight
    let vertexBuffer = vertexBuffers[bufferIndex]

    // ... updatePhysics, buildVertices, memcpy(vertexBuffer.contents(), ...)

    guard let drawable = view.currentDrawable,
          let descriptor = view.currentRenderPassDescriptor,
          let commandBuffer = commandQueue.makeCommandBuffer(),
          let encoder = commandBuffer.makeRenderCommandEncoder(descriptor: descriptor) else {
        inFlightSemaphore.signal() // 이번 프레임을 건너뛰면 바로 반납
        return
    }

    commandBuffer.addCompletedHandler { [inFlightSemaphore] _ in
        inFlightSemaphore.signal() // GPU가 이 버퍼를 다 쓰면 반납
    }

    // ... 인코딩, present, commit
}
```

### 주의 2: drawable은 늦게 가져온다

`currentDrawable`은 drawable 풀(보통 3개)이 모두 사용 중이면 **하나가 반납될 때까지 블록된다.** 최대 1초까지 기다린다. 그래서 물리 계산, 정점 생성 같은 CPU 작업을 먼저 끝내고 **인코딩 직전에** 가져온다. 예제 코드도 이 순서로 되어 있다.

---

## 직접 확인해 보기

각 단계에 로그를 찍으면 순서를 직접 볼 수 있다.

### 테스트 계층

```
ViewController.view (LogView "root")
 └ card (LogView "card")
     └ dot (DotView "dot")      ← draw(_:) 오버라이드
```

### 로그를 찍는 방법

```swift
class LogView: UIView {
    let name: String
    init(_ name: String) { self.name = name; super.init(frame: .zero) }
    required init?(coder: NSCoder) { fatalError() }

    override func updateConstraints() {
        print("[\(name)] updateConstraints")
        super.updateConstraints()
    }

    override func layoutSubviews() {
        print("[\(name)] layoutSubviews  start  size=\(bounds.size)")
        super.layoutSubviews()
        print("[\(name)] layoutSubviews  end")
    }
}

final class DotView: LogView {
    override func draw(_ rect: CGRect) {
        print("[\(name)] draw \(rect)")
        UIColor.systemRed.setFill()
        UIBezierPath(ovalIn: bounds).fill()
    }
}

final class ViewController: UIViewController {
    let card = LogView("card")
    let dot = DotView("dot")
    var cardHeight: NSLayoutConstraint!

    override func loadView() { view = LogView("root") }

    override func viewDidLoad() {
        super.viewDidLoad()
        // card, dot 추가 및 제약 설정 (생략)
        view.addGestureRecognizer(UITapGestureRecognizer(target: self, action: #selector(tap)))
    }

    override func viewWillLayoutSubviews() { print("[vc] viewWillLayoutSubviews") }
    override func viewDidLayoutSubviews()  { print("[vc] viewDidLayoutSubviews") }

    @objc func tap() {
        print("--- tap: constant 변경")
        cardHeight.constant += 40
        // updateConstraints는 표시된 뷰에만 불린다. 방향을 보려고 셋 다 표시
        [view, card, dot].forEach { $0.setNeedsUpdateConstraints() }
        print("--- tap: 핸들러 끝, card.height=\(card.bounds.height)")
    }
}
```

### 예상되는 순서

화면을 탭하면 이론상 다음 순서로 찍힌다.

```
--- tap: constant 변경
--- tap: 핸들러 끝, card.height=200.0         ← 아직 옛날 값
[dot]  updateConstraints                       ← 자식부터
[card] updateConstraints
[root] updateConstraints
[vc] viewWillLayoutSubviews
[root] layoutSubviews  start                   ← 부모부터
[root] layoutSubviews  end
[vc] viewDidLayoutSubviews
[card] layoutSubviews  start  size=(…, 240.0)  ← 새 값
[card] layoutSubviews  end
```

`dot`은 크기가 고정(예: 24×24)이고 `card` 안에서 위치만 바뀌는 구성이라고 가정했다.

볼 것:

| 확인할 것 | 근거가 되는 줄 |
|---|---|
| 핸들러 안에서는 처리되지 않는다 | 핸들러 끝에서도 높이가 200 |
| 제약 갱신은 자식 → 부모 | `dot` → `card` → `root` |
| 레이아웃은 부모 → 자식 | `root` → `card` |
| VC 훅은 루트 뷰 `layoutSubviews`의 앞뒤에 불린다 | `root` 줄을 감싸고 있음 |
| 위치만 바뀌면 `layoutSubviews`가 불리지 않는다 | `dot layoutSubviews`가 없음 |
| 레이아웃이 바뀌어도 다시 그리지 않는다 | `dot draw`가 없음 |

`dot`이 `card`를 꽉 채우게 제약을 바꾸고 `contentMode`를 `.redraw`로 두면, `[dot] layoutSubviews`와 `[dot] draw`가 추가로 찍힌다.

---

## 정리

| 단계 | 하는 일 | 방향 | 오버라이드 | 예약 | 즉시 |
|---|---|---|---|---|---|
| (iOS 26) Update Properties | 레이아웃과 무관한 속성 갱신 | 부모 → 자식 | `updateProperties()` | `setNeedsUpdateProperties()` | `updatePropertiesIfNeeded()` |
| Update Constraints | 제약 추가, 수정 | 자식 → 부모 | `updateConstraints()` | `setNeedsUpdateConstraints()` | `updateConstraintsIfNeeded()` |
| Layout | frame 확정 | 부모 → 자식 | `layoutSubviews()` | `setNeedsLayout()` | `layoutIfNeeded()` |
| Display | 내용을 비트맵으로 | 표시된 뷰만 | `draw(_:)` | `setNeedsDisplay()` | — |
| Commit | 레이어 트리를 렌더 서버로 | — | — | (자동) | `CATransaction.flush()` |
| (Metal) Draw | 앱이 GPU로 텍스처에 그림 | — | `draw(in:)` | MTKView 타이머 | — |

- 변경은 **표시만** 하고, 처리는 런루프가 잠들기 직전 **CATransaction 커밋 때 한 번에** 한다.
- 제약은 **자식부터**, 레이아웃은 **부모부터**.
- frame은 `viewDidLayoutSubviews` 또는 `layoutSubviews`의 `super` 호출 뒤에만 믿는다.
- 지금 당장 결과가 필요하면 `layoutIfNeeded()`를 **공통 조상**에 부른다.
- 크기와 위치 변경은 다시 그리지 않는다. `draw(_:)`는 비싸니 레이어 속성으로 대신할 수 있는지 먼저 본다.
- 앱의 일은 커밋까지다. 합성과 애니메이션 프레임 계산은 렌더 서버가 한다.
- Metal도 합성은 렌더 서버가 GPU로 한다. 차이는 앱이 합성 앞단에서 GPU로 미리 그려 **레이어 1개**로 넘기고, 커밋과 별개로 present한다는 점이다.
- Metal의 이점은 "GPU를 쓴다"가 아니라 **레이어 개수에 비례하는 비용이 사라지고, 정점 단위로 모양을 자유롭게 만들 수 있다**는 데 있다. 물리 계산 같은 CPU 작업은 그대로 남는다.

다음 글에서는 같은 내용을 AppKit에서 본다. NSView는 레이어가 기본이 아니었던 역사 때문에 `wantsLayer`, `updateLayer()`, `viewWillDraw()`처럼 UIKit에 없는 단계와 선택지가 있다.
