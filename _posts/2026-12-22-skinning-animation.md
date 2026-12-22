---
title: "11. 스키닝 애니메이션 — FBX 굽기부터 GPU 스키닝, 부드러운 전환까지"
date: 2026-12-22 22:10:29 +0900
categories: [탱크 게임, 애니메이션과 물리]
tags: [dx12, skinning, animation, quaternion, crossfade, blend-space, assimp]
mermaid: true
image:
  path: /assets/img/posts/skinning/bones.jpg
  alt: 걷는 캐릭터 위에 뼈를 선으로 그린 화면
---

> **한 줄 요약**: FBX를 게임 밖에서 간단한 바이너리로 **굽고**, 게임은 뼈마다 위치 · 회전 · 크기를 보간하고 섞어 뼈 행렬 목록(팔레트)을 만듭니다. 정점 셰이더가 뼈 4개의 행렬을 가중 평균해 정점을 옮깁니다.
{: .prompt-info }

## 결과

속도에 따라 서기 · 걷기 · 달리기가 이어지는 모습입니다. (모두 사막 색을 넣기 전 화면)

<video src="/assets/img/posts/skinning/blend1d.mp4" controls muted loop playsinline preload="metadata" style="width:100%"></video>

키프레임 보간을 껐다 켠 비교입니다. 5배 느리게 재생하고, 약 7초부터 15초까지가 끈 구간입니다.

<video src="/assets/img/posts/skinning/interpolation.mp4" controls muted loop playsinline preload="metadata" style="width:100%"></video>

## 전체 흐름

