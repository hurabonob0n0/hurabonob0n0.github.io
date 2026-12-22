---
title: "2. Hi-Z 가림 컬링 — 지난 프레임의 깊이로 가려진 것 빼기"
date: 2026-12-22 21:53:39 +0900
categories: [탱크 게임, GPU 주도 렌더링]
tags: [dx12, gpu-driven, hi-z, occlusion-culling, compute]
mermaid: true
image:
  path: /assets/img/posts/hiz/off_on.jpg
  alt: 왼쪽은 Hi-Z 끔, 오른쪽은 켬. 언덕 너머에 가려진 풀이 빠져 있다
---

> **한 줄 요약**: 카메라 안에 들어와도 언덕 뒤에 완전히 가려진 물체는 그릴 필요가 없습니다. **지난 프레임의 깊이**를 반씩 줄이며 가장 먼 값만 남긴 피라미드(Hi-Z)를 만들고, 컬링 셰이더가 물체마다 텍셀 4개만 읽어 가려졌는지 판단합니다.
{: .prompt-info }

[앞 글](/posts/gpu-driven-rendering/)의 컬링 셰이더에 검사를 하나 더 붙인 것입니다.

## 결과

탱크 앞 언덕이 먼 곳을 가리는 낮은 카메라에서, 절두체를 통과한 정적 인스턴스 9,528개 중 **3,931개(41%)** 를 더 뺐습니다. 장면을 그리는 GPU 시간은 0.55 ms에서 0.46 ms가 됐습니다.

![가림 컬링 비교](/assets/img/posts/hiz/off_on.jpg)

이 그림은 컬링 카메라를 고정하고 다른 곳에서 본 화면입니다. 원래 카메라에서는 두 경우가 같은 화면이고, 밖에서 봐야 언덕 뒤의 풀이 빠진 것이 보입니다.

![측정한 장면](/assets/img/posts/hiz/scene.jpg)
_측정한 장면. 탱크가 선 언덕이 뒤쪽 풀밭을 가립니다. (이 글의 화면은 모두 사막 색을 넣기 전입니다)_

## 전체 흐름

