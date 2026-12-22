---
title: "4. HDR과 Bloom Compute 체인, 톤매핑 — 밝은 것을 넓게 번지게 하기"
date: 2026-12-22 21:57:42 +0900
categories: [탱크 게임, 조명과 후처리]
tags: [dx12, hdr, bloom, compute, groupshared, tonemapping, aces]
mermaid: true
image:
  path: /assets/img/posts/bloom/sun.jpg
  alt: 해를 마주 본 화면. 해 주변으로 빛이 넓게 번진다
---

> **한 줄 요약**: 장면을 1보다 밝은 값도 담는 HDR 텍스처에 그리고, 밝은 부분만 뽑아 **6단계로 줄이며 흐린 뒤 다시 키우며 섞어** 넓게 번지게 합니다. 마지막에 톤매핑으로 화면이 표시할 수 있는 범위로 눌러 담습니다. Bloom 전체가 Compute Shader로 GPU 0.14 ms입니다.
{: .prompt-info }

## 결과

![Bloom 결과만 본 화면](/assets/img/posts/bloom/chain_vs_ps.jpg)
_Bloom 결과만 본 화면. 왼쪽이 지금의 6단계 체인, 오른쪽이 처음 만든 방식. 처음 방식은 해 바로 둘레에서 빛이 끊깁니다._

| | 처음 (픽셀 셰이더) | 지금 (Compute 체인) |
| --- | --- | --- |
| 방식 | 절반 해상도에서 9탭 블러 3번 | 절반 → 1/64, 단계마다 11탭 블러 |
| 가장 넓은 블러 (원래 해상도) | σ 약 6픽셀 | σ 약 128픽셀 |
| GPU 시간 | 0.06 ms | 0.14 ms |

F4로 두 방식을 바꿔 볼 수 있습니다.

## 전체 흐름

```mermaid
flowchart TB
    H["HDR 장면<br/>1920x1080, RGBA16F"] --> P["Prefilter<br/>13탭 + Karis 평균 + 임계값"]
    P --> D0["Down 0 (1/2)"] --> D1["Down 1 (1/4)"] --> D2["…"] --> D5["Down 5 (1/64)"]
    D0 --> B["단계마다 가로 · 세로 블러<br/>groupshared 11탭"]
    D1 --> B
    D5 --> B
    B --> U["작은 단계부터 위로<br/>lerp(이 단계, 키운 작은 단계, 0.7)"]
    U --> C["합성<br/>(장면 + Bloom x 0.6) x 노출"]
    H --> C
    C --> T["ACES 톤매핑 → sRGB → 백버퍼"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 텍스처 만들기 | [Renderer_PostProcess.cpp L9–L57](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_PostProcess.cpp#L9-L57) | 단계 6개 x 2장 |
| 패스 실행 | [Renderer_PostProcess.cpp L73–L163](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_PostProcess.cpp#L73-L163) | Dispatch 23번, 배리어 묶기 |
| 13탭 다운샘플 | [BloomCS.hlsl L45–L77](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L45-L77) | 겹치는 상자 5개, Karis 평균 |
| 임계값 | [BloomCS.hlsl L87–L99](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L87-L99) | 부드러운 무릎(knee) |
| 블러 | [BloomCS.hlsl L112–L157](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L112-L157) | groupshared 11탭 가우시안 |
| 업샘플 | [BloomCS.hlsl L164–L186](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L164-L186) | 3x3 텐트 + lerp |
| 합성 · 톤매핑 | [PostProcess.hlsl L111–L153](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/PostProcess.hlsl#L111-L153) | Reinhard, ACES, sRGB 인코딩 |
| 해 밝기 | [Sky.hlsl L48–L55](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Sky.hlsl#L48-L55) | HDR 해 원반 |
| 처음 방식 (비교용) | [PostProcess.hlsl L65–L107](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/PostProcess.hlsl#L65-L107), [Renderer.cpp L252–L301](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L252-L301) | bright pass + 9탭 블러 |
| 설정값 | [Engine_Config.h L154–L177](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Config.h#L154-L177) | 임계값 1.0, 단계 6, scatter 0.7 |

## 1. HDR: 1보다 밝은 값을 버리지 않기

백버퍼는 채널당 8비트이고 0에서 1까지만 담습니다. 여기에 바로 그리면 해도 흰 종이도 똑같이 1로 잘립니다. 무엇이 더 밝았는지 알 수 없으니 번지게 할 대상도 고를 수 없습니다.

그래서 장면은 `R16G16B16A16_FLOAT`에 그리고, 백버퍼에는 마지막 합성만 씁니다.

처음에는 HDR 텍스처를 쓰고도 Bloom이 거의 안 보였습니다. 장면의 빛이 전부 0~1로 맞춰져 있어서 임계값을 넘는 픽셀이 없었기 때문입니다. **담을 그릇만 바꾸고 담을 것을 안 바꾼 셈**입니다. 해 원반을 빛 세기의 50배로 만들고, 예광탄과 폭발 섬광도 1을 넘는 값으로 바꿨습니다. 그리고 임계값을 1.0으로 올려 "정말로 빛나는 것"만 번지게 했습니다.

## 2. 밝은 부분 뽑기

처음 한 번은 두 가지를 더 합니다.

**Karis 평균**: 아주 밝은 픽셀 하나가 평균을 지배하지 못하게, 밝을수록 가중치를 낮춥니다.

[BloomCS.hlsl L67–L76](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L67-L76)

```hlsl
#if defined(PREFILTER)
    float w0 = 0.5f   / (1.0f + Luma(box0));
    float w1 = 0.125f / (1.0f + Luma(box1));
    float w2 = 0.125f / (1.0f + Luma(box2));
    float w3 = 0.125f / (1.0f + Luma(box3));
    float w4 = 0.125f / (1.0f + Luma(box4));
    return (box0 * w0 + box1 * w1 + box2 * w2 + box3 * w3 + box4 * w4) / (w0 + w1 + w2 + w3 + w4);
