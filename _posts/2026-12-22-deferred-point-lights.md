---
title: "3. Deferred 렌더링과 점광원 1,024개 — 세 가지 경로를 만들어 비교하기"
date: 2026-12-22 21:56:41 +0900
categories: [탱크 게임, 조명과 후처리]
tags: [dx12, deferred, g-buffer, point-light, pix, linear-workflow]
mermaid: true
image:
  path: /assets/img/posts/deferred/lights_1024.jpg
  alt: 점광원 1,024개를 켠 화면
---

> **한 줄 요약**: 물체를 그리면서 바로 조명을 계산하지 않고, 화면 픽셀마다 재료(색 · 노멀 · 재질 · 깊이)를 **G-Buffer**에 적어 둔 뒤 조명을 나중에 한 번 계산합니다. 점광원은 저마다 **화면에서 덮는 사각형만** 그려 더합니다. 점광원 1,024개에서 GPU 프레임이 24.0 ms에서 5.1 ms가 됐습니다.
{: .prompt-info }

## 결과

| 점광원 | Forward | Deferred 풀스크린 | Deferred 조명 영역 |
| --- | --- | --- | --- |
| 0 | **0.55** | 0.68 | 0.67 |
| 16 | **0.66** | 0.71 | 0.73 |
| 64 | 1.10 | 1.00 | **0.95** |
| 256 | 4.42 | 2.24 | **1.57** |
| 1,024 | 22.94 | 8.22 | **4.07** |

_조명 관련 패스의 GPU 시간(ms, PIX)._

조명이 적을 때는 Forward가 이깁니다. 순위는 약 30개에서 뒤집힙니다. 세 경로를 모두 엔진에 넣어 두고 L 키로 바꿔 가며 쟀습니다.

![G-Buffer](/assets/img/posts/deferred/gbuffer.jpg)
_왼쪽 위부터 알베도, 노멀, 깊이, 최종 화면._

## 전체 흐름

