---
title: "10. 전투 파티클 — 텍스처 없는 불과 연기, 연막 뒤로 숨는 폭발"
date: 2026-12-22 22:03:30 +0900
categories: [탱크 게임, 환경과 이펙트]
tags: [dx12, particle, premultiplied-alpha, noise, soft-particle, hdr]
mermaid: true
image:
  path: /assets/img/posts/particle/explosion.jpg
  alt: 폭발이 섬광, 불덩이, 연기 기둥으로 바뀌는 과정
---

> **한 줄 요약**: 폭발 하나를 섬광 · 불 · 흙 · 파편 · 연기 약 170개의 사각형으로 만듭니다. 모양은 픽셀 셰이더가 노이즈로 그리고, 빛나는 것과 가리는 것을 **블렌드 상태 하나**로 섞어 그립니다. 연막과 겹치면 연막의 앞 · 뒤 거리를 읽어 제대로 가려집니다.
{: .prompt-info }

## 결과

![폭발의 변화](/assets/img/posts/particle/explosion.jpg)
_폭발 하나가 시간에 따라 변하는 모습 (왼쪽 위 → 오른쪽 위 → 왼쪽 아래 → 오른쪽 아래)_

섬광과 불꽃이 튀고, 불덩이와 파편이 솟고, 흙먼지가 땅을 따라 퍼지고, 연기 기둥이 남습니다.

예전에는 폭발 그림이 연속으로 들어 있는 텍스처 한 장을 크게 붙였습니다. 늘 같은 모양이고, 땅과 만나는 곳에 직선이 보였습니다.

![연막 옆에서 터진 폭발](/assets/img/posts/particle/smoke_explosion.jpg)
_폭발 연기가 연막 뒤로 가면 가려집니다._

## 전체 흐름

