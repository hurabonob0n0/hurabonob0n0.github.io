---
title: "7. 볼류메트릭 연막 — 지형을 따라 퍼지고, 포탄에 뚫리는 연기"
date: 2026-12-22 22:00:30 +0900
categories: [탱크 게임, 환경과 이펙트]
tags: [dx12, volumetric, raymarching, flood-fill, dijkstra, compute]
mermaid: true
image:
  path: /assets/img/posts/smoke/tunnel.jpg
  alt: 연막에 포탄을 쏘면 구멍이 뚫렸다가 다시 메워진다
---

> **한 줄 요약**: 연막이 터질 때 CPU가 복셀 격자를 **다익스트라로 한 번 채우고** 칸마다 "몇 번째로 채워졌나"를 3D 텍스처에 적습니다. 셰이더는 그 번호가 지금까지 자란 만큼보다 작은 칸만 연기로 보고, 절반 해상도로 레이마칭합니다. 카운터 스트라이크 2의 연막을 참고했습니다.
{: .prompt-info }

## 결과

![포탄이 뚫은 구멍](/assets/img/posts/smoke/tunnel.jpg)
_왼쪽부터 쏘기 전, 쏜 직후, 약 1초 뒤_

포탄이 지나간 자리에 터널이 뚫리고 몇 초에 걸쳐 메워집니다.

![지형별 모양](/assets/img/posts/smoke/fill_terrain.jpg){: width="720" }
_같은 양의 연기를 다른 곳에 터뜨린 결과. 위 세 개는 평지(씨앗만 다름), 아래는 경사 · 골짜기 · 언덕 꼭대기. 위에서 본 모습과 옆 단면입니다. 게임 없이 돌리는 확인 도구로 그렸습니다._

## 전체 흐름

```mermaid
flowchart TB
    subgraph ONCE["터질 때 한 번 (CPU)"]
        A["80x40x80 복셀<br/>땅 밑과 탱크는 막힌 칸"] --> B["다익스트라로 14,000칸 채우기"]
        B --> C["채워진 순서 / 14,000<br/>→ 3D 텍스처"]
    end
    subgraph FRAME["매 프레임 (GPU)"]
        D["SmokeCarve.hlsl<br/>탱크가 헤친 자리 갱신"] --> E["레이마칭 (절반 해상도)<br/>순서 &lt; 성장 인 칸만 연기"]
        N["3D 노이즈<br/>처음 한 번 생성"] --> E
        E --> F["깊이를 보며 전체 해상도로<br/>장면 x 투과율 + 연기 빛"]
    end
    C --> E
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 플러드 필 | [SmokeFloodFill.cpp L48–L189](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/SmokeFloodFill.cpp#L48-L189) | 막힌 칸, 다익스트라, 순서 기록 |
| 걸음 비용 | [SmokeFloodFill.cpp L159–L176](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/SmokeFloodFill.cpp#L159-L176) | 지형을 따라 깔리게 하는 식 |
| 텍스처로 올리기 | [Renderer_Smoke.cpp L192–L210](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Smoke.cpp#L192-L210), [Renderer_Smoke.cpp L293–L314](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Smoke.cpp#L293-L314) | half 변환, 행 256 B 맞춤, 복사 |
| 노이즈 | [SmokeNoise.hlsl L93–L108](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/SmokeNoise.hlsl#L93-L108) | 반복되는 128³ Perlin-Worley |
| 밀도 | [Smoke.hlsl L84–L145](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Smoke.hlsl#L84-L145) | 모양 → 흔들기 → 깎기 → 구멍 |
| 레이마칭 | [Smoke.hlsl L198–L286](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Smoke.hlsl#L198-L286) | 걷기, 조명, 적분 |
| 합성 | [Smoke.hlsl L292–L314](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Smoke.hlsl#L292-L314) | 깊이를 보는 업샘플 |
| 포탄 구멍 | [Renderer_Smoke.cpp L219–L256](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Smoke.cpp#L219-L256) | 캡슐을 늘려 터널로 |
| 탱크가 헤치기 | [SmokeCarve.hlsl L39–L76](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/SmokeCarve.hlsl#L39-L76) | 파기 · 밀기 · 다시 차기 |
| 프레임 상태와 그리기 | [Renderer_Smoke.cpp L370–L487](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Smoke.cpp#L370-L487) | 성장 · 소멸, 패스 순서 |

## 1. 퍼지는 순서를 미리 구한다

연기가 퍼지는 것을 매 프레임 계산하지 않습니다. 터지는 순간에 "가까운 곳부터 차례로 채우면 몇 번째로 채워질까"를 한 번에 구해 둡니다.

그러면 셰이더는 비교 한 번으로 퍼지는 모습을 만듭니다. `성장`이 0에서 1로 커지는 동안 `순서 < 성장`인 칸이 늘어납니다. 3D 텍스처 하나에 애니메이션 전체가 들어 있는 셈입니다.

**왜 BFS가 아니라 다익스트라인가.** 이웃 칸까지의 거리가 다릅니다. 옆은 1, 대각선은 1.41, 공간 대각선은 1.73입니다. BFS는 모두 한 걸음으로 세서 연기가 각진 모양이 됩니다. 다익스트라는 실제 거리로 순서를 정해 둥글게 퍼지고, 무엇보다 **걸음마다 비용을 다르게 줄 수 있습니다.**

[SmokeFloodFill.cpp L159–L176](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/SmokeFloodFill.cpp#L159-L176)

```cpp
const float groundNext = ground[Column(nx, nz)];
const float vy = (dy > 0) ? UP_COST : DOWN_COST;
const float flat = std::sqrt(static_cast<float>(dx * dx + dz * dz));
const float hover = CellY(ny) - groundNext;
if (hover > MAX_HOVER)
    continue;
