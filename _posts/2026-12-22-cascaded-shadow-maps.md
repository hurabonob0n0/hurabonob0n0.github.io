---
title: "5. CSM과 텍셀 스내핑 — 가까운 그림자는 또렷하게, 움직여도 안 떨리게"
date: 2026-12-22 21:58:42 +0900
categories: [탱크 게임, 그림자]
tags: [dx12, shadow-map, csm, texel-snapping, pcf, bias]
mermaid: true
image:
  path: /assets/img/posts/csm/cascades.jpg
  alt: 캐스케이드를 색으로 칠한 화면. 가까운 곳부터 빨강, 초록, 파랑
---

> **한 줄 요약**: 카메라가 보는 범위를 거리로 셋으로 나눠 그림자맵을 한 장씩 만듭니다(CSM). 가까운 구간은 좁은 땅을 같은 해상도로 덮으니 또렷합니다. 그림자맵의 격자를 월드에 고정해(텍셀 스내핑) 카메라가 움직여도 가장자리가 지글거리지 않습니다.
{: .prompt-info }

## 결과

| | 전: 한 장 | 후: CSM 3장 |
| --- | --- | --- |
| 그림자맵 | 8192² x 1 (256 MB) | 4096² x 3 (192 MB) |
| 탱크 근처 텍셀 | 4.9 cm | **1.3 cm** |
| 그림자가 닿는 거리 | 탱크 둘레 200 m | 카메라 앞 250 m |
| 그림자 패스 | 0.61 ms | 0.81 ms |

탱크 근처가 약 3.8배 촘촘해지고 메모리는 줄었습니다. 대신 0.2 ms가 늘었습니다.

## 전체 흐름

```mermaid
flowchart TB
    C["카메라 절두체<br/>1 ~ 250 m"] --> S["거리로 3조각<br/>22 / 65 / 250 m"]
    S --> B["조각마다 감싸는 구<br/>→ 빛 방향 직교 상자"]
    B --> N["상자 중심을 텍셀 단위로 내림<br/>(스내핑)"]
    N --> G["조각마다 GPU 컬링"]
    G --> D["조각마다 깊이만 그리기<br/>픽셀 셰이더 없음"]
    D --> R["라이팅: 픽셀의 거리로 조각 선택<br/>PCF 3x3, 경계 10% 섞기"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 설정값 | [Engine_Config.h L68–L86](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Config.h#L68-L86) | 크기, λ, 거리, 여유 |
| 텍스처 배열 | [ShadowMap.cpp L34–L94](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L34-L94) | Texture2DArray, 장마다 DSV |
| 나누기 | [ShadowMap.cpp L115–L134](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L115-L134) | 로그 분할과 균등 분할 섞기 |
| 감싸는 구 · 스내핑 | [ShadowMap.cpp L149–L181](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L149-L181) | 상자를 월드 격자에 고정 |
| 그리기 | [Renderer.cpp L182–L212](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L182-L212) | 장마다 클리어 → ExecuteIndirect |
| 장마다 컬링 | [Renderer_GpuDriven.cpp L574–L587](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L574-L587) | 장마다 자기 상자로 |
| bias | [PSO.cpp L132–L150](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/PSO.cpp#L132-L150) | 그림자 PSO |
| 읽기 | [Common.hlsl L449–L493](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L449-L493) | 조각 선택, PCF, 섞기 |

## 1. 왜 나누나

그림자맵 한 장은 땅을 고르게 덮습니다. 하지만 화면은 고르지 않습니다. 발밑 1 m는 화면의 수백 픽셀이고, 200 m 앞의 1 m는 몇 픽셀입니다. 한 장으로 400 m를 덮으면 가까운 곳은 텍셀이 모자라 깨지고 먼 곳은 남아돕니다.

거리로 나누면 가까운 조각은 좁은 땅만 덮으면 되니 텍셀이 작아집니다.

나누는 위치는 두 방법을 섞습니다. 로그 분할은 원근에 맞춰 가까운 곳에 몰아 주고, 균등 분할은 똑같이 나눕니다.

[ShadowMap.cpp L127–L133](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L127-L133)

```cpp
for (int i = 0; i < SHADOW_CASCADE_COUNT; ++i)
{
    const float f = float(i + 1) / float(SHADOW_CASCADE_COUNT);
    const float logSplit = splitNear * powf(m_ShadowFar / splitNear, f);
    const float uniSplit = splitNear + (m_ShadowFar - splitNear) * f;
    m_CascadeSplits[i] = SHADOW_SPLIT_LAMBDA * logSplit + (1.f - SHADOW_SPLIT_LAMBDA) * uniSplit;
}
```

λ = 1이면 첫 조각이 6 m에서 끝나 너무 가깝고, 0이면 84 m까지라 너무 멉니다. 0.8로 섞어 22 / 65 / 250 m가 됐습니다.

## 2. 떨림을 없애는 두 가지

카메라가 움직이면 그림자 상자도 따라 움직입니다. 상자가 텍셀의 절반만큼 움직이면 같은 나무 끝이 이번에는 다른 텍셀에 걸려, 가장자리가 프레임마다 지글거립니다.

**크기를 고정한다.** 조각을 상자로 딱 맞게 감싸면 카메라가 돌 때 크기가 변하고, 그러면 텍셀 크기도 변합니다. 구로 감싸면 어느 쪽을 봐도 반지름이 같습니다.

[ShadowMap.cpp L154–L160](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L154-L160)

```cpp
// (2) 구간을 감싸는 구 (뷰 공간 시선 축 위)
float c = 0.5f * (zn + zf) * (1.f + k);
if (c > zf)
    c = zf;