```mermaid
flowchart LR
    subgraph N["프레임 N"]
        direction TB
        A["장면 그리기"] --> B["메인 깊이"]
        B --> C["HiZ.hlsl<br/>2x2 의 최댓값으로 반씩<br/>960x540 → … → 1x1"]
        C --> V["이때의 ViewProj 저장"]
    end
    subgraph N1["프레임 N + 1"]
        direction TB
        D["절두체 검사"] --> E["가림 검사<br/>저장한 ViewProj 로 투영<br/>텍셀 4개와 비교"]
        E --> F["보이는 것만<br/>ExecuteIndirect"]
    end
    N --> N1
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 피라미드 텍스처 | [Renderer_HiZ.cpp L8–L64](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_HiZ.cpp#L8-L64) | 크기 정하기, 단계마다 SRV · UAV |
| 피라미드 만들기 | [Renderer_HiZ.cpp L68–L117](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_HiZ.cpp#L68-L117) | 단계마다 Dispatch, ViewProj 저장 |
| 한 단계 줄이기 | [HiZ.hlsl L15–L27](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/HiZ.hlsl#L15-L27) | 2x2의 최댓값 |
| 가림 검사 | [Cull.hlsl L62–L95](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L62-L95) | 투영 → 단계 고르기 → 비교 |
| 검사를 부르는 곳 | [Cull.hlsl L128–L148](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L128-L148) | 절두체를 통과한 것만 검사 |
| 상수 넘기기 | [Renderer_GpuDriven.cpp L555–L566](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L555-L566) | 메인 패스에만 켠다 |
| 루트 시그니처 | [RootSignature.cpp L277–L286](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RootSignature.cpp#L277-L286) | `CullRS`, 63 DWORD |
| 통계 | [Cull.hlsl L150–L156](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L150-L156), [Renderer_HiZ.cpp L120–L134](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_HiZ.cpp#L120-L134) | 그룹마다 모아 세고 3프레임 뒤 읽기 |
| 프레임 안의 위치 | [Renderer.cpp L235–L238](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L235-L238) | 장면을 다 그린 뒤 |

## 1. 피라미드: 왜 최댓값인가

깊이 버퍼를 절반씩 줄여 갑니다. 줄일 때 평균이 아니라 2x2 중 **가장 먼 깊이(max)** 를 남깁니다.

[HiZ.hlsl L20–L26](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/HiZ.hlsl#L20-L26)

```hlsl
const uint2 s = id.xy * 2;
const uint2 last = gSrcSize - 1;
const float a = gSrc[min(s, last)];
const float b = gSrc[min(s + uint2(1, 0), last)];
const float c = gSrc[min(s + uint2(0, 1), last)];
const float d = gSrc[min(s + uint2(1, 1), last)];
gDst[id.xy] = max(max(a, b), max(c, d));
```

"가려졌다"고 말하려면 그 영역의 **모든** 픽셀이 물체보다 앞에 있어야 합니다. 가장 먼 픽셀보다도 물체가 뒤에 있으면 나머지 픽셀보다는 당연히 뒤입니다. 그래서 가장 먼 값 하나만 알면 됩니다. 평균을 쓰면 구멍 하나로 보이는 물체를 가려졌다고 잘못 판단합니다.

단계마다 앞 단계를 읽으므로, 쓰는 단계 하나만 UAV로 바꿨다가 읽기 상태로 되돌립니다. 이 전환 배리어가 "앞 단계를 다 썼다"는 동기화도 겸합니다.

[Renderer_HiZ.cpp L95–L109](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_HiZ.cpp#L95-L109)

```cpp
for (UINT i = 0; i < m_HiZMips; ++i)
{
    const UINT dstW = (srcW + 1) / 2, dstH = (srcH + 1) / 2;
    m_CommandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_HiZ, read, D3D12_RESOURCE_STATE_UNORDERED_ACCESS, i));
    const UINT c[4] = { srcW, srcH, dstW, dstH };
    m_CommandList->SetComputeRoot32BitConstants(0, 4, c, 0);
    m_CommandList->SetComputeRootDescriptorTable(1, src);
    m_CommandList->SetComputeRootDescriptorTable(2, src);
    m_CommandList->SetComputeRootDescriptorTable(3, m_GameInstance->Get_EngineSrvGpuHandle(SRV_SLOT_HIZ + i * 2 + 1));
    m_CommandList->Dispatch((dstW + 7) / 8, (dstH + 7) / 8, 1);
    m_CommandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_HiZ, D3D12_RESOURCE_STATE_UNORDERED_ACCESS, read, i));
    src = m_GameInstance->Get_EngineSrvGpuHandle(SRV_SLOT_HIZ + i * 2);
    srcW = dstW;
    srcH = dstH;
}
```

## 2. 검사: 어떤 물체든 텍셀 4개

경계 구를 감싸는 상자의 꼭짓점 8개를 화면에 투영해 두 가지를 얻습니다. 화면에서 덮는 사각형과, 가장 가까운 깊이입니다. 그다음 그 사각형이 **2x2 텍셀 안에 들어오는 단계**를 찾습니다.

[Cull.hlsl L82–L94](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L82-L94)

```hlsl
const int2 p0 = int2(minPx);
const int2 p1 = int2(maxPx);
uint level = 0;
[loop]
while (level + 1 < gHiZMips && any(((p1 >> (level + 1)) - (p0 >> (level + 1))) > 1))
    ++level;
const int2 t0 = p0 >> (level + 1);
const int2 t1 = p1 >> (level + 1);
if (any((t1 - t0) > 1))
    return false;       // 맨 위 단계에서도 2x2 를 넘으면(단계 수를 HIZ_MAX_MIPS 로 자른 큰 화면) 판단 안 함
const float farthest = max(max(gHiZ.Load(int3(t0, level)), gHiZ.Load(int3(t1.x, t0.y, level))),
                           max(gHiZ.Load(int3(t0.x, t1.y, level)), gHiZ.Load(int3(t1, level))));
