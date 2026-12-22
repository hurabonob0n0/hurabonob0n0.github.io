---
title: "0. 엔진 뼈대 — 프레임 리소스, 디스크립터 힙, 렌더 타깃, Compute, GPU 타이머"
date: 2026-12-22 20:30:00 +0900
categories: [탱크 게임, 엔진]
tags: [dx12, frame-resource, fence, descriptor-heap, compute, gpu-timer]
mermaid: true
---

> **한 줄 요약**: CPU가 GPU보다 몇 프레임 앞서 달리게 하는 **프레임 리소스 3벌**, 엔진 칸과 텍스처 칸을 나눈 **디스크립터 힙 하나**, 자기 상태를 기억하는 **렌더 타깃**, Compute 패스를 끼우는 **경로**, 패스별 시간을 재는 **GPU 타이머**. 이 시리즈의 다른 기능은 모두 이 다섯 가지 위에 올라갑니다.
{: .prompt-info }

## 결과

게임 옆에 뜨는 상태 콘솔입니다. GPU 타이머가 패스별 GPU 시간을 0.25초마다 평균 내서 보여 줍니다. 이 블로그의 측정값은 대부분 여기서 나옵니다.

```text
 프레임                       : 3.74 ms  (267 fps)
 [GPU ms] 전체 3.35 = 컴퓨트 0.22 | 그림자 1.09 | 씬 1.61 | 라이팅 0.11 | SSAO 0.08
          스카이·반투명 0.02 (연기 0.00 포함) | Hi-Z 0.04 | 후처리 0.17 (Bloom 0.14) | 썸네일·UI 0.00
```

## 전체 흐름

한 프레임 동안 CPU와 GPU가 프레임 리소스를 주고받는 순서입니다.