float radius = sqrtf((zf - c) * (zf - c) + zf * zf * k);
radius = ceilf(radius * 16.f) / 16.f;       // 실수 오차로 반지름이 프레임마다 바뀌면 텍셀 크기가 바뀌어 다시 떨린다
const XMVECTOR centerW = XMVector3TransformCoord(XMVectorSet(0.f, 0.f, c, 1.f), invCamView);
```

**격자를 고정한다.** 구의 중심을 빛 공간으로 옮겨 텍셀 크기 단위로 내립니다.

[ShadowMap.cpp L162–L167](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L162-L167)

```cpp
// (3) 빛 공간 중심을 텍셀 단위로 스내핑
const float texel = 2.f * radius / float(m_Size);
XMFLOAT3 centerLS;
XMStoreFloat3(&centerLS, XMVector3TransformCoord(centerW, lightView));
centerLS.x = floorf(centerLS.x / texel) * texel;
centerLS.y = floorf(centerLS.y / texel) * texel;
```

그러면 상자는 텍셀 한 칸씩만 움직입니다. 그림자맵의 격자가 땅에 그려진 모눈종이처럼 고정돼, 카메라가 움직여도 같은 나무 끝은 같은 칸에 들어갑니다.

반지름을 1/16 단위로 올림하는 줄이 중요합니다. 실수 계산 오차로 반지름이 프레임마다 아주 조금 달라지면, 텍셀 크기가 바뀌어 스내핑이 소용없어집니다.

## 3. 세 번 그리는데 왜 세 배가 안 되나

- 조각마다 [GPU 컬링](/posts/gpu-driven-rendering/)을 따로 합니다. 첫 조각은 탱크 근처의 것만 그립니다.
- 픽셀 셰이더가 없습니다. 깊이만 필요하므로 PSO에서 뺐습니다.
- 풀은 그림자를 드리우지 않습니다.

빛 쪽으로는 상자를 300 m 더 늘립니다. 조각 밖에 있는 언덕도 조각 안으로 그림자를 드리우기 때문입니다.

## 4. 그림자 여드름(acne)과 bias

그림자맵의 텍셀 하나는 땅의 한 조각을 깊이 하나로 대표합니다. 기울어진 면에서는 그 조각 안에서도 깊이가 달라서, 절반은 자기 자신에게 가려진 것으로 나옵니다. 줄무늬가 생기는 이유입니다.

두 군데서 막습니다.

| | 언제 | 하는 일 |
| --- | --- | --- |
| PSO의 DepthBias | 그림자맵에 **쓸 때** | 깊이를 빛에서 멀리 민다. 기울기에 비례하는 몫(SlopeScaled 2.0) 포함 |
| 노멀 오프셋 | 그림자맵을 **읽을 때** | 받는 위치를 노멀 쪽으로 텍셀 크기의 1.5배 민다 |

노멀 오프셋은 텍셀 크기를 곱하기 때문에 조각마다 알맞은 양이 됩니다. bias를 고정값으로만 크게 잡으면 먼 조각은 괜찮아져도 가까운 조각의 그림자가 물체에서 떨어져 보입니다(peter panning).

## 5. 읽기: PCF와 경계

[Common.hlsl L477–L492](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L477-L492)

```hlsl
const uint c = ShadowCascadeIndex(viewZ);
float lit = SampleCascadePCF(posW + normalW * (gCascadeTexel[c] * SHADOW_NORMAL_OFFSET_HLSL), c);