#else
    return box0 * 0.5f + (box1 + box2 + box3 + box4) * 0.125f;
#endif
```

이게 없으면 화면에서 1픽셀짜리 반짝임이 큰 빛 덩어리로 번지고, 카메라가 조금만 움직여도 켜졌다 꺼졌다 합니다. 첫 단계에서만 하면 됩니다. 한 번 눌러 두면 다음 단계에는 튀는 값이 없습니다.

**부드러운 임계값**: 1.0에서 딱 자르면 밝기가 그 근처에서 오르내리는 곳이 깜빡입니다. 임계값 아래 0.5부터 2차 곡선으로 서서히 들어오게 했습니다. 색은 채널마다 빼지 않고 비율로 곱해 유지합니다.

## 3. 넓은 블러를 싸게: 줄이고, 흐리고, 키우기

원래 해상도에서 σ 128픽셀짜리 가우시안을 하려면 한 방향에 수백 탭이 필요합니다. 대신 1/64로 줄인 그림에서 σ 2픽셀로 흐리면 원래 해상도로는 128픽셀입니다. 픽셀 수도 4,096분의 1이라 거의 공짜입니다.

줄일 때 2x2 평균만 쓰면 단계마다 계단이 쌓여 큰 네모가 보입니다. 13번 읽어 넓게 겹치는 필터(Jimenez 2014)를 씁니다. 키울 때는 3x3 텐트 필터로 각을 없앱니다.

섞을 때는 더하지 않고 `lerp`를 씁니다.

[BloomCS.hlsl L184–L185](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L184-L185)

```hlsl
float3 self = gIn[dtid.xy].rgb;
gOut[dtid.xy] = float4(lerp(self, s, gBloom1.z), 1.0f);
```

위로 반복하면 단계 i의 몫은 (1 − s)sⁱ이고, 마지막 단계까지 모두 더하면 1입니다. 단계를 6개에서 8개로 늘려도 전체 밝기가 변하지 않습니다. `scatter`(s)만 바꾸면 "좁고 강하게"와 "넓고 은은하게" 사이를 조절합니다.

## 4. groupshared: 한 번 읽고 나눠 쓰기

11탭 블러를 픽셀마다 하면 이웃한 픽셀이 거의 같은 텍셀을 또 읽습니다. Compute에서는 스레드 그룹이 메모리를 공유할 수 있습니다.

[BloomCS.hlsl L136–L153](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/BloomCS.hlsl#L136-L153)

```hlsl
// 1) 그룹 구간 앞쪽 5칸 / 자기 칸 / 뒤쪽 5칸을 groupshared 로. 가장자리는 클램프
if (local < BLUR_RADIUS)
    gCache[local] = gIn[clamp(dtid.xy - dir * BLUR_RADIUS, 0, maxCoord)].rgb;