```mermaid
sequenceDiagram
    participant CPU
    participant GPU as GPU 큐
    Note over CPU: BeginFrame: 이번 차례는 프레임 리소스 i
    CPU->>CPU: i 에 적힌 펜스 값을 GPU가 아직 못 지났으면 기다림
    CPU->>CPU: Update · LateUpdate: i 의 업로드 버퍼에 이번 프레임 데이터를 씀
    CPU->>CPU: Render(): i 의 커맨드 할당자로 명령 기록
    CPU->>GPU: Present: ExecuteCommandLists + 화면 교체
    CPU->>GPU: Signal(N) 하고 i 에 N 을 적어 둠
    Note over CPU,GPU: CPU는 바로 i+1, i+2 로 넘어간다. GPU가 N 을 지나야 i 를 다시 쓴다
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 프레임 수 | [Engine_Defines.h L127](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Defines.h#L127) | `g_NumFrameResources = 3` |
| 프레임 리소스 안에 든 것 | [FrameResource.h L50–L83](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/FrameResource.h#L50-L83) | 커맨드 할당자, 펜스 값, 업로드 버퍼 15개, Compute가 쓰는 Default 힙 버퍼 3개 |
| 만들기 | [FrameResource.cpp L8–L58](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResource.cpp#L8-L58) | 버퍼 크기는 `MAX_*` 상수(최대치)로 |
| 칸 나눠 주기 | [FrameResource.cpp L82–L110](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResource.cpp#L82-L110) | `Alloc_*`: 앞에서부터 잘라 주고, 넘치면 -1 |
| 펜스 대기 | [FrameResourceMgr.cpp L40–L104](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResourceMgr.cpp#L40-L104) (핵심 L66–L74) | `BeginFrame` |
| 신호와 되감기 | [FrameResourceMgr.cpp L117–L124](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResourceMgr.cpp#L117-L124) | `SignalAndAdvance` |
| 전부 기다리기 | [FrameResourceMgr.cpp L136–L156](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResourceMgr.cpp#L136-L156) | `Flush_CommandQueue` (초기화, 정적 버퍼 다시 만들 때) |
| 프레임 순서 | [GameInstance.cpp L635–L661](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/GameInstance.cpp#L635-L661) | `Update` → `Late_Update` → `Draw` |
| 렌더 순서 | [Renderer.cpp L146–L362](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L146-L362) | `Render()` 한 함수에 패스 순서가 다 있다 |
| 제출 | [Graphic_Dev.cpp L412–L439](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Graphic_Dev.cpp#L412-L439) | `Present` |
| 힙 칸 표 | [Engine_Config.h L102–L152](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Config.h#L102-L152) | SRV 0~95 엔진 칸, RTV 엔진 9칸 |
| SRV 힙 만들기 | [TextureMgr.cpp L169–L185](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/TextureMgr.cpp#L169-L185) | 엔진 96칸 + 텍스처 500칸, 바인딩 |
| 칸 번호 → 핸들 | [TextureMgr.cpp L142–L166](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/TextureMgr.cpp#L142-L166) | 엔진 칸, 텍스처 칸 |
| 분홍 기본 텍스처 | [TextureMgr.cpp L27–L35](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/TextureMgr.cpp#L27-L35) | 텍스처 인덱스 0 |
| RTV·DSV 힙 | [Graphic_Dev.cpp L152–L172](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Graphic_Dev.cpp#L152-L172), [L308–L315](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Graphic_Dev.cpp#L308-L315) | 백버퍼 2 + 엔진 9 / 메인 깊이 1 + 캐스케이드 3 |
| 렌더 타깃 | [RenderTarget.h L6–L16](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/RenderTarget.h#L6-L16), [RenderTarget.cpp L32–L119](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RenderTarget.cpp#L32-L119) | 리소스 + RTV + SRV + 현재 상태 |
| 렌더 타깃 만들기 | [GameInstance.cpp L578–L625](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/GameInstance.cpp#L578-L625) | HDR, Bloom, G-Buffer 4장, 깊이 SRV |
| Compute 셰이더 | [Shader.cpp L13–L15](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Shader.cpp#L13-L15) | `cs_5_1` 런타임 컴파일 |
| Compute PSO | [PSO.cpp L289–L297](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/PSO.cpp#L289-L297), 등록 예 [GameInstance.cpp L441–L443](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/GameInstance.cpp#L441-L443) | 루트 시그니처 + CS 하나 |
| 루트 시그니처 예 | [RootSignature.cpp L533–L565](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RootSignature.cpp#L533-L565) | SSAO: CBV + SRV 테이블 3 + UAV 테이블 + 상수 8개 |
| Dispatch 예 | [Renderer_Ssao.cpp L54–L112](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Ssao.cpp#L54-L112) | Barrier → Dispatch 3번 |
| GPU 타이머 | [Renderer_Profile.cpp L14–L129](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Profile.cpp#L14-L129) | 쿼리 힙, Resolve, 읽기 |
| 타이머 호출 위치 | [Renderer.cpp L163–L166](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L163-L166), [L345](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L345) | 프레임 시작에 읽고, Present 전에 Resolve |

## 1. 프레임 리소스 3벌과 펜스

### 왜 필요한가

CPU는 매 프레임 GPU가 읽을 데이터를 씁니다. 카메라 행렬, 오브젝트마다의 월드 행렬, 점광원 목록, 뼈 행렬, 간접 그리기 인자 같은 것들입니다. 이 데이터를 담는 버퍼가 하나뿐이면, CPU는 GPU가 지난 프레임 데이터를 다 읽을 때까지 기다려야 합니다. CPU와 GPU가 번갈아 노는 셈입니다.

그래서 같은 버퍼 묶음을 세 벌 만들고 돌려 씁니다. CPU가 i번을 쓰는 동안 GPU는 i-1번이나 i-2번을 읽습니다. 묶음 하나가 [`CFrameResource`](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/FrameResource.h#L50-L83)이고, 안에는 커맨드 할당자, 그 묶음이 끝났는지 알려 줄 펜스 값, 업로드 버퍼 15개가 들어 있습니다.

### 기다리기와 신호

[FrameResourceMgr.cpp L42–L44, L66–L74](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResourceMgr.cpp#L66-L74)

```cpp
m_CurrentFrameIndex = (m_CurrentFrameIndex + 1) % m_NumFrames;
auto& frame = m_FrameResources[m_CurrentFrameIndex];
// ...
// GPU가 이 FrameResource를 아직 사용 중이면 기다림
if (m_MainFence->GetCompletedValue() < frame->Get_Fence_Value())
{
    m_MainFence->SetEventOnCompletion(frame->Get_Fence_Value(), m_FenceEvent);
    WaitForSingleObject(m_FenceEvent, INFINITE);
}
```

[FrameResourceMgr.cpp L117–L124](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResourceMgr.cpp#L117-L124)

```cpp
void CFrameResourceMgr::SignalAndAdvance()
{
    ++m_MainFenceValue;
    m_CommandQueue->Signal(m_MainFence, m_MainFenceValue);
    m_FrameResources[m_CurrentFrameIndex]->Set_Fence_Value(m_MainFenceValue);
    m_FrameResources[m_CurrentFrameIndex]->Reset_ObjectCBIndex();
    m_FrameResources[m_CurrentFrameIndex]->Reset_ObjectBufferIndex();
}
```

- `Signal(N)`은 큐에 "여기까지 끝나면 펜스를 N으로 올려라"라는 명령을 넣습니다. 그 묶음에 N을 적어 두고, 세 프레임 뒤 같은 묶음 차례가 오면 펜스가 N을 지났는지 봅니다.
- 이미 지났으면 기다리지 않고 바로 씁니다. GPU가 느릴 때만 CPU가 멈춥니다.
- `Present`(ExecuteCommandLists)가 `Render()` 끝([Renderer.cpp L357](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L357))에 있고 `SignalAndAdvance`는 그 뒤에 불립니다([GameInstance.cpp L654–L661](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/GameInstance.cpp#L654-L661)). 그래서 Signal은 이번 프레임 명령 뒤에 들어갑니다.

### 프레임마다 앞에서부터 잘라 쓰기

버퍼 안의 칸은 프레임마다 앞에서부터 잘라 줍니다. 하나씩 해제하는 기능은 없고, 묶음을 다시 쓸 때 사용량을 0으로 되돌립니다(위 `Reset_*`). 흔히 선형 할당자(bump allocator)라고 부르는 방식입니다.

[FrameResource.cpp L82–L90](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/FrameResource.cpp#L82-L90)

```cpp
_int CFrameResource::Alloc_Objects(_uint count)
{
    if (UsedObjectBufferIndex + count > MAX_OBJECT_DATA)
        return -1;

    const _int first = static_cast<_int>(UsedObjectBufferIndex);
    UsedObjectBufferIndex += count;
    return first;
}
```

## 2. 디스크립터 힙: 엔진 칸과 텍스처 칸

셰이더가 보는 CBV·SRV·UAV 힙은 한 번에 하나만 바인딩할 수 있습니다. 힙을 바꾸는 일은 비쌀 수 있어서, 텍스처와 엔진이 만든 렌더 타깃·UAV를 **힙 하나**에 넣고 구간을 나눴습니다.

| 칸 | 용도 |
| --- | --- |
| 0 | 그림자맵 (캐스케이드 배열) |
| 1 | HDR 씬 |
| 2 – 3 | 예전 Bloom 핑퐁 (F4로 비교용) |
| 4 – 8 | G-Buffer 4장 + 깊이 |
| 9 – 17 | 바퀴 자국, 연막 (SRV·UAV 짝) |
| 24 – 47 | Bloom 체인 6단계 × 4칸 |
| 48 – 51 | SSAO |
| 52 – 76 | Hi-Z 단계별 SRV·UAV + 전체 |
| 77 | 연막 앞·뒤 거리 |
| **96 – 595** | **텍스처 500장** (인덱스 0 = 분홍 기본 텍스처) |

[TextureMgr.cpp L142–L166](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/TextureMgr.cpp#L142-L166)

```cpp
CD3DX12_CPU_DESCRIPTOR_HANDLE CTextureMgr::Get_EngineSrvCpuHandle(_uint slot) const
{
    assert(slot < SRV_ENGINE_RESERVED);
    return CD3DX12_CPU_DESCRIPTOR_HANDLE(srvDescriptorHeap->GetCPUDescriptorHandleForHeapStart(),
        slot, CGameInstance::Get_Instance()->Get_CBVUAVSRVHeapSize());
}
// ...
CD3DX12_GPU_DESCRIPTOR_HANDLE CTextureMgr::Get_TextureGpuHandle(_uint texIndex) const
{
    assert(texIndex < MAX_TEXTURE_COUNT);
    return CD3DX12_GPU_DESCRIPTOR_HANDLE(srvDescriptorHeap->GetGPUDescriptorHandleForHeapStart(),
        SRV_ENGINE_RESERVED + texIndex, CGameInstance::Get_Instance()->Get_CBVUAVSRVHeapSize());
}
```

- 텍스처 테이블(DefaultRS slot 5)은 96번부터 500칸을 가리킵니다. 셰이더는 `gTextureMaps[재질의 텍스처 인덱스]`로 읽습니다.
- 텍스처 인덱스 0은 분홍색 4×4 텍스처입니다([L27–L35](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/TextureMgr.cpp#L27-L35)). 이름을 잘못 쓰거나 파일을 못 읽으면 0번을 돌려주므로, 문제가 크래시 대신 분홍색으로 화면에 바로 보입니다.
- RTV 힙도 같은 생각으로 "백버퍼 2칸 + 엔진 9칸"으로 나눴습니다([Graphic_Dev.cpp L152–L172](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Graphic_Dev.cpp#L152-L172)).

## 3. 상태를 기억하는 렌더 타깃

D3D12에서는 리소스 상태(렌더 타깃으로 쓰는 중, 셰이더가 읽는 중 등)를 앱이 직접 바꿔야 하고, 바꿀 때 **지금 상태(Before)**를 정확히 적어야 합니다. 틀리면 Debug Layer가 `#527 RESOURCE_BARRIER_BEFORE_AFTER_MISMATCH`를 냅니다. 실제로 그림자맵 Barrier를 빼 보는 실험에서 이 오류를 봤습니다.