// 구간 끝에서 다음 캐스케이드(마지막이면 '빛 받음')와 섞는다
const float start = (c == 0) ? 0.0f : gCascadeSplits[c - 1];
const float end = gCascadeSplits[c];
const float band = (end - start) * SHADOW_BLEND_BAND_HLSL;
const float t = saturate((viewZ - (end - band)) / max(band, 1e-3f));
if (t > 0.0f)
{
    float next = 1.0f;
    if (c + 1 < SHADOW_CASCADE_COUNT)
        next = SampleCascadePCF(posW + normalW * (gCascadeTexel[c + 1] * SHADOW_NORMAL_OFFSET_HLSL), c + 1);
    lit = lerp(lit, next, t);
}
return lit;
```

- 비교 샘플러 한 번이 텍셀 4개를 비교해 섞어 줍니다. 그걸 3x3으로 9번 해서 가장자리를 부드럽게 합니다.
- 조각이 바뀌는 곳은 텍셀 크기가 갑자기 달라져 선이 보입니다. 끝 10%에서만 다음 조각도 읽어 섞습니다. 나머지 90%는 한 번만 읽습니다.
- 250 m 끝에서는 "빛 받음"과 섞어 서서히 사라지게 합니다.

## 어떻게 가능했나

- **빛의 방향이 고정**: 빛의 축이 안 변하니 격자를 월드에 고정할 수 있습니다. 해가 움직이면 격자 자체가 돌아가 스내핑으로도 떨림을 막을 수 없습니다.
- **직교 투영**: 텍셀이 어디서나 같은 크기라서 "텍셀 한 칸"이 하나의 숫자로 정해집니다.
- **컬링이 GPU에 있었다**: 패스가 하나에서 셋으로 늘 때 CPU가 고를 것이 없었습니다. 컬링 패스 수만 늘렸습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 감싸는 모양 | 구 | 딱 맞는 상자 | 떨림이 없다. 대신 구가 커서 해상도를 조금 버린다 |
| 조각 수 | 3 | 2, 4 | 2개는 첫 조각이 너무 넓고, 4개는 그리는 비용이 더 든다. 2개와 4개를 재서 비교하지는 않았다 |
| 저장 | Texture2DArray | 큰 텍스처 한 장에 나눠 담기 | 옆 조각의 텍셀이 PCF에 섞일 걱정이 없다 |
| 필터 | PCF 3x3 | PCSS, VSM | 단순하고 빛 샘이 없다. 거리에 따라 번지는 그림자는 안 된다 |

## 이득과 손해

**이득**
- 가까운 그림자가 1.3 cm 텍셀로 또렷해졌고, 움직여도 가만히 있습니다.
- 그림자가 카메라를 따라가므로 드론처럼 탱크에서 먼 시점에서도 나옵니다.

**손해**
- 그림자 패스가 0.2 ms 늘었습니다.
- 조각이 겹치는 곳의 물체는 여러 번 그려집니다.
- 메모리를 192 MB 씁니다. 아래 표를 보면 2048²(48 MB)로 내려도 되는 여지가 있습니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 빛 방향이 두 군데에 적힘 | 주석으로 표시 | 그림자용 방향([ShadowMap.cpp L136](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/ShadowMap.cpp#L136))과 조명용 방향이 따로 있는 상수다. 한쪽만 고치면 그림자와 음영이 어긋난다. 한 곳에서 읽도록 바꿔야 한다 |
| 첫 조각이 너무 짧아짐 | 분할 시작을 최소 1 m로 고정 | 조준 화면은 near가 0.01 m라, 그대로 쓰면 첫 조각이 수십 cm가 된다 |
| 상자 밖 물체의 그림자 | 빛 쪽으로 300 m 여유 | 그보다 먼 높은 산의 그림자는 빠진다 |
| 크기를 실행 중에 바꿈 | 명령을 기록하기 전에 GPU를 기다리고 다시 만든다 | 바꾸는 순간 멈춘다 (측정용 키) |
| 패스 횟수가 바뀜 | 렌더러에 "지금 어느 패스인가"를 묻는다 | 아래 "겪은 문제" |

## 측정

| 한 장 크기 | 텍셀 (조각 0 / 1 / 2) | 그림자 패스 | 라이팅 1x1 | 3x3 | 5x5 | 7x7 |
| --- | --- | --- | --- | --- | --- | --- |
| 1024² | 5.0 / 15.0 / 57.5 cm | 0.61 | 0.09 | 0.11 | 0.17 | 0.27 |
| 2048² | 2.5 / 7.5 / 28.8 cm | 0.66 | 0.09 | 0.12 | 0.18 | 0.28 |
| 4096² (기본) | 1.3 / 3.7 / 14.4 cm | 0.85 | 0.10 | **0.13** | 0.19 | 0.30 |

![해상도와 PCF 비교](/assets/img/posts/csm/res_pcf.jpg)
_그림자만 본 화면. 왼쪽 1024² · 1x1, 오른쪽 4096² · 3x3._

- **그림자 패스는 픽셀보다 그리는 양을 따라갑니다.** 1024²에서 2048²로 픽셀이 4배가 돼도 0.05 ms만 늘었습니다. 같은 지형과 나무를 세 번 그리는 정점 쪽 비용이 큽니다.
- **PCF 비용은 라이팅 패스에 나옵니다.** 1번 읽기에서 49번 읽기로 가면 0.10 ms가 0.30 ms가 됩니다.
- 5x5부터는 눈으로 차이를 느끼기 어려운데 라이팅이 약 1.5배라 3x3을 골랐습니다.

측정 조건: Debug 빌드, 1920x1080, 점광원 0개, 나무 150그루, 위에서 내려다보는 고정 카메라. 엔진 GPU 타이머의 0.25초 평균(ms). 맨 위 전/후 표는 기본 카메라라서 값이 조금 다릅니다.

## 만들면서 겪은 문제

- **1인칭에서 포신이 깜빡임**: 탱크의 그리기 함수가 "한 프레임에 3번 불린다"고 믿고 횟수를 세고 있었습니다. 그림자 패스가 1번에서 3번이 되자 한 프레임에 5번이 됐고, 세는 순서가 매 프레임 밀렸습니다. 렌더러에 지금 UI를 그리는 중인지 묻는 방식으로 고쳤습니다.
- **상자를 줄여도 여드름이 안 사라짐**: 한 장이던 시절 상자를 ±300 m에서 ±100 m로 줄였더니, 줄무늬가 없어지지 않고 3배 촘촘해지기만 했습니다. 상자가 정육면체라 텍셀 오차와 깊이 bias가 같은 비율로 줄었기 때문입니다.
- **탱크가 움직이면 나무 그림자가 돌아감**: 빛의 위치는 원점에 두고 바라보는 점만 탱크를 따라가게 해서 빛의 방향이 바뀌고 있었습니다.

자세한 내용은 [문제 해결 사례 문서](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/docs/07_troubleshooting.md)의 3 · 15번에 있습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>그림자가 왜 떨리고, 텍셀 스내핑은 어떻게 막나요?</summary>

그림자맵의 격자가 카메라를 따라 텍셀보다 작은 단위로 움직이면, 같은 가장자리가 프레임마다 다른 텍셀에 걸립니다. 격자의 위치를 텍셀 크기의 배수로만 옮기면 월드에서 보는 격자가 고정됩니다. 텍셀 크기도 일정해야 하므로 조각을 구로 감싸 회전에도 크기가 안 변하게 합니다.
</details>

<details markdown="1">
<summary>DepthBias와 노멀 오프셋은 어떻게 다른가요?</summary>

DepthBias는 그림자맵에 쓰는 깊이를 밀고, 노멀 오프셋은 읽는 위치를 표면 밖으로 옮깁니다. 노멀 오프셋은 텍셀 크기에 맞춰 양을 정하기 쉬워 조각마다 텍셀이 다른 CSM에 잘 맞습니다. 너무 크면 작은 굴곡의 그림자가 사라집니다.
</details>

<details markdown="1">
<summary>4096²가 꼭 필요한가요?</summary>

측정으로는 그림자 패스가 2048²에서 0.66 ms, 4096²에서 0.85 ms이고 메모리는 48 MB 대 192 MB입니다. 메모리가 문제라면 2048²로 내리는 것이 먼저입니다. 첫 조각의 텍셀이 2.5 cm로 예전 한 장짜리(4.9 cm)보다 여전히 촘촘합니다.
</details>

<details markdown="1">
<summary>그림자 비용을 더 줄이려면요?</summary>

먼 조각은 매 프레임 그리지 않고 몇 프레임에 한 번만 갱신할 수 있습니다. 정적인 물체의 깊이를 따로 저장해 두고 움직이는 것만 덧그리는 방법도 있습니다. 정점 비용이 크니 먼 조각에 더 낮은 LOD를 쓰는 것도 효과가 있을 것입니다.
</details>