if (local >= GROUP_SIZE - BLUR_RADIUS)
    gCache[local + 2 * BLUR_RADIUS] = gIn[clamp(dtid.xy + dir * BLUR_RADIUS, 0, maxCoord)].rgb;
gCache[local + BLUR_RADIUS] = gIn[min(dtid.xy, maxCoord)].rgb;

// 2) 그룹의 모든 스레드가 다 올릴 때까지 기다린다 (안 기다리면 이웃 칸이 아직 비어 있을 수 있다)
GroupMemoryBarrierWithGroupSync();

// 3) 공유 메모리에서 11탭
float3 sum = gCache[local + BLUR_RADIUS] * kGauss[0];
[unroll]
for (int i = 1; i <= BLUR_RADIUS; ++i)
{
    sum += gCache[local + BLUR_RADIUS - i] * kGauss[i];
    sum += gCache[local + BLUR_RADIUS + i] * kGauss[i];
}
```

- 그룹 하나가 한 줄의 256픽셀을 맡습니다. 자기 구간과 양쪽 5칸, 모두 266텍셀을 공유 메모리에 한 번씩만 올립니다. 픽셀마다 읽으면 256 x 11 = 2,816번입니다.
- 모두 올릴 때까지 기다리는 `GroupMemoryBarrierWithGroupSync`가 꼭 필요합니다. 없으면 옆 스레드가 아직 안 채운 칸을 읽습니다.
- 다만 텍스처 읽기가 10분의 1이라고 시간이 10분의 1이 되지는 않습니다. GPU의 텍스처 캐시가 이미 이웃 읽기를 많이 덮어 줍니다. 픽셀마다 읽는 판과 비교해서 재지는 않았습니다.

## 5. 톤매핑

![톤매핑 비교](/assets/img/posts/bloom/tonemap.jpg)
_왼쪽부터 자르기(없음), Reinhard, ACES 근사._

| 방식 | 하는 일 | 느낌 |
| --- | --- | --- |
| 없음 | 1에서 자른다 | 밝은 곳이 하얗게 뭉친다 |
| Reinhard | `x / (1 + x)` | 다 담지만 전체가 물 빠진 듯하다 |
| ACES 근사 (기본) | S자 곡선 | 중간 대비가 살고 밝은 쪽이 부드럽게 눌린다 |

Bloom은 톤매핑 **전에** 더합니다. 빛이 번지는 것은 카메라 렌즈에서 일어나는 일이라, 아직 눌리지 않은 밝기로 더해야 맞습니다. 마지막에 sRGB로 감고, UI는 그 뒤에 백버퍼에 직접 그려 톤매핑의 영향을 받지 않습니다.

## 어떻게 가능했나

- **가우시안은 가로와 세로로 나뉜다**: 11 x 11 = 121번 읽기가 11 + 11번이 됩니다.
- **흐린 그림은 작아도 된다**: 흐리면 세부가 사라지므로 낮은 해상도로 계산해도 잃는 것이 없습니다.
- **상태를 하나로 통일**: 텍스처의 쉬는 상태를 "픽셀 셰이더도 Compute도 읽을 수 있음"으로 두고, 쓰는 순간에만 UAV로 바꿉니다. 앞 결과를 읽기로, 이번 출력을 쓰기로 바꾸는 배리어 두 개를 한 호출로 묶습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 넓은 번짐 | 다운샘플 체인 | 큰 커널 하나, FFT | 가장 싸고 단계로 조절된다 |
| 단계 안의 블러 | 11탭 가우시안을 따로 | 다운 · 업 필터만으로 끝내기 | 필터만 써도 충분히 흐려져 상용 엔진이 많이 쓴다. 여기서는 groupshared를 배우고 폭을 직접 조절하려고 넣었다. 빼면 Dispatch 23번 중 12번이 준다 |
| 합치기 | lerp | 더하기 | 단계를 바꿔도 밝기가 그대로다 |
| 임계값 | 1.0 + 무릎 | 임계값 없이 전체를 약하게 | 물리적으로는 임계값이 없는 쪽이 맞다. 대신 화면 전체가 뿌옇게 된다 |
| 노출 | 고정 1.0 | 평균 밝기로 자동 조절 | 낮 장면 하나뿐이다 |

## 이득과 손해

**이득**
- 해와 폭발의 빛이 멀리까지 끊김 없이 번집니다.
- 넓이가 거의 공짜입니다. 단계를 하나 더해도 앞 단계의 4분의 1만 듭니다.

**손해**
- 비용은 처음 방식의 두 배가 넘습니다(0.06 → 0.14 ms).
- 텍스처 12장으로 약 11 MB를 씁니다.
- 넓게 번지면 어두운 물체 위로도 빛이 넘어와 대비가 줄어듭니다. 세기를 0.6으로 눌러 둔 이유입니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| NaN · 무한대 한 픽셀 | 첫 단계에서 64로 자른다 | `min`이 무한대는 막지만, NaN은 셰이더에서 따로 검사하지 않는다. HLSL의 `min`은 한쪽이 NaN이면 다른 값을 돌려주는데, 컴파일러 최적화에 기대는 셈이라 확실한 방어는 아니다 |
| 해상도 변경 | GPU를 기다린 뒤 텍스처를 다시 만든다 | 창 크기를 끌어 바꾸는 동안 매번 멈춘다 |
| 한 픽셀 반짝임 | Karis 평균 | TAA가 없어서 아주 얇고 밝은 것은 아직 깜빡일 수 있다 |
| 밝은 하늘 | 임계값 1.0 | 무릎 때문에 0.5를 넘는 밝은 하늘도 조금 번진다. 위 그림 왼쪽에서 하늘이 희미하게 보이는 이유다 |

## 측정

| 항목 | GPU |
| --- | --- |
| Bloom Compute 체인 | 0.14 ms |
| 처음 방식 | 0.06 ms |
| 후처리 전체 (Bloom + 합성) | 0.17 ms |

측정 조건: Debug 빌드, 1920x1080, 엔진 GPU 타이머의 0.25초 평균.

## 만들면서 겪은 문제

- **Bloom이 안 보임**: 위 1번 절처럼 광원이 HDR이 아니었습니다.
- **감마 처리 없이 톤매핑**: ACES를 먼저 붙였더니 어두운 쪽이 검게 뭉쳤습니다. 톤매핑의 출력은 선형 값이라 sRGB로 감아야 합니다. 이걸 넣으면서 텍스처 읽기부터 선형으로 바꾼 이야기는 [Deferred 글](/posts/deferred-point-lights/)에 있습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>큰 커널 하나 대신 왜 여러 단계로 나누나요?</summary>

1/64로 줄인 그림에서 작은 커널로 흐리면 원래 해상도에서 64배 넓은 커널과 비슷한 효과가 나고, 처리할 픽셀은 4,096분의 1입니다. 게다가 여러 폭의 블러를 섞게 되어, 가운데는 밝고 바깥은 넓게 퍼지는 자연스러운 모양이 나옵니다.
</details>

<details markdown="1">
<summary>groupshared를 쓰면 왜 빨라질 수 있나요?</summary>

이웃한 픽셀이 같은 텍셀을 거듭 읽는 것을 없앱니다. 그룹이 266텍셀을 한 번씩만 읽어 공유 메모리에 두고 나눠 씁니다. 탭 수가 많을수록 유리합니다. 탭이 적으면 텍스처 캐시와 선형 샘플링 트릭만으로도 충분할 수 있어, 실제 이득은 재 봐야 합니다.
</details>

<details markdown="1">
<summary>Bloom을 톤매핑 뒤에 더하면 어떻게 되나요?</summary>

이미 1 근처로 눌린 색에 더하게 되어 밝은 곳이 바로 하얗게 잘립니다. 또 해와 흰 벽의 밝기 차이가 톤매핑에서 거의 사라진 뒤라, 무엇을 얼마나 번지게 할지 구분할 수 없습니다.
</details>

<details markdown="1">
<summary>업샘플에서 더하지 않고 lerp를 쓴 이유는요?</summary>

더하면 단계 수만큼 밝기가 쌓여서 단계를 바꿀 때마다 세기를 다시 맞춰야 합니다. lerp를 반복하면 단계별 몫의 합이 항상 1이라 단계 수와 세기를 따로 조절할 수 있습니다.
</details>
