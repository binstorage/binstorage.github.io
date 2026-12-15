---
layout: post
title: "Metal은 GPU에서 무엇을 하는가 — CALayer와 비교한 그리기 경로와 셰이더"
date: 2026-12-15
categories: [iOS]
description: "Metal을 쓰면 GPU로 그린다고 하지만, MTKView의 draw(in:)는 전부 CPU에서 돈다. CPU는 무엇을 하고 GPU는 무엇을 하는지, 셰이더 함수는 왜 .metal 파일에 따로 써야 하는지, 그린 결과가 커밋을 거치지 않고 렌더 서버까지 가는 경로를 흔들리는 커튼 예제로 정리한다. CALayer 방식과 비용을 비교하고, 정점 계산을 셰이더로 옮기면 무엇이 달라지는지 짚는다."
---

> 이 글은 [UIKit의 레이아웃과 드로잉 사이클]({% post_url 2026-11-27-uikit-layout-draw-cycle %})의 후속 글이다. 런루프, CATransaction 커밋, 렌더 서버는 앞 글에서 설명했다.

앞 글에서 본 UIKit 뷰는 커밋 때 그려지고, 커밋된 레이어 트리를 렌더 서버가 GPU로 합성한다. Metal은 이 흐름을 따르지 않는다. 앱이 직접 GPU에 그리게 하고, 결과를 커밋과 상관없이 렌더 서버에 넘긴다.

"Metal은 GPU로 그린다"는 말은 틀리지 않았지만, 그것만으로는 실제 코드를 읽을 때 헷갈린다. `draw(in:)`를 열어 보면 GPU에서 돌아가는 줄이 하나도 없기 때문이다. 이 글은 Metal에서 CPU가 하는 일과 GPU가 하는 일을 나눠서 본다.

---

## 그리기 경로 세 가지

| 경로 | 누가 그리나 | 렌더 서버가 받는 것 | 화면 반영 시점 |
|---|---|---|---|
| `draw(_:)` | 앱의 **CPU**가 비트맵을 그림 | 비트맵 | CATransaction 커밋 |
| 레이어 속성 (`backgroundColor`, `transform` …) | 렌더 서버가 **GPU**로 그리며 합성 | 레이어별 속성 | CATransaction 커밋 |
| Metal (`CAMetalLayer`, `MTKView`) | 앱이 **GPU**로 텍스처에 그림 | 다 그려진 텍스처 | 커밋과 **별개로** present |

세 경로 모두 마지막 합성은 렌더 서버가 GPU로 한다. 레이어 속성 경로도 GPU를 쓴다. 그래서 "Metal이라서 GPU를 쓴다"는 말로는 차이가 설명되지 않는다. 차이는 **합성 앞단에서 누가 무엇을 하느냐**에 있다.