```mermaid
flowchart TB
    G["게임: 발사 · 폭발"] -->|"Emit_Particle<br/>처음 값만"| L["파티클 목록 (CPU)"]
    L --> U["매 프레임: 나이로 위치 계산<br/>먼 것부터 정렬 → 버퍼"]
    U --> V["VS: 사각형 만들기<br/>정점 버퍼 없음"]
    V --> P["PS: 종류별 모양을 노이즈로"]
    D["장면 깊이"] --> P
    S["연막의 투과율 + 앞 · 뒤 거리"] --> P
    P -->|"ONE / INV_SRC_ALPHA"| H["HDR 타깃 → Bloom"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 내보내기 | [Renderer_Particles.cpp L10–L30](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Particles.cpp#L10-L30) | 목록에 추가, 한도 |
| 상태 계산 · 정렬 | [Renderer_Particles.cpp L37–L100](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Particles.cpp#L37-L100) | 닫힌 식, 먼 것부터 |
| 그리기 | [Renderer_Particles.cpp L102–L131](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Particles.cpp#L102-L131) | `DrawInstanced(6, 개수)` |
| 사각형 만들기 | [Particle.hlsl L60–L112](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L60-L112) | 빌보드, 속도 방향으로 늘이기 |
| 종류별 모양 | [Particle.hlsl L229–L314](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L229-L314) | 7종류 |
| 깊이와 연막으로 가리기 | [Particle.hlsl L319–L343](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L319-L343) | 부드러운 경계, 투과율 |
| 블렌드 상태 | [PSO.cpp L255–L270](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/PSO.cpp#L255-L270) | 프리멀티플라이드 알파 |
| 연막의 앞 · 뒤 거리 | [Smoke.hlsl L268–L285](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Smoke.hlsl#L268-L285) | 두 번째 렌더 타깃 |
| 발사 이펙트 구성 | [BulletPath.cpp L323–L420](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/BulletPath.cpp#L323-L420) | 층마다 수명 · 속도 · 항력 |

## 1. 움직임: 적분하지 않고 식으로

파티클마다 처음 값만 기억하고, 매 프레임 나이를 넣어 위치를 바로 계산합니다. 항력 k와 중력 g가 있을 때의 답이 식으로 나오기 때문입니다.

[Renderer_Particles.cpp L59–L71](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Particles.cpp#L59-L71)

```cpp
if (d.Drag > 1e-3f)
{
    const float e = expf(-d.Drag * age);
    const XMVECTOR term = XMVectorScale(g, 1.f / d.Drag);       // 끝 속도 g/k
    const XMVECTOR v0m = XMVectorSubtract(v0, term);
    pos = XMVectorAdd(p0, XMVectorAdd(XMVectorScale(v0m, (1.f - e) / d.Drag), XMVectorScale(term, age)));
    vel = XMVectorAdd(XMVectorScale(v0m, e), term);
}
else
{
    pos = XMVectorAdd(p0, XMVectorAdd(XMVectorScale(v0, age), XMVectorScale(g, 0.5f * age * age)));
    vel = XMVectorAdd(v0, XMVectorScale(g, age));
}
```

- 매 프레임 조금씩 더해 가면 프레임률에 따라 도착하는 곳이 달라집니다. 식으로 구하면 30fps든 240fps든 같습니다.
- 항력이 크면 처음에 빠르게 나갔다가 금방 멈춥니다. 폭발다운 움직임은 대부분 여기서 나옵니다.
- 대신 부딪히거나 바람에 휘는 것은 식으로 풀 수 없습니다.

## 2. 불과 연기를 한 번에 그리는 블렌드

불은 뒤에 **더해지고**, 연기는 뒤를 **가립니다**. 보통은 블렌드 상태가 달라서 따로 그리는데, 그러면 불과 연기 사이의 앞뒤 순서가 틀어집니다.

프리멀티플라이드 알파는 색에 불투명도를 미리 곱해서 냅니다. 블렌드 식은 `파티클 색 + 뒤 x (1 - a)` 하나입니다.

| | rgb | a | 결과 |
| --- | --- | --- | --- |
| 불꽃 | 빛 | 0 | 뒤에 빛을 더하기만 한다 |
| 연기 | 색 x 불투명도 | 불투명도 | 뒤를 가린다 |
| 식어 가는 불 | 빛 + 그을음 색 x 불투명도 | 불투명도 | 빛나면서 가린다 |

[Particle.hlsl L342–L343](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L342-L343)

```hlsl
alpha *= vis;
return float4(emit * vis + col * alpha, alpha);
```

상태를 바꾸지 않으니 모든 파티클을 거리순으로 한 번에 그릴 수 있습니다. 불덩이가 식으며 검은 연기로 바뀌는 것도 파티클 하나로 됩니다.

불과 섬광의 색은 1을 훌쩍 넘는 값이라 [Bloom](/posts/hdr-bloom-tonemapping/)에서 번집니다.

## 3. 사각형으로 보이지 않게

픽셀 셰이더가 노이즈로 둥근 테두리를 깎아 모양을 만듭니다. 파티클마다 난수가 달라 같은 모양이 나오지 않습니다. 사각형이 드러나는 곳은 따로 막았습니다.

| 드러나는 곳 | 막은 방법 |
| --- | --- |
| 땅과 만나는 직선 | 장면 깊이와의 차이가 작을수록 옅게 (소프트 파티클) |
| 사각형 모서리 | 반지름 1에서 반드시 0이 되는 값을 곱한다 |
| 카메라가 연기 속에 들어감 | 파티클 중심까지의 거리로 통째로 옅게 |
| 카메라 앞을 스치는 파편 | 화면에서 차지하는 크기로 옅게 |

깊이 버퍼는 텍스처로 읽기만 합니다. 읽으면서 동시에 깊이 테스트에 쓰려면 읽기 전용 DSV가 필요한데, 어차피 셰이더가 깊이를 읽으니 가림도 셰이더에서 합니다.

## 4. 연막 뒤의 폭발

![가림 비교](/assets/img/posts/particle/occlusion.jpg)
_연막 뒤에서 폭발이 난 같은 순간. 왼쪽은 가림 없음, 오른쪽은 있음. 왼쪽에서는 뒤쪽 폭발의 회색 연기가 연막 앞에 그려집니다. 화면 앞쪽에 옅게 낀 것은 방금 쏜 포의 연기입니다._

[연막](/posts/volumetric-smoke/)은 레이마칭한 색과 투과율만 화면에 합성하고 깊이를 남기지 않습니다. 그 뒤에 그리는 파티클은 연막이 어디 있는지 몰라서 항상 연막 앞에 그려졌습니다.

연막의 깊이를 깊이 버퍼에 쓰는 것으로는 안 됩니다. 깊이 버퍼는 픽셀마다 표면 하나만 담는데 연막에는 **두께**가 있습니다. 그래서 레이마칭이 픽셀마다 연막이 시작하는 거리와 끝나는 거리를 두 번째 렌더 타깃에 남깁니다.

[Particle.hlsl L329–L340](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L329-L340)

```hlsl
if (gSmokeActive != 0)
{
    const int2 hpx = int2(uint2(px) >> 1);
    const float2 range = gSmokeRange.Load(int3(hpx, 0));
    if (range.y > 0.f)
    {
        const float T = gSmokeColor.Load(int3(hpx, 0)).a;
        const float dist = distance(pin.PosW, gEyePosW);
        const float inside = saturate((dist - range.x) / max(range.y - range.x, 0.5f));
        vis *= lerp(1.f, T, inside);
    }
}
```

- 연막보다 앞이면 그대로 그립니다.
- 뒤면 연막의 투과율을 곱합니다. 연막이 진하면 거의 사라집니다.
- 안에 있으면 들어간 깊이에 비례해 그 사이 값을 씁니다.

연막에 구멍이 뚫려 있으면 투과율이 높으니 그 사이로 폭발이 보입니다. 따로 처리한 것이 아니라 저절로 됩니다.

## 어떻게 가능했나

- **상태가 없는 파티클**: 처음 값과 시각만 있으면 언제의 모습이든 계산됩니다. 프레임 사이에 이어받을 것이 없습니다.
- **인덱스로 만드는 정점**: `SV_VertexID`와 `SV_InstanceID`만으로 사각형을 만들어, 파티클 하나에 64바이트만 올립니다.
- **연막이 이미 절반 해상도 텍스처였다**: 렌더 타깃 하나만 더 붙이면 거리를 함께 얻을 수 있었습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 계산하는 곳 | CPU | Compute + 간접 그리기 | 한 번에 수백 개라 정렬까지 CPU로 충분하다. 수만 개면 GPU로 옮겨야 한다 |
| 모양 | 노이즈 | 그림이 연속된 텍스처 | 매번 다르고 해상도 걱정이 없다. 대신 픽셀 셰이더가 비싸다 |
| 연막과의 가림 | 앞 · 뒤 거리 2개 | 깊이로 자른 3D 볼륨(froxel) | 텍스처 한 장으로 끝난다. 볼륨 방식은 정확하지만 메모리와 비용이 크다 |

## 이득과 손해

**이득**
- 블렌드 상태와 Draw가 하나씩입니다.
- 텍스처 파일 없이 층의 숫자만 바꿔 발사와 폭발을 만듭니다.

**손해**
- 픽셀 셰이더가 노이즈를 여러 번 계산합니다. 큰 연기가 화면을 여러 겹 덮으면 겹친 만큼 비용이 듭니다. 카메라 바로 앞에서 터질 때가 최악이고, 이 경우의 시간은 재지 않았습니다.
- 파티클끼리 부딪히거나 땅에서 튀지 않습니다. 파편은 땅속으로 들어가 깊이에 가려집니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 개수 한도 4,096 | 다 산 것부터 치우고, 그래도 차면 새것을 버린다 | 폭발 24개쯤이 겹치면 이펙트가 빠지기 시작한다 |
| 큰 파티클끼리 서로 뚫고 지나감 | 중심 거리로 정렬 | 순서가 바뀌는 순간 색이 튈 수 있다 |
| 연막의 밀도 분포 | 앞 · 뒤 거리로 직선 보간 | 연막 두 개가 떨어져 겹치면 사이의 빈 공간도 연막 속으로 본다 |
| 연막 텍스처가 절반 해상도 | 없음 | 연막 가장자리에서 가림이 1픽셀쯤 거칠다 |
| 카메라가 포연 속에 있을 때 | 거리로 옅게 | 옅은 직선 경계가 조금 보인다. 파티클마다 조명이 다른 탓으로 짐작하지만 확인하지 못했다 |
| 폭발 조명의 수명 | (1-t)²로 줄어든다 | 파티클은 몇 초면 끝나는데 점광원 수명은 10초로 잡혀 있다([BulletPath.cpp L269–L288](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/BulletPath.cpp#L269-L288)). 주석은 "짧게 번쩍"이라 의도와 다르다. 줄여야 한다 |

## 만들면서 겪은 문제

- **연기 테두리의 직선**: 처음 쓴 값 노이즈는 격자 모양이 그대로 남아, 가까이서 보면 연기 가장자리가 사각형 축과 나란했습니다. 기울기 노이즈로 바꾸고 옥타브마다 회전시켰습니다.
- **근평면에 잘린 흙 줄기**: 흙과 불꽃은 속도 방향으로 늘인 띠입니다. 3D 속도 방향 그대로 늘이면 사각형이 카메라 쪽으로 누워 근평면에 잘립니다. 속도를 카메라 평면에 투영해서 늘이니 사각형이 항상 화면과 나란합니다([Particle.hlsl L70–L84](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Particle.hlsl#L70-L84)).

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>프리멀티플라이드 알파의 장점은 무엇인가요?</summary>

더하기와 가리기를 같은 블렌드 상태로 표현합니다. 알파를 0으로 두면 더하기, 색에 알파를 곱해 두면 보통의 반투명이 됩니다. 불과 연기를 거리순으로 섞어 한 번에 그릴 수 있습니다. 텍스처를 선형 필터로 읽을 때 투명한 쪽의 색이 새어 나오지 않는 것도 장점입니다.
</details>

<details markdown="1">
<summary>반투명끼리는 왜 깊이 버퍼로 가릴 수 없나요?</summary>

깊이 버퍼는 픽셀마다 가장 가까운 표면 하나만 기억합니다. 반투명은 뒤에 있는 것이 비쳐야 하므로 뒤를 버리면 안 되고, 얼마나 가려지는지도 두께에 따라 다릅니다. 그래서 먼 것부터 정렬해 그리거나, 여기처럼 두께의 범위를 따로 기록합니다.
</details>

<details markdown="1">
<summary>파티클이 10만 개면 어떻게 바꾸겠나요?</summary>

위치 계산을 Compute로 옮기고, 죽은 자리를 재사용하는 목록과 간접 그리기를 씁니다. 정렬은 GPU 정렬을 쓰거나, 순서가 상관없는 더하기 파티클만 많이 두는 방법이 있습니다. 화면을 여러 겹 덮는 비용이 더 커지므로 절반 해상도에 그리는 것도 필요합니다.
</details>