```mermaid
flowchart TB
    subgraph BAKE["개발할 때 한 번 (SkinBaker)"]
        F["FBX"] --> K["Assimp 로 읽기<br/>가짜 노드 합치기"]
        K --> S[".skm 메시 + 뼈<br/>.anm 클립"]
    end
    subgraph CPU["매 프레임 (CPU)"]
        T["시간 진행"] --> P["포즈 구하기<br/>키 사이 Lerp · Slerp"]
        P --> B["섞기<br/>크로스페이드 · 1D 블렌드"]
        B --> G["부모부터 곱해 전역 행렬"]
        G --> M["팔레트 = Offset x 전역"]
    end
    subgraph GPU["GPU"]
        V["정점 셰이더<br/>행렬 4개 가중 평균"]
    end
    S --> T
    M --> V
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 파일 형식 | [SkinnedBinary.h L4–L36](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/SkinnedBinary.h#L4-L36) | 엔진과 도구가 같이 쓰는 헤더 |
| 클립 굽기 | [SkinBaker.cpp L616–L776](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Tools/SkinBaker/SkinBaker.cpp#L616-L776) | 가짜 노드 합치기, 루트 모션 제거 |
| 키 찾기 · 보간 | [AnimClip.cpp L5–L84](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/AnimClip.cpp#L5-L84) | 이분 탐색, Lerp, Slerp |
| 전환 시작 | [Animator.cpp L70–L96](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L70-L96) | 전환 중 재전환은 스냅샷 |
| 매 프레임 | [Animator.cpp L101–L131](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L101-L131) | 진행 → 계산 → 섞기 |
| 걷기 · 달리기 위상 | [Animator.cpp L148–L164](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L148-L164) | 두 클립의 주기를 섞기 |
| 팔레트 | [Animator.cpp L229–L250](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L229-L250) | 전역 행렬, Offset |
| 버퍼에 올리기 | [Character.cpp L236–L279](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Character.cpp#L236-L279), [FrameResource.cpp L144–L152](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResource.cpp#L144-L152) | 프레임마다 구간 할당 |
| 스키닝 | [Common.hlsl L114–L136](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L114-L136) | 행렬 가중 평균 |

## 1. 왜 굽나

게임이 실행 중에 FBX를 읽으면 Assimp가 게임에 들어가고 로딩이 느려집니다. 개발할 때 한 번 읽어 **게임이 바로 쓸 모양**으로 저장합니다.

- 뼈를 부모가 항상 앞에 오는 순서로 저장합니다. 전역 행렬을 재귀 없이 루프 한 번으로 구합니다.
- 정점은 GPU 버퍼에 그대로 복사할 수 있는 모양입니다.
- 클립에서 골반의 수평 이동을 지웁니다. 캐릭터의 이동은 게임 코드가 맡기 때문입니다.

굽기 단계의 이득은 아래 "겪은 문제"에서 드러났습니다. FBX의 까다로운 부분을 도구에서 해결하고 엔진 코드는 한 줄도 바꾸지 않았습니다.

## 2. 포즈를 행렬이 아니라 T · R · S로

뼈의 자세를 위치, 회전(쿼터니언), 크기로 따로 들고 있다가 마지막에만 행렬로 만듭니다.

행렬끼리 평균 내면 회전이 깨집니다. 0도와 180도 회전 행렬의 평균은 90도 회전이 아니라 납작하게 눌린 행렬입니다. 쿼터니언은 Slerp로 섞으면 두 자세 사이를 일정한 속도로 돕니다.

[Animator.cpp L221–L226](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L221-L226)

```cpp
for (size_t i = 0; i < Out.size(); ++i)
{
    XMStoreFloat3(&Out[i].vTranslation, XMVectorLerp(XMLoadFloat3(&A[i].vTranslation), XMLoadFloat3(&B[i].vTranslation), fWeightB));
    XMStoreFloat4(&Out[i].vRotation, XMQuaternionNormalize(XMQuaternionSlerp(XMLoadFloat4(&A[i].vRotation), XMLoadFloat4(&B[i].vRotation), fWeightB)));
    XMStoreFloat3(&Out[i].vScale, XMVectorLerp(XMLoadFloat3(&A[i].vScale), XMLoadFloat3(&B[i].vScale), fWeightB));
}
```

쿼터니언 q와 -q는 같은 회전입니다. 부호가 다른 둘을 그냥 섞으면 먼 길로 돕니다. DirectXMath의 Slerp가 짧은 쪽을 골라 주고, 굽는 도구도 이웃한 키의 부호를 맞춰 둡니다.

## 3. 팔레트: 정점을 뼈로 옮기는 행렬

[Animator.cpp L238–L248](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L238-L248)

```cpp
// 로컬 = S * R * T (DirectX 행 벡터 순서: 먼저 스케일, 회전, 마지막에 이동)
_matrix Local = XMMatrixAffineTransformation(XMLoadFloat3(&Pose.vScale), vZero,
    XMLoadFloat4(&Pose.vRotation), XMLoadFloat3(&Pose.vTranslation));

// 전역 = 로컬 * 부모 전역. 부모는 항상 앞 번호라 이미 계산되어 있다
_matrix Global = (Bones[i].iParent < 0) ? Local : Local * XMLoadFloat4x4(&m_Globals[Bones[i].iParent]);
XMStoreFloat4x4(&m_Globals[i], Global);