const float h = std::max(hover - HUG_FREE, 0.f);
float mult = 1.f + HUG_COST * h + HUG_COST2 * h * h;
if (flat > 0.f)
    mult *= std::min(std::max(1.f - SLOPE_WEIGHT * (groundHere - groundNext) / (flat * vs), 0.5f), 1.7f);
mult *= 0.6f + 0.8f * ValueNoise(nx * 0.22f, ny * 0.22f, nz * 0.22f, seed);
mult *= 0.92f + 0.16f * Hash01(static_cast<uint32_t>(nidx) * 747796405u ^ seed);
const float c = node.first + std::sqrt(flat * flat + dy * dy * vy * vy) * mult;
if (c < cost[nidx] && c < MAX_REACH)
{
    cost[nidx] = c;
    open.push({ c, nidx });
}
```

- 위로 가는 걸음은 1.5배 비쌉니다. 옆으로 퍼지고 덜 솟습니다.
- 땅에서 2 m보다 높이 뜨면 점점 비싸지고, 9 m를 넘으면 못 갑니다. 절벽 너머 허공에 연기 벽이 서는 것을 막습니다.
- 내리막은 싸고 오르막은 비쌉니다. 그래서 경사를 타고 흐르고 골짜기에 고입니다.
- 덩어리 노이즈를 곱해 던질 때마다 모양이 조금씩 다릅니다.

실제 유체 계산은 아닙니다. "무거운 연기처럼 보이는 비용"을 정한 것입니다.

칸 수(14,000)로 멈추기 때문에 한쪽이 막히면 남은 양이 열린 쪽으로 갑니다. 연기의 부피가 유지되는 것처럼 보입니다.

## 2. 복셀을 연기처럼 보이게

복셀은 0.5 m라서 그대로 그리면 계단이 보입니다. 순서대로 세 가지를 합니다.

1. 노이즈로 **읽는 위치를 흔들어** 계단과 둥근 윤곽을 흩뜨립니다.
2. 옅은 곳부터 노이즈로 **깎아** 뭉게뭉게한 가장자리를 만듭니다.
3. 더 잔 노이즈로 한 번 더 깎습니다.

노이즈를 읽는 위치를 바람 방향과 위쪽으로 조금씩 옮기면 연기가 흐르는 것처럼 보입니다.

## 3. 레이마칭

연기에는 표면이 없습니다. 카메라에서 광선을 쏘아 연기 속을 조금씩 걸으며, 걸음마다 "얼마나 가려졌나"와 "얼마나 빛나나"를 쌓습니다.

[Smoke.hlsl L264–L279](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Smoke.hlsl#L264-L279)

```hlsl
    // 구간 하나를 해석적으로 적분 (Hillaire 2015): 걸음이 커도 에너지가 맞다
    const float stepT = exp(-sigmaT * dt);
    scattered += T * gSmokeAlbedo * light * (1.f - stepT);
    T *= stepT;
    if (1.f - stepT > 0.004f)       // 눈에 띄게 빛을 줄인 걸음만 앞·뒤 거리로
    {
        if (front < 0.f)
            front = t;
        back = t + dt;
    }
    if (T < 0.01f)
    {
        T = 0.f;
        break;
    }
}
```

투과율은 지나온 연기의 두께에 따라 지수로 줄어듭니다(Beer-Lambert). 걸음 안에서도 투과율이 변하므로 `빛 x (1 - 걸음 투과율)`로 한 걸음을 적분합니다. 걸음이 커도 밝기가 크게 틀어지지 않습니다.

걸음마다 빛은 이렇게 구합니다.

- 해 쪽으로 6번 더 걸어 두께를 재고, 그만큼 어둡게 합니다. 연기가 스스로에게 드리우는 그림자입니다.
- 그림자맵을 읽어 탱크의 그림자가 연기에 드리웁니다.
- 빛이 여러 번 튕기는 효과를 흉내 낸 항을 더합니다. 이게 없으면 카메라가 연기 속에 들어갔을 때 거의 까맣습니다.
- 가까운 점광원 8개까지 더해서 폭발이 연기를 비춥니다.

**비용을 줄인 방법**

| 방법 | 효과 |
| --- | --- |
| 절반 해상도 | 광선 수가 4분의 1 |
| 연막을 감싼 상자 안에서만 걷기 | 화면 밖 · 연막 밖 광선은 바로 끝 |
| 깊이 버퍼에서 멈추기 | 땅과 탱크 뒤는 안 걷는다 |
| 투과율 1% 아래면 중단 | 진한 연기는 앞쪽 몇 m만 걷는다 |
| 시작 위치를 픽셀마다 흔들기 | 걸음이 커도 층 무늬 대신 고운 노이즈 |

## 4. 절반 해상도를 되돌리기

그냥 키우면 탱크 가장자리에서 연기가 번집니다. 주변 절반 해상도 텍셀 4개를 섞되, **이 픽셀과 깊이가 다른 텍셀은 가중치를 크게 낮춥니다.** 탱크 픽셀은 탱크 깊이로 계산한 연기만, 배경 픽셀은 배경까지 걸은 연기만 가져갑니다.

합성은 블렌드 `ONE / SRC_ALPHA`입니다. 알파에 투과율을 담아 두면 `연기 빛 + 뒤 장면 x 투과율`이 블렌드 한 번으로 끝납니다.

## 5. 뚫리고 헤쳐지는 연기

**포탄**: 지난 위치에서 이번 위치까지를 캡슐로 보고 그 안의 밀도를 줄입니다. 같은 포탄이면 새 구멍을 만들지 않고 캡슐을 늘려서 구멍 한 칸으로 긴 터널이 됩니다. 시간이 지나면 세기를 줄여 메웁니다.

**탱크**: 1 m 칸짜리 3D 텍스처에 "얼마나 파였나"와 "얼마나 밀렸나"를 적습니다. 차체 상자 안은 파고, 둘레는 바깥과 진행 방향으로 밉니다. 파인 자리는 4.5초에 걸쳐 다시 찹니다.

![탱크가 지나간 자리](/assets/img/posts/smoke/carve.jpg)
_탱크가 뚫고 나온 자리. 차체 모양의 터널이 남습니다. (사막 색을 넣기 전 화면)_

## 어떻게 가능했나

- **지형을 아는 쪽과 그리는 쪽을 나눴다**: 지형 높이 함수는 CPU에 있고 필요한 때는 터지는 순간뿐입니다. GPU는 결과 텍스처만 받습니다.
- **애니메이션을 숫자 하나로 줄였다**: 순서를 저장했기 때문에 퍼지는 데 CPU도 업로드도 들지 않습니다.
- **플러드 필에 D3D가 없다**: 따로 떼어 놓은 덕분에 게임을 띄우지 않고 같은 코드로 그림을 그려 비용 식을 조절했습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 표현 | 복셀 + 레이마칭 | 빌보드 파티클 | 안으로 들어가도 평면이 안 보이고, 구멍과 그림자가 자연스럽다. 대신 비싸다 |
| 퍼지는 방식 | 다익스트라 한 번 | 유체 시뮬레이션 | 결과를 예측할 수 있고 한 번으로 끝난다. 대신 터진 뒤에 문이 열려도 다시 흐르지 않는다 |
| 플러드 필 위치 | CPU | Compute | 우선순위 큐는 GPU에서 다루기 어렵다. 한 번뿐이라 CPU로 충분하다 |
| 해상도 | 절반 + 깊이를 보는 업샘플 | 전체, 또는 1/4 + 시간 누적 | 시간 누적은 TAA가 있어야 한다 |

## 이득과 손해

**이득**
- 지형과 탱크에 맞는 모양이 자동으로 나옵니다. 손으로 만든 이펙트가 아닙니다.
- 게임 규칙에 쓸 수 있는 모양이 CPU에도 있습니다. AI 시야를 막는 데 쓸 수 있지만 아직 연결하지 않았습니다.

**손해**
- 화면을 연막이 가득 채우면 비용이 가장 큽니다. 이때의 GPU 시간은 아직 따로 재지 않았습니다.
- 터지는 순간 CPU가 멈칫합니다(아래 측정).
- 노이즈가 섞인 화면이라 자세히 보면 고운 입자가 보입니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 터질 때 끊김 | 칸 수와 거리 한도 | 게임 스레드에서 그대로 돌린다. 워커 스레드로 옮기고 다음 프레임에 올리는 것이 맞다 |
| 3D 텍스처 쓰는 중에 GPU가 읽음 | GPU 텍스처는 명령 큐에서 순서대로 복사 | 업로드 버퍼는 연막 칸마다 하나뿐이다. 같은 칸을 몇 프레임 안에 두 번 쓰면 이전 복사와 겹칠 수 있다. 연막이 4개일 때 5번째부터 오래된 칸을 다시 쓰므로 보통은 일어나지 않는다 |
| 옆 칸 연막이 섞임 | 연막 4개를 텍스처 하나에 쌓고, 격자 바깥 한 겹은 늘 비운다 | 없음 |
| 연막 4개, 구멍 16개 한도 | 가장 오래된 것부터 덮어쓴다 | 많이 쏘면 앞의 구멍이 갑자기 메워진다 |
| 반투명과의 앞뒤 | 연막의 앞 · 뒤 거리를 따로 남겨 파티클이 읽는다 | 포탄 궤적은 이 검사를 하지 않는다. [파티클 글](/posts/combat-particles/)에서 설명 |

## 측정

| 자리 | 흘러내린 높이 | 크기 (가로 · 높이 · 세로) | 플러드 필 |
| --- | --- | --- | --- |
| 평지 | 0.25 m | 24.5 · 7.5 · 23 m | 7.2~7.5 ms |
| 경사 | 7.5 m | 20.5 · 14 · 22.5 m | 7.6 ms |
| 골짜기 | 1.8 m | 26.5 · 15 · 18.5 m | 7.6 ms |
| 언덕 꼭대기 | 9.8 m | 18 · 15.5 · 20.5 m | 7.7 ms |

측정 조건: 확인 도구, `/O2` 빌드, 실제 게임 높이맵. Debug 게임 안에서는 57 ms가 걸려 눈에 띄게 끊깁니다. 최적화 빌드의 게임 안 시간은 아직 재지 않았습니다.

## 만들면서 겪은 문제

- **허공에 선 연기 벽**: 처음에는 절벽 위에서 터뜨리면 연기가 허공에 수직으로 섰습니다. 땅에서 뜬 높이에 2차로 비싸지는 비용과 9 m 한도를 넣었습니다.
- **언덕에서 칼로 자른 듯 끝남**: 격자 바닥이 모자라 내리막 쪽이 잘렸습니다. 둘레 15 m의 가장 낮은 땅까지, 최대 12 m 격자를 내렸습니다.
- **연기 속이 새까맘**: 한 번만 튕긴 빛으로는 깊은 곳에 빛이 안 닿습니다. 여러 번 튕긴 빛을 흉내 낸 작은 값을 더했습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>왜 순서를 저장했나요?</summary>

프레임마다 채워진 칸 목록을 새로 올리지 않으려는 것입니다. 순서를 한 번 올려 두면 셰이더가 성장 값과 비교만 해서 어느 시점의 모양이든 만듭니다. 천천히 퍼지게 하거나 되감는 것도 숫자만 바꾸면 됩니다.
</details>

<details markdown="1">
<summary>걸음 수를 줄이면 어떤 문제가 생기고, 어떻게 가리나요?</summary>

걸음이 크면 모든 픽셀이 같은 깊이에서 샘플해 층 무늬가 보입니다. 시작 위치를 픽셀마다 다르게 흔들면 층이 노이즈로 바뀌어 덜 거슬립니다. TAA가 있으면 이 노이즈를 여러 프레임에 걸쳐 평균 낼 수 있습니다.
</details>

<details markdown="1">
<summary>깊이를 보지 않고 업샘플하면 어떻게 되나요?</summary>

탱크 앞의 픽셀이 바로 옆 배경 픽셀의 연기를 섞어 가져옵니다. 배경 쪽 광선은 훨씬 멀리 걸었으니 연기가 더 진하고, 탱크 윤곽을 따라 연기 색 테두리가 생깁니다.
</details>

<details markdown="1">
<summary>멀티플레이라면 무엇을 고쳐야 하나요?</summary>

연막은 시야를 가리므로 모두에게 같은 모양이어야 합니다. 플러드 필은 지형 · 위치 · 씨앗이 같으면 같은 결과를 내도록 짰으니 서버가 위치와 씨앗을 보내면 됩니다. 다만 막는 탱크의 위치와 부동소수점 계산이 기기마다 다를 수 있어서, 엄밀히 하려면 서버가 채워진 결과를 보내거나 막는 것을 지형으로만 제한해야 합니다. 지금은 싱글플레이에서만 쓰고 있습니다.
</details>