UIKit 뷰의 변경(`backgroundColor`, frame, bounds, 라벨 텍스트)별로 앱의 CPU와 렌더 서버의 GPU가 각각 무엇을 하는지는 앞 글의 [어디까지 CPU고, 어디부터 GPU인가]({% post_url 2026-11-27-uikit-layout-draw-cycle %}#어디까지-cpu고-어디부터-gpu인가)에 정리했다.

---

## 예제: 흔들리는 커튼

세로 띠 40개가 물리 계산에 따라 매 프레임 흔들리는 커튼을 두 방식으로 만든다고 하자. 띠 하나는 위에서 아래로 12개의 점(11칸)으로 이뤄지고, 점마다 좌우로 밀린 정도(`offsetX`)를 물리로 계산한다.

**CALayer 방식.** 띠(세그먼트) 하나가 레이어 하나다.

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

**Metal 방식.** 커튼 전체를 삼각형 배열 하나로 만들어 GPU에 한 번에 그리게 한다. 칸 하나는 삼각형 2개(정점 6개)이고, 띠 끝의 둥근 마무리는 삼각형 10개다. 정점은 몸통 40 × 11 × 6 = 2,640개, 끝 40 × 10 × 3 = 1,200개, 합해서 3,840개다.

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

`buildVertices`는 띠마다, 칸마다 네 꼭짓점의 화면 좌표를 계산해 배열에 넣는다.

```swift
let leftTop  = Vertex(position: SIMD2(leftBaseX + offsetTop, topY), shade: shadeTop)
let rightTop = Vertex(position: SIMD2(rightBaseX + offsetTop, topY), shade: shadeTop)
// leftBottom, rightBottom도 같은 식
vertices.append(leftTop); vertices.append(rightTop); vertices.append(leftBottom)    // 삼각형 1
vertices.append(rightTop); vertices.append(rightBottom); vertices.append(leftBottom) // 삼각형 2
```

---

## draw(in:)는 전부 CPU에서 돈다

**`draw(in:)` 안에는 GPU가 직접 실행하는 줄이 없다.**

```swift
updatePhysics(...)                     // CPU: 물리 계산
let vertices = buildVertices(...)      // CPU: 정점 좌표 계산
memcpy(vertexBuffer.contents(), ...)   // CPU: GPU도 읽을 수 있는 공유 메모리에 쓰기

encoder.setRenderPipelineState(...)    // CPU: "이 셰이더로"     ─┐
encoder.setVertexBuffer(...)           // CPU: "이 데이터로"     ├ 명령을 기록만 함
encoder.drawPrimitives(...)            // CPU: "삼각형을 그려라" ─┘
encoder.endEncoding()                  // CPU: 기록 끝

commandBuffer.present(drawable)        // CPU: "다 그리면 이 drawable을 표시해라"도 기록
commandBuffer.commit()                 // CPU: GPU에 제출. 기다리지 않고 바로 반환
```

encoder 호출은 실행이 아니라 **기록**이다. `drawPrimitives`를 부르는 순간 삼각형이 그려지는 게 아니다. CPU가 command buffer라는 할 일 목록에 명령을 적어 넣을 뿐이다. UIKit의 `setNeedsLayout`이 표시만 해 두는 것과 비슷하다.

`draw(in:)`는 `commit()` 직후 끝나고, GPU 작업은 그 뒤에 비동기로 진행된다. 완료 시점이 필요하면 `commandBuffer.addCompletedHandler`를 쓴다.

`memcpy`도 CPU 작업이다. 대상 버퍼가 `.storageModeShared`라서 GPU가 따로 복사하지 않고 같은 메모리를 읽는다. Apple Silicon은 CPU와 GPU가 메모리를 공유한다(unified memory). 흔히 "GPU 메모리에 올린다"고 하는 말은 여기서는 **"GPU가 읽을 수 있는 메모리에 CPU가 써 둔다"**는 뜻이다.

---

## 그러면 GPU는 무엇을 하나

GPU가 실행하는 코드는 Swift가 아니라 `.metal` 셰이더 파일에 있다. 이 예제의 셰이더는 이게 전부다.

```metal
vertex VertexOut vertex_main(uint vertexID [[vertex_id]],
                             constant Vertex *vertices [[buffer(0)]]) {
    VertexOut out;
    out.position = float4(vertices[vertexID].position, 0.0, 1.0);
    out.shade = vertices[vertexID].shade;
    return out;
}

fragment float4 fragment_main(VertexOut in [[stage_in]]) {
    float3 baseColor = float3(0.55, 0.15, 0.2); // 커튼 색 (와인레드)
    float3 color = baseColor + in.shade * 0.3;  // 흔들림에 따른 명암
    return float4(color, 1.0);
}
```

`vertex_main`을 보면 이상한 점이 있다. **계산을 하지 않는다.** CPU가 `buildVertices`에서 화면 좌표까지 다 구해 뒀기 때문에, 받은 값을 그대로 넘길 뿐이다. 정점 위치, 흔들림, 명암값은 전부 CPU가 정했다.

그래도 GPU는 많은 일을 한다. CPU가 정한 건 **꼭짓점**이고, 화면에 실제로 칠해야 하는 건 **픽셀**이기 때문이다. `commit()` 뒤에 GPU는 이렇게 처리한다.

| 단계 | 개수 | 하는 일 |
|---|---|---|
| `vertex_main` | 정점 3,840개 | 이 예제에서는 위치와 shade를 넘기기만 함 |
| 래스터라이징 | 삼각형 1,280개 | 삼각형마다 안에 들어가는 픽셀을 찾음 |
| 보간 | 픽셀마다 | 꼭짓점 세 개의 `shade`를 픽셀 위치에 맞게 섞음 |
| `fragment_main` | 픽셀마다 | 픽셀 하나의 색을 계산 |
| 기록 | 픽셀마다 | 결과를 drawable 텍스처에 씀 |

커튼이 화면을 가득 채우면 픽셀은 프레임마다 약 300만 개다. 정점 수천 개와는 자릿수가 다르다.

비유하면 CPU는 "꼭짓점은 여기, 여기, 여기"라고 좌표 몇천 개를 찍어 주고, GPU는 그 삼각형들의 안쪽을 픽셀 수백만 개로 칠한다. `draw(_:)`에서는 이 칠하는 일까지 CPU가 한 픽셀씩 했다. Metal에서 GPU로 넘어간 것은 이 부분이다.

---

## 셰이더 파일은 무엇이 다른가

`draw(in:)`가 기록한 "이 셰이더로 그려라"의 셰이더가 `vertex_main`, `fragment_main`이다. 이 함수들은 Swift 파일이 아니라 `.metal` 파일에 써야 한다. 이유는 세 가지다.

### 1. 실행하는 프로세서가 다르다

Swift 코드는 CPU의 명령어(arm64)로 컴파일된다. GPU는 명령어 집합이 전혀 다른 별개의 프로세서라서 이 코드를 실행할 수 없다. GPU에서 돌릴 코드는 GPU용으로 컴파일되는 언어로 따로 써야 하고, 그게 Metal Shading Language(MSL)다. C++ 기반이지만 동적 메모리 할당, 예외, 가상 함수 같은 기능이 빠져 있다.

| | `.swift` | `.metal` |
|---|---|---|
| 언어 | Swift | Metal Shading Language |
| 빌드 결과 | 앱 실행 파일 (CPU 기계어) | `default.metallib` (중간 표현, AIR) |
| GPU 기계어가 되는 시점 | — | 런타임에 파이프라인을 만들 때 |
| 누가 실행하나 | CPU | GPU |

`.metal` 파일은 빌드할 때 기기 GPU의 기계어까지 가지 않는다. 중간 표현으로 앱 번들에 들어가고, 실제 기기 GPU에 맞는 코드로 바꾸는 일은 런타임에 파이프라인을 만들 때 일어난다. 파이프라인 생성이 비싸서 `draw(in:)`가 아니라 초기화 때 한 번만 한다.

```swift
let library = device.makeDefaultLibrary()                    // 번들의 default.metallib
let vertexFunc = library.makeFunction(name: "vertex_main")   // 이름(문자열)으로 찾음
let fragmentFunc = library.makeFunction(name: "fragment_main")

let descriptor = MTLRenderPipelineDescriptor()
descriptor.vertexFunction = vertexFunc
descriptor.fragmentFunction = fragmentFunc
descriptor.colorAttachments[0].pixelFormat = colorPixelFormat
pipelineState = try device.makeRenderPipelineState(descriptor: descriptor) // 여기서 GPU 기계어로
```

Swift에서 셰이더 함수를 직접 부를 수 없고 이름으로 찾아야 한다. 이름을 틀리면 컴파일 에러가 아니라 런타임에 `nil`이 나온다.

### 2. 함수를 부르는 쪽이 다르다

Swift 함수는 내가 부르고, 한 번 부르면 한 번 실행된다. 셰이더 함수는 내가 부르지 않는다. `vertex_main()`을 호출하는 줄은 앱 어디에도 없다. `drawPrimitives(vertexCount: 3840)`을 기록해 두면 GPU가 `vertex_main`을 정점 3,840개에 대해 **동시에** 실행한다. `fragment_main`은 픽셀 수만큼 실행된다.

그래서 셰이더 함수에는 `for` 문이 없다. "정점 하나(픽셀 하나)에 무엇을 할지"만 적고, 반복은 GPU가 수천 개의 스레드로 나눠서 한다. 대신 각 실행은 서로를 모른다. 옆 정점의 결과를 기다리거나 공유 변수에 누적하는 식으로 짜지 않는다.

### 3. 파이프라인의 정해진 자리에 끼워진다

`vertex`, `fragment` 키워드는 이 함수가 렌더 파이프라인의 어느 단계에 들어가는지 표시한다.

```
vertex_main (내가 작성) → 래스터라이징, 보간 (GPU 고정 단계) → fragment_main (내가 작성) → 텍스처에 기록
```

가운데 단계는 내가 쓰지 않는다. GPU가 정해진 방식으로 처리한다. 셰이더 함수는 그 앞뒤에 비워 둔 자리에 끼우는 코드다. Metal에는 기본으로 제공되는 셰이더가 없어서, `vertexFunction`을 지정하지 않으면 파이프라인을 만들 수 없다.

속성(`[[...]]`)은 고정 단계와 주고받는 값을 표시한다.

| 속성 | 뜻 |
|---|---|
| `[[vertex_id]]` | GPU가 채워 주는 정점 번호 |
| `[[buffer(0)]]` | Swift의 `setVertexBuffer(_:offset:index: 0)`로 넘긴 버퍼 |
| `[[position]]` | 래스터라이저가 위치로 쓸 필드 |
| `[[stage_in]]` | 래스터라이저가 정점 값을 픽셀 위치에 맞게 보간해 넘긴 값 |

`fragment_main`의 `in.shade`는 꼭짓점 세 개의 `shade`를 픽셀 위치에 따라 섞은 값이다. 커튼의 명암이 칸 경계에서 뚝 끊기지 않고 부드럽게 이어지는 이유다.

---

## CPU와 GPU가 데이터를 주고받는 방법

Swift와 MSL은 서로의 타입을 모른다. 둘을 잇는 건 **버퍼의 바이트**와 **인덱스 번호**뿐이다. 그래서 같은 구조체를 양쪽에 따로 선언한다.

```swift
// Swift
struct Vertex {
    var position: SIMD2<Float>
    var shade: Float
}
```

```metal
// MSL
struct Vertex {
    float2 position;
    float shade;
};
```

GPU는 버퍼를 MSL 구조체 정의대로 잘라 읽는다. 두 선언의 크기와 정렬이 다르면 에러 없이 엉뚱한 값을 읽고 화면이 깨진다. 위 구조체는 양쪽 모두 stride가 16바이트라서 맞는다. 버퍼 크기를 계산할 때 `MemoryLayout<Vertex>.size`(12)가 아니라 `.stride`(16)를 쓰는 이유다. MSL의 `float3`처럼 크기가 직관과 다른 타입(12가 아니라 16바이트)을 쓸 때 특히 주의한다.

---

## 어디에 그리나: drawable 텍스처

```swift
guard let drawable = currentDrawable,               // ① CAMetalLayer가 빌려주는 텍스처
      let descriptor = currentRenderPassDescriptor, // ② "결과 픽셀을 ①에 써라"
```

- `currentDrawable`: `CAMetalLayer`가 가진 drawable 풀에서 하나를 빌려 온다. 그 안의 `drawable.texture`가 그릴 대상이다.
- 텍스처 크기는 화면 크기가 아니라 **`drawableSize`**, 즉 레이어 bounds × `contentsScale`이다. 앞에서 말한 픽셀 수는 이 크기에서 나온다.
- `currentRenderPassDescriptor`의 `colorAttachments[0].texture`가 이 텍스처로 설정돼 있다. `fragment_main`이 계산한 색이 여기에 기록된다.

`MTKView.framebufferOnly`의 기본값은 `true`다. 이 텍스처를 렌더 타깃으로만 쓰겠다는 뜻이고, GPU가 그에 맞게 최적화할 수 있다. 텍스처를 읽거나 복사할 일이 없으면 기본값을 그대로 둔다.

---

## 렌더 서버까지: 커밋을 타지 않는다

```
GPU: vertex_main → 래스터라이징 → fragment_main → drawable 텍스처에 기록
  → (GPU 작업이 끝나면) present
  → 렌더 서버가 그 텍스처를 CAMetalLayer의 내용으로 받아 다른 레이어와 합성
```

`CAMetalLayer.presentsWithTransaction`의 기본값은 `false`다. 이 경우 drawable은 **CATransaction 커밋과 상관없이**, GPU 렌더링이 끝나는 대로 렌더 서버에 넘어간다. 픽셀 데이터를 복사해 보내는 게 아니라, 앱의 GPU가 써 둔 텍스처를 렌더 서버가 그대로 가져다 쓴다.

| | UIKit 뷰 | MTKView |
|---|---|---|
| 그리기를 부르는 것 | 레이아웃 사이클 (`setNeedsDisplay` → 커밋 때 `draw(_:)`) | MTKView 내부의 디스플레이 타이머가 매 프레임 `draw(in:)` 호출 |
| 화면 반영 | CATransaction 커밋 | `present` (커밋과 별개) |

`MTKView`는 기본적으로 `preferredFramesPerSecond`에 맞춰 메인 스레드에서 `draw(in:)`를 계속 부른다. `isPaused = true`, `enableSetNeedsDisplay = true`로 바꾸면 UIKit 뷰처럼 `setNeedsDisplay()`를 부를 때만 그리게 할 수 있다.

UI 변경과 Metal 프레임을 같은 프레임에 맞춰 보여야 할 때(예: 뷰 크기 변경과 Metal 내용이 어긋나 보일 때)만 `presentsWithTransaction = true`로 두고, 커밋과 함께 반영되게 한다.

---

## 비용 비교

| 비용 | CALayer | Metal |
|---|---|---|
| 물리 계산 (`updatePhysics`) | CPU, 개수에 비례 | CPU, 개수에 비례 (**같음**) |
| 앱 CPU의 그리기 준비 | 레이어 N개의 속성 설정 + 변경 표시 | 정점 배열 생성 + `memcpy` + 명령 기록 |
| 커밋 직렬화 | 변경된 레이어 N개분 | 없음 (레이어 1개, present는 커밋 밖) |
| 앱 쪽 GPU 렌더링 | 없음 | draw call 1번 (래스터라이징, 픽셀 단위 병렬 연산) |
| 렌더 서버 합성 대상 | 레이어 N개 | 레이어 1개 |

- **CALayer**: 앱은 레이어별 속성을 넘긴다. 미리 그려 둔 결과가 없으니 렌더 서버가 그 속성을 보고 레이어 N개를 그리며 합성한다. 개수가 늘면 앱 쪽 작업과 렌더 서버 작업이 함께 는다.
- **Metal**: 앱이 GPU로 커튼 전체를 텍스처 한 장에 **미리 그려 두고**, 렌더 서버는 그 한 장을 합성만 한다. 대신 합성 앞에 GPU 렌더링 단계가 하나 추가된다.

### 그래서 Metal이 빠른가

"GPU를 쓰니까 빠르다"가 아니다. **레이어 개수에 비례하던 비용**(속성 설정, 직렬화, 렌더 서버의 레이어별 처리)이 레이어 1개분으로 줄어드는 게 이점이다.

Metal도 CPU 비용이 0이 되지는 않는다. `updatePhysics`는 두 방식이 똑같고, `buildVertices`와 `memcpy`도 정점 수에 비례한다. 둘 다 개수에 비례한다(O(n)). 차이는 **상수**다. 레이어 객체 N개를 하나씩 건드리고 직렬화하는 것보다, 연속된 배열 하나를 채우는 쪽이 보통 훨씬 싸다.

개수에 따른 기대는 이렇다. 직접 측정한 수치는 아니고, 비용 구조에서 나오는 방향이다.

| 개수 | 기대 |
|---|---|
| 수백 개 | 레이어 수백 개는 실제 앱에서도 흔하다. 두 방식 모두 프레임 예산 안에 들어올 가능성이 높고, 차이도 작을 수 있다. |
| 수천 개 이상, 매 프레임 전부 변경 | CALayer 쪽 비용이 개수만큼 커져 프레임 예산에 가까워진다. Metal이 유리해진다. |

실제 차이는 같은 물리 로직으로 두 버전을 만들어 Instruments로 재야 한다. 메인 스레드 시간은 Time Profiler, GPU 쪽은 Metal System Trace로 본다.

### 커튼에 Metal을 쓴 진짜 이유: 표현력

속도보다 확실한 이유는 **모양**이다.

`CALayer`는 기본적으로 사각형이다. `transform`으로 회전, 크기, 원근은 줄 수 있지만 레이어 안쪽을 휘게 할 수는 없다. `CAShapeLayer`로 곡선을 만들 수는 있지만, 매 프레임 모양이 바뀌면 path를 새로 만들고 다시 래스터라이즈해야 해서 비싸다.

Metal에서는 정점을 원하는 만큼 두고 위치를 마음대로 정할 수 있다. 천처럼 휘어지는 면, 띠 끝의 둥근 마무리, 흔들림에 따라 부드럽게 바뀌는 명암이 모두 삼각형과 셰이더 몇 줄로 해결된다.

---

## 정점 계산을 셰이더로 옮기면

지금 구조에서는 CPU가 정점 3,840개의 좌표를 다 계산하고 `vertex_main`은 넘기기만 한다. 이 계산을 `vertex_main`으로 옮길 수 있다.

CPU는 물리 결과인 `offsetX`(띠 40개 × 점 12개 = 480개)와 시간 같은 값 몇 개만 넘긴다. 각 정점은 GPU가 `vertex_id`를 보고 "몇 번째 띠의 몇 번째 칸, 그중 어느 꼭짓점인지"를 역산해 직접 계산한다.

```metal
struct CurtainUniforms {
    float time;
    uint numColumns;
    uint numRows;
    float revealDuration;
    float staggerPerColumn;
};

vertex VertexOut curtain_vertex(uint vid [[vertex_id]],
                                constant float *offsetX [[buffer(0)]],          // [띠 * numRows + 점]
                                constant CurtainUniforms &u [[buffer(1)]]) {
    uint cells = u.numRows - 1;
    uint c = vid / (cells * 6);   // 몇 번째 띠
    uint r = (vid / 6) % cells;   // 몇 번째 칸
    uint corner = vid % 6;        // buildVertices와 같은 순서:
                                  // leftTop, rightTop, leftBottom, rightTop, rightBottom, leftBottom
    bool isRight  = corner == 1 || corner == 3 || corner == 4;
    bool isBottom = corner == 2 || corner == 4 || corner == 5;

    uint row = isBottom ? r + 1 : r;
    float offset = offsetX[c * u.numRows + row];

    float colWidth = 2.0 / float(u.numColumns);
    float gap = colWidth * 0.06;
    float x = -1.0 + float(c) * colWidth + gap * 0.5 + (isRight ? colWidth - gap : 0.0) + offset;

    float reveal = saturate((u.time - float(c) * u.staggerPerColumn) / u.revealDuration);
    float eased = 1.0 - pow(1.0 - reveal, 3.0);
    float restY = 1.0 - float(row) / float(cells) * 2.0;
    float y = 1.0 - (1.0 - restY) * eased;

    VertexOut out;
    out.position = float4(x, y, 0.0, 1.0);
    out.shade = abs(offset) * 8.0;
    return out;
}
// 띠 끝의 둥근 마무리는 vid가 몸통 정점 수(2,640) 이상일 때 같은 방식으로 계산한다. 생략.
```

```swift
updatePhysics(...)                                     // CPU에 그대로 남음
memcpy(offsetBuffer.contents(), offsets, 480 * 4)      // 약 60KB → 약 2KB
encoder.setVertexBuffer(offsetBuffer, offset: 0, index: 0)
encoder.setVertexBytes(&uniforms, length: MemoryLayout<CurtainUniforms>.stride, index: 1)
encoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: 3840)
```

정점 배열이 아예 없어도 된다. `drawPrimitives`는 "정점 3,840개를 처리하라"는 명령일 뿐이고, 각 정점의 위치는 `vertex_main`이 `vertex_id`로 만들어 낸다. 이제 `vertex_main`이 실제로 일을 한다.

**물리까지 옮기기는 맞지 않는다.** compute shader로 옮길 수는 있지만 이 예제에서는 이득이 없다.

- 같은 띠 안에서 점 `r`은 방금 갱신한 점 `r - 1`의 값을 읽는다. 점끼리는 순서대로 계산해야 하고, 병렬로 돌릴 수 있는 건 띠 40개뿐이다.
- 스레드 40개는 GPU에게 너무 작은 일이라 제출 비용이 더 클 수 있다.
- 터치 입력도 매 프레임 GPU로 넘겨야 해서 구조만 복잡해진다.

**정점 계산을 옮겨도 이 예제는 빨라지지 않을 가능성이 높다.** 정점 3,840개는 CPU에게도 가벼운 일이다. 정점이 수십만 개로 늘거나, CPU가 다른 일로 바쁠 때 의미가 생긴다. 어느 쪽이든 측정으로 확인해야 한다.

---

## 주의 1: 같은 버퍼를 매 프레임 덮어쓰면 안 된다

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

정점 계산을 셰이더로 옮긴 버전도 `offsetBuffer`에 같은 문제가 있다. `setVertexBytes`로 넘기는 값은 명령에 복사되므로 괜찮다.

## 주의 2: drawable은 늦게 가져온다

`currentDrawable`은 drawable 풀(보통 3개)이 모두 사용 중이면 **하나가 반납될 때까지 블록된다.** 최대 1초까지 기다린다. 그래서 물리 계산, 정점 생성 같은 CPU 작업을 먼저 끝내고 **인코딩 직전에** 가져온다. 예제 코드도 이 순서로 되어 있다.

---

## 정리

| | CPU | GPU |
|---|---|---|
| 물리 계산 | `updatePhysics` | — |
| 정점 좌표 | `buildVertices` (셰이더로 옮길 수 있음) | `vertex_main` |
| 명령 기록, 제출 | `draw(in:)`의 encoder 호출, `commit()` | — |
| 삼각형 → 픽셀 | — | 래스터라이징, 보간 |
| 픽셀 색 | — | `fragment_main` |
| 합성 | — | 렌더 서버 |

- `draw(in:)`는 전부 CPU에서 돈다. encoder 호출은 GPU에 줄 명령을 **기록**할 뿐이다.
- GPU가 실행하는 코드는 `.metal` 파일의 셰이더 함수다. GPU는 CPU와 명령어가 다른 프로세서라서 Swift를 실행할 수 없고, 셰이더 함수는 내가 부르지 않고 GPU가 정점마다, 픽셀마다 동시에 실행한다.
- 이 예제에서 CPU는 꼭짓점을 정하고, GPU는 그 안의 픽셀 수백만 개를 칠한다.
- Metal도 합성은 렌더 서버가 GPU로 한다. 차이는 앱이 합성 앞단에서 GPU로 미리 그려 **레이어 1개**로 넘기고, 커밋과 별개로 present한다는 점이다.
- Metal의 이점은 "GPU를 쓴다"가 아니라 **레이어 개수에 비례하는 비용이 사라지고, 정점 단위로 모양을 자유롭게 만들 수 있다**는 데 있다. 물리 계산 같은 CPU 작업은 그대로 남는다.
