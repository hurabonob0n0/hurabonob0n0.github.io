---
title: "8. 풀숲 — 덤불 47만 개를 CPU 없이 흔들고 눕히기"
date: 2026-12-22 22:05:27 +0900
categories: [탱크 게임, 환경과 이펙트]
tags: [dx12, grass, gpu-driven, vertex-shader, bezier, lod, compute]
mermaid: true
image:
  path: /assets/img/posts/grass/overview.jpg
  alt: 사막 위의 노란 풀밭
---

> **한 줄 요약**: 덤불 475,178개를 로딩 때 한 번 GPU에 올려 두고 다시는 고치지 않습니다. 바람은 정점 셰이더가 시간으로 계산하고, 탱크에 눌린 자국은 **작은 GPU 맵 하나**에만 적습니다. 프레임 전체가 3.9 ms입니다.
{: .prompt-info }

[GPU 주도 렌더링](/posts/gpu-driven-rendering/)의 정적 상주를 가장 크게 써먹는 곳입니다.

## 결과

![위에서 본 풀밭](/assets/img/posts/grass/overhead.jpg)
_240 m까지 보이는 풀밭. 노란 곳과 초록 곳이 덩어리로 나뉩니다. (지형 색을 바꾸기 전 화면)_

| | 처음 | 지금 |
| --- | --- | --- |
| 덤불 | 289,279개 | 475,178개 |
| 보이는 거리 | 110 m | 240 m |
| 풀잎 | 12장 | 가까이 18장, 멀리 7장 |

## 전체 흐름

```mermaid
flowchart TB
    A["로딩: 흩뿌리기<br/>덤불마다 월드 행렬 하나"] --> B["Default 힙에 상주<br/>가까운 단계 + 먼 단계"]
    B --> C["컬링 CS<br/>절두체 · Hi-Z · 거리 단계"]
    T["탱크 위치 (CPU)"] --> D["Trample.hlsl<br/>눌림 맵 1200² 갱신"]
    C --> V["정점 셰이더<br/>풀잎 휘기 = 원래 휨 + 바람 + 눌림"]
    D --> V
    V --> G["G-Buffer"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 덤불 메시 | [Grass.cpp L11–L122](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Grass.cpp#L11-L122) | 정점에 위치 대신 매개변수 |
| 흩뿌리기 | [Grass.cpp L208–L244](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Grass.cpp#L208-L244) | 격자 + 흔들기 + 풀밭 노이즈 |
| GPU에 등록 | [Grass.cpp L246–L269](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Grass.cpp#L246-L269) | 단계별 거리 범위 |
| 거리로 단계 고르기 | [Cull.hlsl L114–L126](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L114-L126) | 최소 · 최대 거리 |
| 풀잎 만들기 | [Default.hlsl L82–L165](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L82-L165) | 페이드, 바람, 베지어, 색 |
| 눌림 맵 갱신 | [Trample.hlsl L35–L72](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Trample.hlsl#L35-L72) | 회복, 탱크 도장 |
| 탱크 넘기기 | [Grass.cpp L292–L352](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Grass.cpp#L292-L352) | 차체 사각형과 진행 방향 |
| 눌림 맵 실행 | [Renderer_Environment.cpp L146–L183](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Environment.cpp#L146-L183) | Dispatch, 상태 전환 |

## 1. 흔들리는데 왜 "정적"인가

풀은 움직이지만 **덤불의 데이터는 바뀌지 않습니다.** 바람은 위치와 시간의 함수라서, 정점 셰이더가 그때그때 계산하면 됩니다. 저장할 것이 없으니 고칠 것도 없습니다.

눌린 자국은 다릅니다. 탱크가 언제 어디를 지나갔는지 기억해야 합니다. 이것만 따로 떼어 1200 x 1200 칸짜리 맵에 적습니다. 덤불 47만 개를 고치는 대신 맵 하나를 고칩니다.

| 무엇 | 어디에 | 누가 고치나 |
| --- | --- | --- |
| 덤불 위치 · 크기 | 정적 버퍼 | 아무도 (로딩 때 한 번) |
| 바람 | 저장 안 함 | 정점 셰이더가 시간으로 계산 |
| 눌림 | 눌림 맵 (0.5 m 칸) | Compute, 매 프레임 |

## 2. 풀잎 한 장 만들기

정점에는 위치가 아니라 풀잎의 **설명서**가 들어 있습니다. 뿌리 위치, 길이, 면이 보는 방향, 폭, 난수, 그리고 "뿌리에서 얼마나 올라온 점인가"입니다. 셰이더가 이걸로 곡선을 그립니다.

[Default.hlsl L123–L136](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L123-L136)

```hlsl
// 끝이 가는 방향: 위(1) + 수평 성분(원래 휨 + 바람 + 눌림). 눌림 4 = 거의 눕는다 (약 76도)
const float2 H = face * vin.NormalL.y + windH + trample.xy * (press * 4.f);
const float3 up = float3(0.f, 1.f, 0.f);
float3 tipDir = normalize(float3(H.x, 1.f, H.y));
tipDir.y = max(tipDir.y, 0.06f);        // 눌려도 땅 밑으로 안 들어가게
tipDir = normalize(tipDir);

