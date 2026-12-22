---
title: "9. 바퀴 자국 — 데칼 수천 개 대신 텍스처 한 장"
date: 2026-12-22 22:06:27 +0900
categories: [탱크 게임, 환경과 이펙트]
tags: [dx12, compute, uav, terrain, decal]
mermaid: true
image:
  path: /assets/img/posts/track/top.jpg
  alt: 탱크 뒤로 궤도 자국이 남은 지형
---

> **한 줄 요약**: 600 m 땅을 덮는 텍스처 한 장에 탱크가 지나간 자리를 Compute로 찍고, 지형 픽셀 셰이더가 그걸 읽어 다져진 흙과 궤도 무늬를 그립니다. **찍은 시각**을 함께 적어서, 자국을 지우는 작업을 따로 하지 않습니다.
{: .prompt-info }

## 결과

![옆에서 본 자국](/assets/img/posts/track/side.jpg)
_궤도 두 줄이 남습니다. 60초 유지되고 60초에 걸쳐 사라집니다. (사막 색을 넣기 전 화면)_

자국이 몇 킬로미터가 되어도 비용이 같습니다. 탱크가 찍는 넓이는 매 프레임 차체 크기뿐이고, 지형은 텍스처를 한 번 더 읽을 뿐입니다.

## 전체 흐름

```mermaid
flowchart LR
    T["탱크 위치 · 방향"] --> C["Compute<br/>차체 둘레 칸만"]
    C -->|"진하기, 방향, 찍은 시각"| M["자국 맵<br/>3072², 0.2 m 칸"]
    M --> P["지형 픽셀 셰이더<br/>나이 = 지금 - 찍은 시각<br/>색 어둡게 + 노멀 기울이기"]
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 맵 만들기 | [Renderer_Environment.cpp L44–L73](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Environment.cpp#L44-L73) | 3072², SRV와 UAV |
| 탱크마다 Dispatch | [Renderer_Environment.cpp L77–L132](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Environment.cpp#L77-L132) | 차체를 덮는 칸만 |
| 찍기 | [Trample.hlsl L93–L130](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Trample.hlsl#L93-L130) | 궤도 띠, 부드러운 가장자리 |
| 지형에 그리기 | [Default.hlsl L332–L351](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L332-L351) | 색, 링크 홈, 노멀 |

## 1. 한 칸에 적는 것

`R16G16B16A16_FLOAT` 한 칸에 네 값을 적습니다.

| 채널 | 내용 | 쓰는 곳 |
| --- | --- | --- |
| x | 진하기 0~1 | 얼마나 어둡게 |
| y, z | 진행 방향 | 궤도 링크 무늬의 방향 |
| w | 찍은 시각(초) | 나이 계산 |

핵심은 시각입니다. 보통은 매 프레임 맵 전체를 조금씩 흐리게 합니다. 이 맵은 943만 칸이라 바뀔 것도 없는 칸을 계속 돌게 됩니다. 시각을 적어 두면 **읽는 쪽이** 나이를 계산해 흐리게 하면 됩니다. 쓰는 일은 탱크 둘레에서만 일어납니다.

## 2. 찍기

탱크마다 차체를 덮는 정사각형을 칸 단위로 구해 그만큼만 Dispatch합니다. 차체가 약 9 m니까 한 변이 50칸쯤입니다.

[Trample.hlsl L114–L129](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Trample.hlsl#L114-L129)

```hlsl
// 가장자리를 부드럽게: 궤도 띠 안쪽·바깥쪽 10cm, 앞뒤 끝 40cm (바퀴가 땅에 닿는 길이가 차체보다 짧다)
const float edge = smoothstep(0.f, 0.1f, min(side - inner, s.HalfWidth - side));
const float ends = smoothstep(0.f, 0.4f, s.HalfLength - along);
const float press = edge * ends;

// 이전 자국이 이번 것보다 진하면 유지 (흐려진 정도까지 반영해서 비교)
const float4 old = gTrackMarks[texel];
const float oldK = old.x * saturate(1.f - (gNow - old.w - TRACK_HOLD_SECONDS) / TRACK_FADE_SECONDS);
if (press <= oldK)
    return;

// 방향은 부호를 맞춘다 (x >= 0): 앞으로 간 자국과 뒤로 간 자국이 섞여도 선형 필터에서 0 이 되지 않게. 무늬는 부호와 상관없다
float2 dir = s.Forward;
if (dir.x < 0.f)
    dir = -dir;
gTrackMarks[texel] = float4(press, dir, gNow);
```

- 띠의 가장자리 10 cm와 앞뒤 끝 40 cm를 부드럽게 해 네모난 도장 자국이 안 보이게 합니다.
- 이미 있는 자국이 더 진하면 그대로 둡니다. 흐려진 정도까지 반영해서 비교합니다. 그래서 탱크 앞뒤 끝의 옅은 부분이 방금 찍은 진한 자국을 지우지 않습니다.

**방향의 부호를 맞추는 이유**: 텍스처는 이웃 칸을 섞어 읽습니다. 앞으로 간 자국 (1, 0)과 뒤로 간 자국 (-1, 0)이 나란하면 섞은 값이 (0, 0)이 되어 방향이 사라집니다. 궤도 무늬는 앞뒤가 같으니 x가 항상 0 이상이 되게 뒤집어 저장합니다.

## 3. 지형에 그리기

[Default.hlsl L340–L350](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Default.hlsl#L340-L350)

```hlsl
const float age = gGrassTime - mark.w;
const float k = mark.x * saturate(1.f - (age - TRACK_HOLD_SECONDS) / TRACK_FADE_SECONDS);
if (k <= 0.001f)
    return;