// 팔레트 = Offset * 전역: 정점(메시 공간) → 뼈 공간(Offset) → 지금 포즈의 모델 공간(전역)
// HLSL 은 기본 column_major 라 CPU 에서 전치해서 올린다 (상수 버퍼, 인스턴스 버퍼와 같은 규칙)
XMStoreFloat4x4(&m_Palette[i], XMMatrixTranspose(XMLoadFloat4x4(&Bones[i].Offset) * Global));
```

정점은 T 포즈의 모델 공간에 있습니다. `Offset`(역바인드 행렬)이 정점을 "뼈에서 본 위치"로 바꾸고, 전역 행렬이 지금 뼈가 있는 곳으로 옮깁니다.

확인하기 좋은 성질이 있습니다. T 포즈에서는 전역 행렬이 바인드 행렬과 같으므로 팔레트가 모두 단위 행렬이 됩니다. 단위 행렬이 아니면 행렬 순서나 전치가 틀린 것입니다.

정점 셰이더는 행렬 4개를 가중 평균한 뒤 위치 · 노멀 · 탄젠트에 한 번씩 곱합니다. 뼈마다 옮긴 위치를 평균 내는 것과 결과가 같으면서 곱셈이 적습니다.

## 4. 부드럽게 바꾸기

<video src="/assets/img/posts/skinning/crossfade.mp4" controls muted loop playsinline preload="metadata" style="width:100%"></video>

**크로스페이드**: 이전 모션과 새 모션을 0.2초 동안 함께 재생하며 섞습니다. 섞는 비율은 처음과 끝이 완만한 곡선입니다.

전환이 끝나기 전에 또 바뀌면 셋을 섞어야 합니다. 계속 쌓이면 끝이 없으니, **지금 화면의 포즈를 얼려** 거기서부터 새 모션으로 섞습니다. 항상 두 개만 섞고, 지금 보이는 자세에서 출발하니 튀지 않습니다.

**1D 블렌드**: 속도가 걷기와 달리기 사이면 두 클립을 비율대로 섞습니다. 클립 길이가 달라서 그냥 섞으면 한쪽은 왼발, 한쪽은 오른발이 나갈 때가 생겨 발이 꼬입니다.

[Animator.cpp L158–L163](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Animator.cpp#L158-L163)

```cpp
const _float fDuration = Get_ClipDuration(iClipA) * (1.f - fWeightB) + Get_ClipDuration(iClipB) * fWeightB;
if (fDuration <= 0.f)
    return;