// 2차 베지어: 서 있을 때는 무릎(P1)이 거의 수직이라 끝쪽만 휘고, 눌리면 무릎도 끝 방향으로 누워 뿌리부터 눕는다
const float3 P0 = rootW;
const float3 P1 = P0 + normalize(lerp(up, tipDir, 0.35f + 0.65f * press)) * (h * 0.5f);
const float3 P2 = P0 + tipDir * h;
const float  u = 1.f - t;
const float3 center = u * u * P0 + 2.f * u * t * P1 + t * t * P2;
const float3 along = normalize(2.f * u * (P1 - P0) + 2.f * t * (P2 - P1) + float3(0.f, 1e-5f, 0.f));
```

- 풀잎은 점 3개(뿌리, 무릎, 끝)로 정해지는 2차 베지어 곡선입니다.
- 끝이 향하는 방향 하나에 원래 휨, 바람, 눌림을 모두 더합니다. 효과를 더 넣고 싶으면 이 합에 넣으면 됩니다.
- 눌리면 무릎도 같이 눕습니다. 무릎이 서 있으면 뿌리에서 꺾이지 않고 활처럼 휘기만 합니다.
- 위치만 옆으로 밀면 풀잎이 늘어나 보입니다. 방향을 정하고 길이를 곱하기 때문에 길이가 거의 유지됩니다.

바람은 바람 방향으로 흘러가는 큰 물결(돌풍)에 풀잎마다 다른 작은 떨림을 더합니다. 물결의 위상을 월드 위치로 정해서, 풀밭을 가로질러 파도가 지나가는 것처럼 보입니다.

## 3. 탱크가 지나간 자국

[Trample.hlsl L44–L69](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Trample.hlsl#L44-L69)

```hlsl
// (1) 회복
t.z = max(t.z - gDeltaTime * gRecoverRate, 0.f);