const float len = length(mark.yz);
const float2 dir = (len > 1e-3f) ? mark.yz / len : float2(1.f, 0.f);
const float phase = dot(posW.xz, dir) / TRACK_LINK_PITCH;
const float groove = smoothstep(0.30f, 0.45f, abs(frac(phase) - 0.5f));    // 1 = 링크 사이 홈
albedo *= lerp(1.f, 0.58f - 0.16f * groove, k);
normalW = normalize(normalW + float3(dir.x, 0.f, dir.y) * (cos(phase * 6.2831853f) * 0.45f * k));
```

진행 방향으로 0.2 m마다 링크 홈을 넣고, 노멀을 같은 간격으로 기울입니다. 홈은 색만 바꾼 것이지만 노멀이 함께 흔들려서 빛을 받으면 파인 것처럼 보입니다. 무늬는 텍스처에 저장하지 않고 위치로 계산합니다. 0.2 m 칸으로는 0.2 m 무늬를 담을 수 없기 때문입니다.

## 어떻게 가능했나

- **땅은 위에서 보면 평면**: 월드의 (x, z)가 바로 텍스처 좌표입니다. 투영이나 검색 없이 어느 픽셀이든 자기 자국을 바로 찾습니다.
- **읽는 쪽이 시간을 계산한다**: 상태를 갱신하지 않고 기록만 남깁니다.
- **풀 눌림과 입력을 같이 쓴다**: 탱크 사각형 목록과 루트 시그니처를 [풀숲](/posts/grass-field/)과 공유합니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 방식 | 월드를 덮는 맵 | 데칼 메시를 이어 붙이기 | 자국이 길어져도 그리는 양이 늘지 않는다. 데칼은 겹치면 두 번 어두워지고 개수 관리가 필요하다 |
| 풀 눌림 맵과 | 따로 (0.2 m) | 같이 (0.5 m) | 궤도 폭이 0.75 m라 0.5 m 칸이면 한두 칸뿐이라 계단이 보인다 |
| 사라지게 하기 | 찍은 시각 | 매 프레임 줄이기 | 탱크 둘레만 쓰면 된다 |
| 깊이감 | 노멀만 기울이기 | 지형 정점을 실제로 내리기 | 지형 정점이 1 m 간격이라 궤도 폭을 표현할 수 없다 |

## 이득과 손해

**이득**
- 매 프레임 쓰는 양이 탱크 수에만 비례하고, 자국의 길이나 개수와 무관합니다.
- 모든 탱크의 자국이 한 번의 텍스처 읽기로 그려집니다.

**손해**
- 자국이 하나도 없어도 약 75 MB를 씁니다. 진하기와 방향은 8비트로 충분하고 시각도 줄일 수 있어서, 32비트 포맷이면 절반이 됩니다.
- 해상도가 고정입니다. 아주 가까이서 보면 가장자리가 흐릿합니다.
- 맵이 넓어지면 메모리가 넓이에 비례합니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 처음 텍스처 내용 | 첫 프레임에 전체를 지우고, 찍기 전에 UAV 배리어 | 없음 |
| 탱크 두 대가 같은 칸을 씀 | 없음 (배리어 없이 진행) | 읽고 비교해서 쓰므로 순서에 따라 결과가 조금 다르다. 두 값이 비슷해서 그냥 둔다 |
| 16비트 float에 시각을 저장 | 없음 | 1,024초가 지나면 1초 단위, 2,048초부터는 2초 단위가 된다. 흐려짐이 60초라 티는 안 나지만, 65,504초를 넘으면 깨진다 |
| 시각도 이웃 칸과 섞인다 | 가장자리가 부드러워 잘 안 보인다 | 아무것도 안 찍힌 칸의 시각은 -1000이라, 자국 경계에서 섞인 시각이 실제보다 훨씬 오래된 값이 된다. 가장자리가 의도보다 좁아 보일 수 있다 |
| 빠른 탱크 | 차체가 9 m라 웬만하면 이어진다 | 한 프레임에 차체보다 멀리 가면 끊긴다 |

## 측정

이 기능만 따로 재지 않았습니다. 컬링과 풀 눌림, 연막 준비까지 묶은 Compute 구간이 0.22 ms이고 자국 찍기는 그 일부입니다. (2026-12-22, Debug 빌드, RTX 4070, 1920x1080, 탱크 2대)

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>데칼 대신 맵을 쓴 이유는 무엇인가요?</summary>

탱크는 계속 움직이므로 데칼이 끝없이 쌓입니다. 맵은 자국이 아무리 길어도 지형 픽셀마다 한 번 읽으면 끝입니다. 대신 땅처럼 위에서 내려다본 평면에만 쓸 수 있고, 벽이나 겹친 다리에는 데칼이 맞습니다.
</details>

<details markdown="1">
<summary>자국을 지우는 비용은 어떻게 없앴나요?</summary>

지우지 않습니다. 찍은 시각을 저장하고 픽셀 셰이더가 현재 시각과의 차이로 진하기를 계산합니다. 오래된 자국은 값이 남아 있어도 화면에서는 0이 됩니다.
</details>

<details markdown="1">
<summary>방향을 왜 뒤집어 저장했나요?</summary>

선형 필터가 이웃 칸의 방향을 평균 냅니다. 정반대 방향끼리 섞이면 0이 되어 무늬가 사라집니다. 궤도 무늬는 180도 돌려도 같으므로 한쪽 반원으로 모아 두었습니다. 이 방법에도 경계는 있습니다. x가 0 근처인 두 방향은 거의 같은데도 부호가 달라질 수 있습니다. 완전히 없애려면 각도를 두 배로 한 벡터를 저장하면 됩니다.
</details>