그래서 `CRenderTarget`은 리소스, RTV, SRV와 함께 **현재 상태를 기억**합니다. 바꿀 상태만 넘기면 Before는 알아서 채웁니다.

[RenderTarget.cpp L93–L100](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RenderTarget.cpp#L93-L100)

```cpp
void CRenderTarget::Transition(ID3D12GraphicsCommandList* pCommandList, D3D12_RESOURCE_STATES after)
{
    if (m_State == after)
        return;

    pCommandList->ResourceBarrier(1, &CD3DX12_RESOURCE_BARRIER::Transition(m_Resource, m_State, after));
    m_State = after;
}
```

- 처음 상태는 "셰이더가 읽는 상태"로 만들고, 프레임마다 그릴 때만 `RENDER_TARGET`으로 바꿨다가 되돌린다는 흐름을 가정합니다([L56–L58](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RenderTarget.cpp#L56-L58)).
- 만들 때 넣은 클리어 색으로만 지웁니다. 다른 색으로 지우면 드라이버가 빠른 클리어를 못 씁니다.
- `Bind_as_Output`은 뷰포트를 그 렌더 타깃 크기로 맞춥니다([L108–L119](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RenderTarget.cpp#L108-L119)). 절반 해상도 RT에 화면 크기 뷰포트를 쓰면 일부만 그려집니다.
- HDR 씬, Bloom, G-Buffer 4장이 모두 이 클래스입니다([GameInstance.cpp L578–L625](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/GameInstance.cpp#L578-L625)).

## 4. Compute 경로

처음 엔진에는 그래픽 파이프라인밖에 없었습니다. GPU 컬링을 넣으면서 Compute 경로를 붙였고, 그 뒤 Bloom 체인, SSAO, Hi-Z, 풀 눌림 맵, 바퀴 자국, 연막이 모두 같은 경로를 씁니다.

1. 셰이더 종류에 `ST_CS`를 더해 진입점 `CS`, 프로필 `cs_5_1`로 컴파일합니다([Shader.cpp L13–L15](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Shader.cpp#L13-L15)).
2. Compute PSO는 루트 시그니처와 CS 하나뿐입니다([PSO.cpp L289–L297](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/PSO.cpp#L289-L297)).
3. 패스마다 루트 시그니처를 따로 둡니다. SSAO는 "패스 상수 CBV + 깊이·노멀·입력 SRV 테이블 + 출력 UAV 테이블 + 상수 8개"입니다([RootSignature.cpp L533–L565](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RootSignature.cpp#L533-L565)).
4. 기록은 "Barrier → 바인딩 → Dispatch"를 반복합니다. SSAO는 AO 계산, 가로 블러, 세로 블러를 텍스처 두 장으로 핑퐁합니다.

[Renderer_Ssao.cpp L65–L99](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Ssao.cpp#L65-L99) (일부)

```cpp
auto toState = [&](int i, D3D12_RESOURCE_STATES s)
{
    if (m_SsaoState[i] != s)
        barriers[n++] = CD3DX12_RESOURCE_BARRIER::Transition(m_SsaoTex[i], m_SsaoState[i], s);
    m_SsaoState[i] = s;
};
auto flush = [&]() { if (n > 0) m_CommandList->ResourceBarrier(n, barriers); n = 0; };
// ...
const UINT gx = (w + 7) / 8, gy = (h + 7) / 8;

// 1) AO 계산 → 0
toState(0, D3D12_RESOURCE_STATE_UNORDERED_ACCESS);
flush();
m_CommandList->SetPipelineState(m_GameInstance->GetPSO("SsaoPSO"));
m_CommandList->SetComputeRootDescriptorTable(4, uav(0));
m_CommandList->Dispatch(gx, gy, 1);

// 2) 가로 블러 0 → 1
toState(0, readState);
toState(1, D3D12_RESOURCE_STATE_UNORDERED_ACCESS);
flush();
// ...
```

- 스레드 그룹이 8×8이라 Dispatch 수는 `(w + 7) / 8`처럼 올림으로 계산합니다.
- Barrier를 바로 내지 않고 모았다가 한 번에 냅니다(`flush`). 여러 리소스가 한꺼번에 바뀔 때 GPU가 멈추는 횟수를 줄이려는 것입니다.
- 버퍼는 ExecuteCommandLists가 끝나면 상태가 저절로 `COMMON`으로 돌아갑니다(state decay). GPU 컬링 버퍼는 이 규칙을 이용해 매 프레임 `COMMON`에서 시작합니다([FrameResource.h L39–L40](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/FrameResource.h#L39-L40)). 텍스처는 이 규칙이 없어서 SSAO처럼 상태를 직접 기억합니다.

## 5. GPU 타이머

PIX를 켜지 않고도 패스별 GPU 시간을 보려고 만든 타이머입니다.

1. 타임스탬프 쿼리 힙을 `프레임 리소스 3 × 타이머 12 × 2(시작, 끝)` 칸으로 만듭니다.
2. 패스 앞뒤에서 `EndQuery(TIMESTAMP)`를 부릅니다. 그 지점까지 앞선 GPU 작업이 끝난 시각이 기록됩니다.
3. Present 직전에 이번 프레임 칸을 `READBACK` 버퍼로 옮깁니다(`ResolveQueryData`).
4. 세 프레임 뒤 같은 프레임 리소스 차례가 오면 펜스 대기를 이미 마친 뒤라, 그 칸을 Map해도 GPU를 기다리지 않습니다.

[Renderer_Profile.cpp L113–L129](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Profile.cpp#L113-L129)

```cpp
void CRenderer::Resolve_GpuTimers()
{
    if (m_TimestampHeap == nullptr)
        return;
    const UINT first = m_GpuTimerSlot * GT_END * 2;
    // 이번 프레임에 안 지나간 패스(Forward 의 라이팅 등)도 시작=끝으로 써 둔다. 한 번도 안 쓴 쿼리를 Resolve 하면 Debug Layer 오류
    for (int i = 0; i < GT_END; ++i)
    {
        if (m_GpuTimerUsed & (1u << i))
            continue;
        m_CommandList->EndQuery(m_TimestampHeap, D3D12_QUERY_TYPE_TIMESTAMP, first + i * 2);
        m_CommandList->EndQuery(m_TimestampHeap, D3D12_QUERY_TYPE_TIMESTAMP, first + i * 2 + 1);
    }
    m_CommandList->ResolveQueryData(m_TimestampHeap, D3D12_QUERY_TYPE_TIMESTAMP, first, GT_END * 2,
        m_TimestampReadback, static_cast<UINT64>(first) * sizeof(UINT64));
    m_GpuTimerPending[m_GpuTimerSlot] = true;
}
```

- 렌더 경로에 따라 이번 프레임에 안 지나간 패스가 있습니다(Forward에서는 라이팅 패스가 없음). 한 번도 안 쓴 쿼리를 Resolve하면 Debug Layer가 오류를 내므로, 그런 패스는 시작과 끝을 같은 시각으로 써 둡니다.
- 시간(ms) = (끝 − 시작) × 1000 / `GetTimestampFrequency()`입니다([L86–L92](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_Profile.cpp#L86-L92)).

## 어떻게 가능했나

- **펜스**는 GPU가 큐에서 어디까지 끝냈는지 알려 주는 숫자 하나입니다. 이 숫자를 프레임 리소스마다 적어 두면 "이 버퍼를 다시 써도 되는가"를 기다림 없이 물어볼 수 있습니다.
- **디스크립터**는 "이 리소스를 이런 형식으로 본다"는 작은 기록이고, 루트 시그니처의 테이블은 힙 안의 연속 구간을 가리킵니다. 그래서 힙의 칸 번호를 정해 두면 셰이더 레지스터와 바로 짝이 맞습니다.
- **리소스 상태**는 GPU 캐시와 압축을 맞추기 위한 약속입니다. D3D12는 이 약속을 앱에 맡기므로, 누가 상태를 기억할지만 정하면 됩니다.
- **타임스탬프**는 GPU 클럭 카운터 값입니다. 주파수로 나누면 시간이 됩니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 프레임 수 | 3벌 고정 | 2벌 | GPU가 한 프레임 늦어도 CPU가 안 멈춘다. 대신 메모리 3배, 입력 지연이 늘 수 있다 |
| 프레임 데이터 위치 | 업로드 힙을 GPU가 그대로 읽음 | 업로드 → Default 힙 복사 | 매 프레임 바뀌는 데이터는 복사하는 비용이 더 든다. 안 바뀌는 정적 오브젝트는 Default 힙으로 옮겼다(1번 글) |
| 디스크립터 칸 | `#define`으로 고정 칸 | 실행 중 할당기(빈 칸 목록), 프레임별 링 | 칸 번호가 문서·셰이더와 그대로 맞는다. 대신 기능이 늘 때마다 손으로 늘려야 했다(16 → 24 → 96) |
| 리소스 상태 | 객체가 각자 기억 (`CRenderTarget`, `m_SsaoState` …) | 렌더 그래프가 전체 상태를 추적 | 작고 바로 쓸 수 있다. 대신 기억하는 곳이 기능마다 흩어진다 |
| GPU 시간 | 타임스탬프, 3프레임 늦게 읽기 | PIX만 쓰기 / 매 프레임 바로 읽기 | 게임을 켠 채로 전/후 비교가 된다. 바로 읽으면 CPU가 GPU를 기다려서 측정이 프레임을 망친다 |
| 셰이더 컴파일 | fxc 런타임 컴파일 (SM 5.1) | dxc로 미리 컴파일 (SM 6.x) | 셰이더를 고치고 다시 실행만 하면 된다. 대신 웨이브 연산 같은 SM 6 기능을 못 쓰고 시작이 느리다 |

## 이득과 손해

**이득**
- CPU와 GPU가 겹쳐서 돕니다. 11월 측정에서 프레임 리소스 1벌 → 3벌로 프레임이 3.85 ms → 2.6 ms가 됐습니다(아래 측정).
- 새 기능을 붙이는 순서가 정해져 있습니다: `Engine_Config.h`에 칸을 정하고 → `CRenderTarget`이나 텍스처를 만들고 → Compute라면 "Barrier → Dispatch" 패턴을 따른다. Bloom 체인, SSAO, Hi-Z가 모두 이렇게 붙었습니다.
- 패스별 GPU 시간을 게임 안에서 바로 봅니다.

**손해**
- 업로드 버퍼는 최대치로 잡혀 있고 세 벌입니다. 오브젝트 데이터(65,536개 × 112 B = 7.3 MB)와 컬링 입력(65,536개 × 4패스 × 32 B = 8.4 MB)만 해도 한 벌에 약 15.7 MB, 세 벌이면 약 47 MB입니다.
- CPU가 GPU보다 앞서 달리는 만큼 입력이 화면에 늦게 나타날 수 있습니다.
- 디스크립터 칸이 겹쳐도 컴파일러가 잡지 못합니다. `assert`는 범위만 봅니다.
- 리소스 상태를 기억하는 코드가 기능마다 따로 있습니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 버퍼 한도를 넘음 | `Alloc_*`가 -1을 돌려주고 부르는 쪽이 건너뜀 | 넘치면 그 프레임에 일부가 안 그려진다. 실제로 간접 인자 1,024개를 넘겨서 우클릭 조준 화면에서 지형이 사라진 적이 있다. 한도를 16,384로 올려 해결했고, 한도가 저절로 늘지는 않는다 |
| GPU가 읽는 중인 버퍼를 덮어씀 | `BeginFrame`의 펜스 대기 | 프레임 리소스 밖의 버퍼(정적 오브젝트 버퍼 등)를 바꿀 때는 `Flush_CommandQueue`로 GPU를 통째로 기다린다. 그 프레임은 멈춘다 |
| 상수 버퍼 256 B 정렬 | `CalcConstantBufferByteSize`로 맞춤 | 새 상수 버퍼를 맞추지 않고 쓰면 실행 중에 Debug Layer가 잡는다 (실제로 겪음) |
| 디스크립터 칸 겹침 | 칸 표를 `Engine_Config.h` 한곳에 둠, 범위 `assert` | 겹침 자체는 못 잡는다 |
| Barrier Before 불일치 | `CRenderTarget`이 상태를 기억 | 커맨드 리스트 하나에 순서대로 기록한다는 전제다. 여러 스레드에서 기록하면 기억한 상태가 틀어진다 |
| 측정값 | 안 지난 패스도 시작=끝으로 기록 | 결과가 3프레임 늦고, 처음 몇 프레임은 값이 없다. 큐가 하나라 패스 합이 전체와 거의 맞지만(3.34 대 3.35 ms), async compute를 쓰면 겹친 시간을 이 방식으로 나눌 수 없다 |
| 장치 제거 (TDR) | 없음 | `DXGI_ERROR_DEVICE_REMOVED` 처리가 없어서 드라이버가 GPU를 재시작하면 게임도 끝난다 |

## 측정

**프레임 리소스 3벌 대 1벌** (2026-11, Debug 빌드 + Debug Layer, 창 모드 tearing 허용, 지금보다 단순한 장면)

| 프레임 리소스 | fps | 프레임 | 펜스 대기 | 해석 |
| --- | --- | --- | --- | --- |
| 3벌 | 약 385 | 2.6 ms | 0 ms | 기다림 없음, CPU가 병목 |
| 1벌 | 약 260 | 3.85 ms | 약 1.0 ms | GPU가 일하는 동안 CPU가 기다림 = CPU + GPU가 직렬 |

**지금 프레임의 GPU 시간**은 [시리즈 소개 글](/posts/series-intro/)의 표에 있습니다. 위 콘솔 값에서 패스 합은 3.34 ms, 전체 타이머는 3.35 ms입니다.

## 만들면서 겪은 문제

자세한 내용은 [문제 해결 사례 문서](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/docs/07_troubleshooting.md)에 있습니다.

- **COM 누수 656개 → 0개**: 나무 150그루가 복제한 바인딩 객체를 해제하지 않아서, 그 객체가 잡고 있던 `FrameResourceMgr`가 한 번도 해제되지 않았습니다. 펜스, 할당자, 상수 버퍼가 줄줄이 남았습니다.
- **우연히 맞던 256 B 정렬**: 패스 상수 구조체에 float 하나를 더하자 실행이 멈췄습니다. 크기를 직접 곱하던 코드가 256 B 배수일 때만 맞고 있었습니다.
- **Barrier Before 불일치(#527)**: 위 3번의 `CRenderTarget`이 상태를 기억하게 된 이유입니다.
- **간접 인자 한도 넘침**: 위 표의 첫 줄입니다.
- **렌더러 3,286줄 한 파일 → 11개 파일**(이번 정리, 커밋 [`e8c7ad2`](https://github.com/hurabonob0n0/250531/commit/e8c7ad2)): 디버그 키 상태 22개가 파일 전역 `static`이라 그냥은 나눌 수 없었습니다. 프로젝트가 C++14라 `inline` 변수도 못 써서, `namespace RendererState`에 `extern`으로 선언하고 정의는 한 파일에 두었습니다. 한 파일에서만 쓰는 상태는 그 파일의 `static`으로 남겼습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>프레임 리소스를 왜 3개 두었나요? 1개면 무엇이 달라지나요?</summary>

1개면 CPU가 다음 프레임 데이터를 쓰기 전에 GPU가 지난 프레임을 다 읽을 때까지 기다려야 해서 CPU와 GPU가 직렬로 돕니다. 측정해 보니 1개일 때 펜스 대기가 매 프레임 약 1 ms였고, 3개로 바꾸자 대기가 0이 되면서 프레임이 3.85 ms → 2.6 ms로 줄었습니다. 대가는 업로드 버퍼 메모리 3배와 입력 지연입니다.
</details>

<details markdown="1">
<summary>펜스 값은 언제 올리고 언제 기다리나요?</summary>

프레임 명령을 제출(Present)한 뒤 `Signal(N)`으로 올리고, 그 프레임 리소스에 N을 적어 둡니다. 세 프레임 뒤 같은 프레임 리소스를 다시 쓰기 직전(`BeginFrame`)에 `GetCompletedValue()`가 N보다 작을 때만 이벤트로 기다립니다.
</details>

<details markdown="1">
<summary>셰이더가 보는 디스크립터 힙을 하나로 합친 이유는요?</summary>

CBV·SRV·UAV 힙은 한 번에 하나만 바인딩할 수 있고, 힙을 바꾸는 것이 하드웨어에 따라 비쌀 수 있습니다. 그래서 엔진이 만드는 렌더 타깃·UAV(0~95)와 텍스처(96~)를 한 힙에 두고 구간만 나눴습니다. 칸 번호를 상수로 정해 두어서 셰이더 레지스터와 짝을 맞추기 쉽습니다.
</details>

<details markdown="1">
<summary>리소스 상태 전환을 틀리면 어떻게 되고, 어떻게 막았나요?</summary>

Before 상태를 틀리게 적으면 Debug Layer가 `#527 BEFORE_AFTER_MISMATCH`를 내고, Debug Layer가 없으면 캐시가 안 맞아 깨진 값을 읽을 수 있습니다. `CRenderTarget`이 현재 상태를 기억하고 After만 받아서 Before를 채우게 했습니다. 다만 커맨드 리스트 하나에 순서대로 기록할 때만 맞는 방식입니다.
</details>

<details markdown="1">
<summary>GPU 타이머 결과가 왜 3프레임 늦나요? 바로 읽으면 안 되나요?</summary>

바로 읽으려면 그 프레임이 GPU에서 끝날 때까지 CPU가 기다려야 합니다. 그러면 CPU와 GPU가 직렬이 되어 재려는 프레임 자체가 느려집니다. 결과를 프레임 리소스 칸에 남겨 두고, 그 칸을 다시 쓸 차례(펜스 대기를 이미 마친 뒤)에 읽으면 기다림 없이 읽을 수 있습니다.
</details>

<details markdown="1">
<summary>업로드 힙에 둔 데이터를 GPU가 직접 읽으면 무엇이 손해인가요?</summary>

업로드 힙은 보통 시스템 메모리에 있어서 GPU가 읽을 때마다 PCIe를 건너옵니다. 매 프레임 새로 쓰는 데이터는 한 번 읽고 버리니 괜찮지만, 매 프레임 같은 데이터를 여러 번 읽으면 손해입니다. 그래서 안 바뀌는 정적 오브젝트 95만 개는 Default 힙(GPU 메모리)으로 한 번만 옮겨 두었습니다. 다음 글에서 다룹니다.
</details>