// (2) 누르기
const float2 p = gOrigin + (float2(id.xy) + 0.5f) * gTexel;     // 이 텍셀 중심 (월드 xz)
for (uint i = 0; i < gStamperCount; ++i)
{
    const GrassStamper s = gStampers[i];
    const float2 d = p - s.Position;
    const float  along = dot(d, s.Forward);
    const float2 right = float2(s.Forward.y, -s.Forward.x);
    const float  side = dot(d, right);
    if (abs(along) > s.HalfLength || abs(side) > s.HalfWidth)
        continue;

    // 궤도 밑 = 완전히 눕는다. 궤도 사이는 차체 바닥이 풀 윗부분만 누른다
    const bool  onTrack = abs(side) >= s.HalfWidth - s.TrackWidth;
    const float press = onTrack ? 1.f : 0.55f;
    if (press < t.z)
        continue;       // 이미 더 눌려 있으면 그대로 (방향도 그대로)

    // 눕는 방향 = 탱크가 가는 방향 (후진이면 뒤로). 서 있으면 앞 방향
    const float dirSign = (s.MoveSign < 0.f) ? -1.f : 1.f;
    t.xy = s.Forward * dirSign;
    t.z = press;
}
```

- 매 프레임 모든 칸의 눌림을 조금씩 줄입니다. 9초면 다 일어섭니다.
- 탱크 차체 사각형 안의 칸은 다시 누릅니다. 궤도 밑은 끝까지, 차체 바닥은 절반쯤입니다.
- 눕는 방향은 탱크가 가는 방향이고, 후진하면 반대입니다.

버퍼는 하나뿐이고 모든 프레임이 이어 씁니다. 프레임마다 따로 두면 지난 프레임의 결과를 이어받을 수 없습니다. 명령이 큐 하나에서 순서대로 실행되니 GPU 안에서는 겹치지 않습니다.

![지나간 자리](/assets/img/posts/grass/trail.jpg)
_풀숲 속의 탱크. 궤도에 눌린 풀이 눕습니다. (처음 버전 화면)_

## 4. 멀리까지 싸게: 두 단계

덤불마다 가까운 메시(풀잎 18장, 삼각형 90개)와 먼 메시(7장, 21개)를 **둘 다 등록**하고 컬링 셰이더가 거리로 고릅니다. 인스턴스가 두 배(풀만 약 95만)지만 컬링은 거리 비교라 쌉니다. CPU는 단계를 고르지 않습니다.

55~75 m에서는 둘 다 그립니다. 정점 셰이더가 풀잎의 난수로 한 장씩 없애고 한 장씩 나타나게 해서, 단계가 바뀌는 선이 보이지 않습니다.

멀수록 풀잎을 **넓게** 만듭니다. 풀잎이 1픽셀보다 가늘어지면 픽셀 중심에 걸렸다 안 걸렸다 하며 깜빡이고, 사이로 바닥이 비칩니다. 먼 풀밭은 풀잎 모양보다 땅을 얼마나 덮는지가 중요합니다.

## 어떻게 가능했나

- **배치는 고정, 움직임은 함수**: 바람을 상태가 아니라 시간의 함수로 두어서 CPU의 일이 덤불 수와 상관없어졌습니다.
- **상태를 공간에 적었다**: 눌림을 덤불마다 갖지 않고 땅의 칸에 적었습니다. 덤불을 두 배로 늘려도 눌림 비용은 그대로입니다. [바퀴 자국](/posts/track-marks/)과 [연막 헤치기](/posts/volumetric-smoke/)도 같은 생각입니다.
- **기존 셰이더를 그대로 씀**: 정점 셰이더만 새로 만들고 픽셀 셰이더와 컬링은 공유합니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 덤불을 어디서 만드나 | CPU가 로딩 때 | Compute가 매 프레임 카메라 둘레에 | 한 번이면 끝나고 위치가 고정된다. 넓은 맵이면 메모리 때문에 Compute 생성이 맞다 |
| 풀잎 모양 | 정점 셰이더의 곡선 | 알파 테스트한 사각형 텍스처 | 가까이에서 입체로 휘고, 겹쳐 그리는 낭비가 적다 |
| 눌림 | 월드 맵 한 장 | 덤불마다 상태 | 덤불 수와 무관하고 이어받기가 쉽다 |
| 그림자 | 받기만 한다 | 드리우기도 | 캐스케이드 3장에 다시 그리기에는 비싸다. 접촉 부분은 [SSAO](/posts/ssao/)가 조금 메운다 |

## 이득과 손해

**이득**
- 덤불을 29만에서 47만으로 늘려도 매 프레임 CPU가 하는 일이 같습니다.
- 자국, 바람, 거리 단계가 모두 GPU 안에서 끝납니다.

**손해**
- 정적 버퍼가 덤불마다 두 단계씩 자리를 씁니다. 월드 행렬을 그대로 저장하는데, 풀은 위치 · 회전 · 크기만 있으면 되므로 크게 줄일 수 있습니다.
- 로딩이 길어집니다. 처음 정렬하고 올리는 프레임이 2.46초까지 걸렸고(Debug), 이게 [물리 버그](/posts/physx-tank/)로 이어졌습니다.
- G-Buffer를 그리는 시간 1.67 ms 중 많은 부분이 풀일 것입니다. 풀만 따로 재지는 않았습니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 프레임이 길 때 한 번에 회복 | 시간을 0.1초로 자른다 | 없음 |
| 눕거나 흔들린 풀이 컬링 구를 벗어남 | 구를 가장 긴 풀잎까지 키웠다 | 바람을 더 세게 하면 다시 봐야 한다 |
| 맵 밖 탱크 | 칸 범위를 검사한다 | 600 m 밖의 풀은 안 눌린다 |
| 눌림 맵 전체를 매 프레임 돈다 | 칸마다 몇 줄뿐이다 | 144만 칸 중 대부분은 바뀔 것이 없다. 바퀴 자국처럼 찍은 시각을 저장하면 탱크 둘레만 돌면 된다 |
| 경사에서 뿌리가 뜸 | 덤불을 3 cm 묻는다 | 덤불 하나에 높이가 하나라, 급경사에서는 가장자리 풀잎이 뜨거나 묻힌다 |

## 측정

| 항목 | 값 |
| --- | --- |
| 프레임 | 3.88 ms (258 fps) |
| CPU 작업 | 3.46 ms |
| GPU 전체 | 3.51 ms |
| 그중 장면(풀 포함) | 1.67 ms |
| 그중 컬링 + 눌림 맵 + 연막 준비 | 0.22 ms |

측정 조건: 2026-12-22, Debug 빌드, RTX 4070, 1920x1080, 기본 카메라, 정적 인스턴스 950,558개(풀 두 단계 + 나무), 적 탱크 1대. 엔진 타이머의 0.25초 평균.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>흔들리는 풀을 왜 정적으로 올렸나요?</summary>

바뀌는 것은 덤불의 데이터가 아니라 정점의 최종 위치입니다. 최종 위치는 시간, 바람, 눌림 맵으로 매번 계산할 수 있으므로 인스턴스 데이터는 고칠 필요가 없습니다.
</details>

<details markdown="1">
<summary>먼 풀을 왜 넓히나요?</summary>

1픽셀보다 가는 삼각형은 픽셀 중심을 지날 때만 그려집니다. 카메라나 바람이 조금만 움직여도 나타났다 사라져서 풀밭이 반짝입니다. 풀잎 수를 줄이고 대신 넓히면 덮는 면적은 비슷하면서 안정적입니다.
</details>

<details markdown="1">
<summary>눌림 맵을 프레임 리소스마다 따로 두지 않은 이유는요?</summary>

프레임마다 따로 두는 것은 CPU가 쓰는 동안 GPU가 읽는 충돌을 막기 위해서입니다. 눌림 맵은 CPU가 건드리지 않고 GPU만 읽고 씁니다. 큐 안에서 순서가 정해져 있으니 하나로 충분하고, 오히려 하나여야 지난 프레임의 자국이 이어집니다.
</details>

<details markdown="1">
<summary>더 넓은 맵이면 어떻게 바꾸겠나요?</summary>

덤불을 모두 저장하지 않고, 카메라 둘레의 칸에서 Compute가 위치 해시로 매 프레임 만들겠습니다. 같은 칸은 항상 같은 풀이 나오므로 저장이 필요 없습니다. 눌림 맵도 카메라를 따라다니는 창으로 바꿔야 합니다.
</details>