m_fBlendPhase += fTimeDelta / fDuration;
m_fBlendPhase -= floorf(m_fBlendPhase);
```

두 클립이 0에서 1까지의 **위상**을 같이 씁니다. 위상 0.3이면 둘 다 한 걸음의 30% 지점입니다. 주기도 비율대로 섞어 걸음 속도가 자연스럽게 빨라집니다. 클립의 시작이 같은 발이어야 한다는 전제가 있습니다.

## 어떻게 가능했나

- **부모가 앞에 오는 순서**: 한 번의 루프로 전역 행렬이 끝납니다.
- **이름으로 연결**: 클립이 뼈 번호가 아니라 이름을 저장해서, 모델과 동작을 다른 파일로 받아도 붙습니다.
- **셰이더 변형**: 정점 셰이더의 앞부분만 다르고, 픽셀 셰이더와 조명 · 그림자 패스는 다른 물체와 같습니다. [GPU 주도](/posts/gpu-driven-rendering/) 그리기에도 같은 방식으로 제출합니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 스키닝 위치 | 정점 셰이더 | Compute로 미리 계산 | 단순하다. 대신 그림자 3장과 메인 패스에서 같은 계산을 네 번 한다 |
| 섞는 방식 | 행렬 가중 평균 | 듀얼 쿼터니언 | 가장 싸고 표준이다. 많이 비틀면 관절이 얇아진다 |
| 팔레트 저장 | 큰 버퍼 하나에 이어 붙이기 | 캐릭터마다 상수 버퍼 | 크기 제한이 없고 `ExtraIndex` 하나로 구간을 찾는다 |
| 재전환 | 포즈 얼리기 | 여러 모션을 모두 섞기, 관성 보간 | 메모리와 계산이 일정하다. 얼린 쪽이 멈춰 있어 전환이 길면 어색할 수 있다 |

## 이득과 손해

**이득**
- 게임이 Assimp 없이 파일을 읽어 바로 올립니다.
- 클립과 블렌드가 늘어도 팔레트를 만드는 부분은 그대로입니다.

**손해**
- 원본을 바꾸면 다시 구워야 합니다.
- 키를 압축하지 않습니다. 모든 뼈에 위치 · 회전 · 크기 키를 다 저장합니다. 사람 캐릭터는 대부분 회전만 변하므로 많이 줄일 수 있습니다.
- 캐릭터 수에 비례해 CPU 시간이 늘어납니다. 지금은 캐릭터가 한 명이라 재지 않았습니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 파일 형식이 바뀜 | 매직과 버전 검사, 정점 크기 `static_assert` | 없음 |
| 팔레트 버퍼 넘침 (8,192개) | 자리가 없으면 그 캐릭터를 안 그린다 | 조용히 사라져서 원인을 찾기 어렵다. 로그가 필요하다 |
| 팔다리가 경계 구를 벗어남 | T 포즈 구의 1.5배 | 어림값이다. 크게 뻗는 동작이 생기면 클립마다 구해야 한다 |
| 발이 땅에서 미끄러짐 | 걷기 1.5, 달리기 4.5 m/s에 맞춰 섞는다 | 손으로 맞춘 값이다. 발 IK가 없어 경사에서 발이 뜨거나 묻힌다 |
| 비균등 크기 | 없음 | 노멀을 위치와 같은 행렬로 옮긴다. 뼈 크기를 축마다 다르게 하면 노멀이 틀어진다 |

## 만들면서 겪은 문제

**처음 실행하니 T 포즈로 서서 팔꿈치만 흔들렸습니다.** 53개 채널 중 10개만 뼈에 연결된 상태였습니다.

FBX의 뼈에는 "먼저 이만큼 돌려 둔다"는 값(PreRotation)이 있습니다. Assimp는 이걸 표현하려고 뼈 하나를 `LeftArm_$AssimpFbx$_Rotation` 같은 가짜 노드 여럿으로 쪼갭니다. 애니메이션이 이 가짜 이름에 붙어 있으니 진짜 뼈 이름과 맞지 않았습니다. 이름이 안 쪼개진 팔꿈치 같은 뼈만 움직인 것입니다.

가짜 노드를 합쳐 준다는 옵션도 있었지만, 노드만 합치고 채널 이름은 가짜로 남겨 두었습니다. 그래서 가짜 노드를 그대로 읽은 뒤, 뼈마다 위쪽 가짜 노드들의 행렬을 키 시간마다 모두 곱해 하나의 트랙으로 합쳤습니다([SkinBaker.cpp L697–L729](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Tools/SkinBaker/SkinBaker.cpp#L697-L729)). 결과는 52개 트랙이 모두 연결됐습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>Offset 행렬은 왜 필요한가요?</summary>

정점은 모델 공간에 저장돼 있고, 뼈의 전역 행렬은 뼈 공간의 점을 모델 공간으로 옮깁니다. 바로 곱하면 공간이 맞지 않습니다. 정점을 먼저 T 포즈 때의 뼈 공간으로 되돌리는 것이 Offset입니다.
</details>

<details markdown="1">
<summary>회전을 왜 쿼터니언 Slerp로 섞나요?</summary>

행렬을 성분별로 평균 내면 축의 길이와 직각이 깨져 팔이 쪼그라듭니다. 오일러 각은 순서와 짐벌 락 문제가 있습니다. 쿼터니언은 값이 4개뿐이고, Slerp가 두 자세 사이를 가장 짧은 길로 일정한 속도로 돌려 줍니다. 키 간격이 촘촘하면 성분을 섞고 길이를 맞추는 Nlerp도 거의 같고 더 쌉니다.
</details>

<details markdown="1">
<summary>걷기와 달리기를 섞을 때 발이 왜 꼬이나요?</summary>

두 클립의 길이가 달라서 같은 초를 넣으면 걸음의 다른 지점이 나옵니다. 왼발이 앞인 자세와 오른발이 앞인 자세를 평균 내면 두 발이 가운데 모입니다. 시간을 초가 아니라 한 주기의 비율로 맞춰서 같은 지점끼리 섞습니다.
</details>

<details markdown="1">
<summary>캐릭터가 100명이면 무엇부터 고치겠나요?</summary>

먼저 잽니다. CPU에서는 포즈 계산이 캐릭터마다 독립이라 스레드로 나누기 쉽고, 먼 캐릭터는 갱신 횟수를 줄일 수 있습니다. GPU에서는 같은 정점을 패스마다 다시 스키닝하는 것이 낭비라, Compute로 한 번 계산해 버퍼에 저장하고 모든 패스가 읽게 하겠습니다.
</details>