return minZ > farthest;
```

- 픽셀 x를 덮는 단계 l의 텍셀은 `x >> (l + 1)`입니다. 단계 0이 이미 화면의 절반이라 1을 더합니다.
- 폭이 100픽셀인 물체라면 64픽셀짜리 텍셀(단계 5)로 두 칸 안에 들어오는지 보고, 세 칸에 걸치면 128픽셀짜리(단계 6)로 올라갑니다. 큰 물체든 작은 물체든 읽는 횟수는 4번으로 같습니다.
- 물체의 **가장 가까운** 깊이가 4칸의 **가장 먼** 깊이보다 멀 때만 가려진 것입니다. 양쪽 모두 틀리더라도 "보임" 쪽으로 틀리게 잡았습니다.

판단할 수 없으면 그립니다. 상자가 카메라 뒤나 근평면에 걸칠 때, 지난 프레임 화면 밖으로 나갈 때가 그렇습니다([Cull.hlsl L71–L80](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L71-L80)). 화면 밖의 깊이는 알 수 없기 때문입니다.

## 3. 왜 지난 프레임의 깊이인가

이번 프레임에 무엇이 가려지는지 알려면 이번 프레임의 깊이가 필요한데, 그 깊이는 그린 다음에야 나옵니다. 화면은 한 프레임 사이에 조금만 바뀌므로 지난 프레임의 깊이를 씁니다.

이때 **깊이를 만든 카메라의 ViewProj도 같이 저장**합니다. 이번 카메라로 투영해서 지난 깊이와 비교하면 서로 다른 화면을 비교하는 셈입니다. 그래서 물체를 "지난 프레임의 화면에 놓았다면 어디였을까"로 투영합니다.

메인 패스에만 씁니다. 그림자 패스는 해에서 본 화면이라 카메라 깊이로 판단할 수 없습니다. 언덕 뒤에 숨은 나무도 그림자는 화면 안으로 드리울 수 있습니다.

## 어떻게 가능했나

- **보수적인 요약값**: 넓은 영역을 "가장 먼 깊이" 하나로 줄여도 판단이 틀리는 방향이 정해져 있습니다. 그릴 것을 빼는 일 없이 정보만 줄입니다.
- **컬링이 이미 GPU에 있었다**: 깊이도 GPU에 있고 결과를 쓰는 인자 버퍼도 GPU에 있습니다. CPU로 가져올 것이 없어서 셰이더에 함수 하나를 더하는 것으로 끝났습니다.
- **프레임 사이의 비슷함**: 가림막은 한 프레임 사이에 거의 움직이지 않습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 깊이의 출처 | 지난 프레임 깊이 | 2단계 컬링(이번 프레임 깊이로 재검사) | 패스가 하나로 끝난다. 대신 한 프레임 늦을 수 있다 |
| 같은 목적의 다른 방법 | Hi-Z | 하드웨어 오클루전 쿼리 | 쿼리는 물체마다 상자를 그려야 하고, 47만 개에는 맞지 않는다 |
| | | CPU 소프트웨어 래스터 | 가림막 메시를 따로 만들어야 하고, 보이는 목록이 CPU에 생긴다 |
| 검사 모양 | 구를 감싸는 상자 8꼭짓점 | 구의 정확한 투영 | 계산이 단순하다. 대신 사각형이 조금 커서 덜 뺀다 |
| 텍스처 크기 | 2의 거듭제곱(1024²)에 논리 크기만 사용 | 화면 절반 크기 그대로 | 아래 "겪은 문제" 참고 |

## 이득과 손해

**이득**
- 가림막이 있는 장면에서 정적 인스턴스의 41%를 더 뺍니다.
- 피라미드를 만드는 비용이 측정 장면에서 0.02 ms였습니다. 컬링 구간은 0.14 ms에서 0.14~0.15 ms로 거의 그대로였습니다.

**손해**
- 탁 트인 곳에서는 얻는 것이 없습니다. 기본 카메라에서는 11,575개 중 29개만 가려졌고, 장면 시간은 켜나 끄나 0.62 ms였습니다.
- 이득도 이 장면에서는 0.09 ms로 작습니다. 가려진 것이 대부분 싼 풀이기 때문입니다. 언덕 뒤에 비싼 것이 많아야 값어치를 합니다.
- 한 프레임 늦은 정보라는 약점이 생깁니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 한 프레임 늦음 | 판단할 수 없는 경우는 모두 그린다 | 가림막이 비키는 순간 그 뒤의 물체가 한 프레임 비어 보일 수 있다. 정석은 2단계 컬링이다. 지난 프레임 깊이로 1차를 그리고, 그 깊이로 피라미드를 다시 만들어 1차에서 빠진 것만 재검사한다 |
| 첫 프레임 · 화면 크기 변경 | `m_HiZValid`가 거짓이면 검사를 쉰다 | 없음 |
| 움직이는 물체 | 없음 | 지난 프레임 깊이에 이번 프레임 위치를 대 본다. 빠른 물체는 같은 지연을 겪는다 |
| 큰 경계 구 | 2x2를 넘으면 판단하지 않는다 | 지형 조각처럼 큰 물체는 사각형이 화면을 많이 덮어 거의 빠지지 않는다 |
| 원자 연산이 한 주소에 몰림 | 통계는 스레드 그룹(64개)마다 모아 두 번만 더한다 | 인자의 `InstanceCount`는 여전히 보이는 것마다 한 번씩 더한다 |

## 측정

| | 절두체 통과(정적) | 그중 가려짐 | 장면 GPU |
| --- | --- | --- | --- |
| 낮은 카메라, 끔 | 9,525 | - | 0.55 ms |
| 낮은 카메라, 켬 | 9,528 | 3,931 (41%) | 0.46 ms |
| 탁 트인 기본 카메라 | 11,575 | 29 (0.3%) | 0.62 ms (켬 · 끔 같음) |

측정 조건: Debug 빌드, 1920x1080, Deferred, 풀 덤불 289,279개, 나무 150그루. 엔진 GPU 타이머의 0.25초 평균입니다. 풀을 47만 개로 늘린 뒤에는 피라미드 비용이 0.02~0.12 ms 사이로 나왔는데, 왜 흔들리는지는 아직 확인하지 않았습니다.

## 만들면서 겪은 문제

- **밉 11단계를 만들 수 없음**: 960 → 480 → … → 1까지 올림으로 줄이면 11단계인데, D3D12는 밉 크기를 내림으로 셉니다. 너비 960이면 10단계까지라 Debug Layer가 #722 오류를 냈습니다. 실제 텍스처를 1024²로 만들고 필요한 만큼만 쓰도록 했습니다. 2의 거듭제곱은 올림과 내림이 같아서 단계마다 논리 크기가 항상 들어갑니다([Renderer_HiZ.cpp L15–L25](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_HiZ.cpp#L15-L25)).
- **루트 시그니처 한도 초과**: Hi-Z 상수 24개를 더하니 67 DWORD로 한도 64를 넘었습니다. 켬/끔 플래그 두 개를 비트로 합치고 패딩을 없애 63으로 줄였습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>왜 깊이의 최댓값을 남기나요?</summary>

가려졌다고 하려면 그 영역 전체가 물체보다 앞에 있어야 합니다. 가장 먼 픽셀과 비교해서 물체가 더 멀면 나머지 픽셀보다도 멀기 때문에, 최댓값 하나로 안전하게 판단할 수 있습니다. Reverse-Z를 쓰면 먼 쪽이 0이므로 최솟값을 남겨야 합니다.
</details>

<details markdown="1">
<summary>왜 2x2 텍셀에 들어오는 단계를 고르나요?</summary>

텍셀 크기가 사각형 폭 이상이어도 경계에 걸치면 두 칸을 차지합니다. 한 칸에 들어오는 단계를 찾으려면 훨씬 거친 단계까지 올라가야 하고, 거칠수록 가장 먼 값이 커져 덜 뺍니다. 더 자세한 단계를 쓰면 읽을 칸이 늘어납니다. 4번 읽기는 그 사이의 타협입니다.
</details>

<details markdown="1">
<summary>카메라를 빠르게 돌리면 어떤 일이 생기나요?</summary>

지난 프레임 화면 밖에 있던 물체는 투영이 화면을 벗어나 "보임"으로 처리되므로 괜찮습니다. 문제는 화면 안에서 가림막에 가려져 있다가 이번에 드러나는 물체입니다. 지난 깊이로는 가려진 것으로 나와 한 프레임 늦게 나타납니다. 2단계 컬링으로 해결합니다.
</details>

<details markdown="1">
<summary>그림자 패스에는 왜 쓰지 않나요?</summary>

피라미드는 카메라에서 본 깊이입니다. 카메라에 안 보이는 물체도 화면 안에 그림자를 드리울 수 있어서, 이걸로 빼면 그림자가 사라집니다. 그림자에도 쓰려면 해에서 본 깊이로 피라미드를 캐스케이드마다 따로 만들어야 합니다.
</details>