```mermaid
flowchart TB
    A["불투명 물체"] -->|"MRT 4장 + 깊이"| G["G-Buffer<br/>알베도 · 노멀 · 재질 · 발광"]
    G --> S["SSAO (Compute)"]
    S --> L["라이팅 패스<br/>풀스크린 삼각형 1번<br/>해 · 그림자 · 반사"]
    L -->|"가산 블렌딩"| P["점광원 패스<br/>점광원마다 사각형 1개"]
    P --> F["Forward<br/>스카이 · 연막 · 반투명"]
    F --> H["HDR 타깃 → Bloom · 톤매핑"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| G-Buffer 구성 | [Engine_Config.h L179–L201](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Config.h#L179-L201) | 포맷 4개, 픽셀당 28 B |
| G-Buffer 쓰기 | [Default.hlsl L359–L395](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L359-L395) | 조명 대신 재료를 적는 PS |
| 패스 순서 | [Renderer_Lighting.cpp L64–L204](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Lighting.cpp#L64-L204) | 기하 → 라이팅 → 점광원 → Forward |
| 위치 복원 | [DeferredLighting.hlsl L42–L47](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L42-L47) | 깊이 + 역 ViewProj |
| 라이팅 PS | [DeferredLighting.hlsl L195–L282](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L195-L282) | 해 · 그림자 · AO · 반사 |
| 점광원 사각형 | [DeferredLighting.hlsl L66–L110](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L66-L110) | 구를 화면에 투영 |
| 점광원 PS | [DeferredLighting.hlsl L112–L139](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L112-L139) | 반경 검사 뒤 조명 |
| 점광원 목록 | [LightMgr.cpp L11–L65](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/LightMgr.cpp#L11-L65) | 수명 · 페이드 · 업로드 |
| 조명 함수 (공용) | [LightingUtil.hlsl L57–L125](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/LightingUtil.hlsl#L57-L125) | Blinn-Phong, 거칠기 반영 프레넬 |
| Forward 경로 | [Renderer_Lighting.cpp L8–L57](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Lighting.cpp#L8-L57), [Default.hlsl L399–L485](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L399-L485) | 비교 대상 |

## 1. Forward의 비용은 어디서 오나

Forward는 물체를 그리는 픽셀 셰이더 안에서 모든 조명을 돕니다([Common.hlsl L396–L402](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L396-L402)).

비용은 **그려진 픽셀 수 x 조명 수**입니다. 여기서 "그려진 픽셀"에는 나중에 다른 물체에 덮일 픽셀도 들어갑니다. 지형을 그리고 그 위에 나무를 그리면, 나무에 가려진 지형 픽셀의 조명 1,024개는 계산하고 버린 것입니다.

Deferred는 조명을 뒤로 미룹니다. 마지막에 화면에 남은 픽셀만 한 번씩 계산합니다.

## 2. G-Buffer: 조명에 필요한 것만 적는다

[Default.hlsl L389–L394](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L389-L394)

```hlsl
GBufferOut gout;
gout.Albedo   = float4(diffuseAlbedo.rgb, shininess);
gout.Normal   = float4(bumpedNormalW, 0.0f);
gout.Material = float4(matData.FresnelR0, flag);
gout.Emissive = float4(emissive, 0.0f);
return gout;
```

| RT | 포맷 | 내용 |
| --- | --- | --- |
| 알베도 | RGBA8 **SRGB** | 색 + 광택 |
| 노멀 | RGBA16F | 노멀맵까지 적용한 월드 노멀 |
| 재질 | RGBA8 | 프레넬 R0 + 조명 방식 플래그 |
| 발광 | RGBA16F | 조명 뒤에 더하는 색 |

- 알베도를 SRGB 포맷으로 둔 이유는 어두운 색 때문입니다. 선형 값을 8비트에 그대로 담으면 어두운 쪽 단계가 모자라 계단이 보입니다. 하드웨어가 쓸 때 감고 읽을 때 풀어 줍니다.
- 노멀은 8비트로 담으면 매끈한 면의 하이라이트가 계단지게 보여 16비트로 했습니다.
- **위치는 저장하지 않습니다.** 깊이가 이미 있으니 역 ViewProj로 되돌립니다. 위치를 32비트 float 3개로 저장하면 픽셀당 12 B가 더 듭니다.

[DeferredLighting.hlsl L42–L47](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L42-L47)

```hlsl
float3 ReconstructWorldPos(float2 uv, float depth)
{
    float4 ndc = float4(uv.x * 2.0f - 1.0f, 1.0f - uv.y * 2.0f, depth, 1.0f);
    float4 posW = mul(ndc, gInvViewProj);
    return posW.xyz / posW.w;
}
```

G-Buffer는 지우지 않습니다. 하늘 픽셀은 라이팅이 깊이 1을 보고 건너뛰고, 나머지는 기하 패스가 모두 덮어쓰기 때문입니다.

## 3. 점광원: 덮는 곳만 그린다

라이팅 패스에서 점광원을 모두 돌면(경로 1) 화면 구석의 작은 불꽃도 200만 픽셀이 검사합니다. 경로 2는 점광원 하나를 **화면 사각형 하나**로 그립니다.

[DeferredLighting.hlsl L83–L102](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/DeferredLighting.hlsl#L83-L102)

```hlsl
else if (centerV.z - radius > 0.1f)
{
    // 구 전체가 카메라 앞: 구를 감싸는 뷰 공간 상자의 꼭짓점 8개를 투영해 화면 사각형을 구한다 (보수적, 실제 원보다 조금 크다)
    // 카메라가 구 안이거나 구가 카메라 평면에 걸치면(else) w 가 0 이하인 꼭짓점이 생겨 투영이 뒤집히므로 그냥 화면 전체
    minNdc = float2( 1e9f,  1e9f);
    maxNdc = float2(-1e9f, -1e9f);
    [unroll]
    for (int k = 0; k < 8; ++k)
    {
        float3 corner = centerV + radius * float3((k & 1) ? 1.0f : -1.0f,
                                                  (k & 2) ? 1.0f : -1.0f,
                                                  (k & 4) ? 1.0f : -1.0f);
        float4 clip = mul(float4(corner, 1.0f), gProj);
        float2 ndc = clip.xy / clip.w;
        minNdc = min(minNdc, ndc);
        maxNdc = max(maxNdc, ndc);
    }
    minNdc = clamp(minNdc, -1.0f, 1.0f);
    maxNdc = clamp(maxNdc, -1.0f, 1.0f);
}
```

- 정점 버퍼가 없습니다. `DrawInstanced(6, 점광원 수)` 한 번이고, 정점 셰이더가 조명 구를 감싸는 상자 8꼭짓점을 투영해 사각형을 만듭니다.
- 카메라가 구 안에 있으면 투영한 w가 0 이하인 꼭짓점이 생겨 사각형이 뒤집힙니다. 이때는 화면 전체를 씁니다.
- 사각형은 1차 필터입니다. 사각형 안이어도 훨씬 앞이나 뒤의 픽셀이 있으므로, 픽셀 셰이더가 깊이로 위치를 복원해 반경 밖이면 나머지 G-Buffer를 읽기 전에 버립니다.
- 결과는 가산 블렌딩으로 쌓습니다. 빛은 더하는 것이라 순서가 상관없습니다.

## 4. 색 공간을 먼저 맞춰야 한다

조명을 더하는 계산은 선형 공간에서만 맞습니다. 텍스처는 sRGB로 저장돼 있으니 읽을 때 풀고, 화면에 낼 때 다시 감습니다([Common.hlsl L339–L357](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L339-L357)).

이걸 나중에 넣었더니 탱크와 지형이 새파래졌습니다. 예전에 감마 공간에서 눈으로 맞춘 "파랑 +0.05" 틴트가 원인이었습니다. 선형 0.05는 화면에서 약 0.25로 보입니다. 더하기를 알베도에 곱하기로 바꿔서 해결했습니다.

## 어떻게 가능했나

- **보이는 표면은 픽셀마다 하나**: 불투명 물체는 깊이 테스트가 끝나면 픽셀마다 표면 하나만 남습니다. 그 표면의 재료만 있으면 조명을 언제든 계산할 수 있습니다.
- **MRT**: 픽셀 셰이더 한 번이 텍스처 4장에 동시에 씁니다. 물체는 한 번만 그립니다.
- **조명 함수를 공유했다**: 라이팅 셰이더가 `Common.hlsl`을 그대로 포함해 Forward와 같은 함수를 부릅니다. 그래서 경로를 바꿔도 같은 화면이 나오는지 확인하며 만들 수 있었습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 전체 방식 | Deferred | Forward+ (타일별 조명 목록) | Forward+는 MSAA와 여러 재질에 유리하지만 깊이 프리패스와 타일 컬링 Compute가 먼저 필요하다 |
| 점광원 그리기 | 화면 사각형 | 구 메시 + 깊이 테스트 | 카메라가 구 안에 있는 경우와 읽기 전용 DSV를 따로 챙기지 않아도 된다. 대신 모서리 픽셀까지 셰이더가 돈다 |
| | | 타일 · 클러스터 조명 목록 | 조명이 많이 겹치면 G-Buffer를 한 번만 읽는 타일 방식이 유리하다. 지금은 겹친 조명마다 다시 읽는다 |
| 위치 | 깊이로 복원 | G-Buffer에 저장 | 메모리와 대역폭을 아낀다. 대신 행렬 곱이 한 번 든다 |
| 노멀 | RGBA16F 그대로 | 옥타헤드럴 2채널 | 단순하다. 두 채널로 줄이면 8 B가 4 B가 된다 |

## 이득과 손해

**이득**
- 점광원 1개의 비용이 21.9 µs → 7.4 µs(풀스크린) → 3.3 µs(조명 영역)로 줄었습니다.
- 물체를 그리는 비용과 조명 비용이 분리돼, 물체가 늘어도 조명 시간이 늘지 않습니다.
- 깊이와 노멀이 텍스처로 남아 SSAO 같은 화면 공간 효과를 바로 붙일 수 있었습니다.

**손해**
- 조명이 없을 때도 G-Buffer를 쓰고 다시 읽는 고정 비용이 약 0.12 ms 있습니다.
- 메모리가 1920x1080에서 깊이까지 약 58 MB입니다. 발광 RT(8 B)는 지금 작전 구역 경계선에만 쓰여서 낭비가 큽니다.
- 반투명은 G-Buffer에 담을 수 없어 따로 Forward로 그립니다. 그래서 조명 코드가 두 벌의 흐름을 가집니다.
- MSAA를 쓰기 어렵습니다. 샘플마다 G-Buffer를 저장하고 가장자리에서 여러 번 계산해야 합니다.
- 재질 종류가 G-Buffer에 담긴 값으로 제한됩니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 깊이를 읽으면서 쓰기 | 라이팅 전에 읽기 상태로 바꾸고 DSV를 뗀다. Forward 전에 되돌린다 | 없음 |
| 점광원 한도 | 1,100개. 넘으면 뒤의 것을 버린다 | 중요한 조명부터 남기는 정렬은 없다 |
| 카메라가 조명 구 안에 있음 | 화면 전체 사각형으로 처리 | 큰 조명 여러 개가 카메라를 감싸면 경로 1과 비용이 비슷해진다. 이 경우는 재지 않았다 |
| 점광원의 그림자 | 없음 | 벽 너머도 비춘다 |
| 경로마다 화면이 달라짐 | 같은 조명 함수 | SSAO는 Deferred에만 있어서 지금은 Forward와 완전히 같지 않다. 측정 당시에는 SSAO가 없었다 |

## 측정

위 표는 PIX의 GPU 시간입니다. 프레임 전체로는 1,024개에서 Forward 24.01 ms, 풀스크린 9.26 ms, 조명 영역 5.12 ms입니다.

- Forward와 풀스크린은 둘 다 "픽셀 x 모든 조명"인데 조명 하나의 비용이 약 3배 다릅니다. Forward가 가려질 픽셀까지 계산하기 때문으로 보고 있습니다. 겹쳐 그린 횟수를 직접 재서 확인한 것은 아닙니다.
- 조명 영역 방식은 "조명들이 덮는 넓이의 합"에 비례합니다. 조명이 작고 멀수록 유리합니다.

측정 조건: 2026-12-03, Debug 빌드(셰이더 최적화 켬, Debug Layer 끔), 1920x1080, PIX 기본 클럭 고정, 위에서 내려다보는 고정 카메라. 점광원은 300 x 300 m에 반경 15~30 m로 고정 씨앗 배치. CSM · SSAO · 풀숲이 들어가기 전입니다.

## 만들면서 겪은 문제

- **지형 위 하늘색 막**: 카메라가 땅과 평행할수록 지형이 하늘을 거울처럼 반사했습니다. Schlick 프레넬은 재질과 상관없이 스치는 각도에서 1이 되기 때문입니다. 거친 표면은 상한을 광택 값으로 낮추는 식으로 바꿨습니다([LightingUtil.hlsl L57–L64](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/LightingUtil.hlsl#L57-L64)).
- **선형 전환 뒤 파란 화면**: 위 4번 절의 내용입니다.

자세한 내용은 [문제 해결 사례 문서](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/docs/07_troubleshooting.md)의 5 · 6번에 있습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>Deferred가 항상 빠른가요?</summary>

아닙니다. 이 장면에서는 점광원이 약 30개보다 적으면 Forward가 빨랐습니다. G-Buffer를 쓰고 다시 읽는 고정 비용이 있기 때문입니다. 뒤집히는 지점은 해상도, 겹쳐 그리는 정도, GPU 대역폭에 따라 달라집니다.
</details>

<details markdown="1">
<summary>반투명은 어떻게 처리하나요?</summary>

G-Buffer는 픽셀마다 표면 하나만 담습니다. 반투명은 뒤의 표면도 필요하므로 담을 수 없습니다. 라이팅이 끝난 HDR 타깃 위에 Forward로 그리고, 기하 패스가 남긴 깊이로 가립니다.
</details>

<details markdown="1">
<summary>구 메시 대신 사각형을 쓴 이유는 무엇인가요?</summary>

구 메시는 카메라가 구 안에 들어가면 앞면이 잘려서 뒷면을 그리고 깊이 테스트를 뒤집어야 하고, 깊이를 읽으면서 테스트하려면 읽기 전용 DSV가 필요합니다. 사각형은 그 경우를 화면 전체로 처리하면 끝입니다. 대신 구 바깥 모서리의 픽셀도 셰이더가 실행됩니다.
</details>

<details markdown="1">
<summary>여기서 더 빠르게 하려면 무엇을 하겠나요?</summary>

화면을 타일로 나누고 Compute로 타일마다 조명 목록을 만듭니다. 지금은 조명이 겹친 픽셀에서 G-Buffer를 조명마다 다시 읽는데, 타일 방식은 한 번 읽고 목록만 돌면 됩니다. 블렌딩 대역폭도 없어집니다. 그 전에 거의 비어 있는 발광 RT부터 없애겠습니다.
</details>
