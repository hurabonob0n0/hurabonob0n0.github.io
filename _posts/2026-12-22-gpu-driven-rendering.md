---
title: "1. GPU 주도 렌더링 — 오브젝트 버퍼, ExecuteIndirect, Compute 컬링, 정적 오브젝트 상주"
date: 2026-12-22 20:46:58 +0900
categories: [탱크 게임, GPU 주도 렌더링]
tags: [dx12, gpu-driven, executeindirect, compute, culling, instancing]
mermaid: true
image:
  path: /assets/img/posts/gpu-driven/culling_frozen.jpg
  alt: 컬링 카메라를 고정하고 밖에서 본 화면. 초록 구는 그려진 것, 빨간 구는 잘린 것
---

> **한 줄 요약**: 오브젝트가 직접 Draw를 부르는 대신 "이 메시를 이 데이터로 그려 달라"고 **제출**만 합니다. 렌더러가 같은 메시끼리 묶어 간접 인자를 만들고, **Compute Shader가 보이는 것만 세어** 넣고, 패스마다 **ExecuteIndirect** 몇 번으로 그립니다. 움직이지 않는 것은 아예 GPU에 올려 두어서 매 프레임 제출도 하지 않습니다.
{: .prompt-info }

## 결과

나무 15,000그루를 심은 장면입니다. 처음에는 한 프레임에 130.6 ms(약 8 fps)가 걸렸고, GPU 주도로 바꾸자 28.3 ms가 됐습니다. 정적 오브젝트를 GPU에 상주시킨 뒤에는 CPU 작업이 27.3 ms에서 2.6 ms로 줄었습니다.

![나무 15,000그루](/assets/img/posts/gpu-driven/trees_15000.jpg)
_나무 15,000그루. 정적 상주를 넣기 전 빌드의 화면입니다._

맨 위 그림은 컬링에 쓰는 카메라만 고정하고(노란 선이 그 절두체) 다른 곳에서 본 화면입니다. 초록 구는 GPU가 그리기로 한 것, 빨간 구는 뺀 것입니다. 오른쪽 뒤의 땅이 비어 있는 것은 그 지형 조각이 잘렸기 때문입니다.

## 전체 흐름

```mermaid
flowchart TB
    subgraph CPU["CPU"]
        direction TB
        A["동적: 탱크 · 지형 · 캐릭터<br/>매 프레임 Submit_Draw"] --> B["Build_IndirectDraws<br/>정렬 → 묶기"]
        S["정적: 나무 · 풀<br/>로딩 때 한 번 Submit_Static"] --> T["Build_StaticDraws<br/>정렬 → 묶기 (바뀔 때만)"]
    end
    subgraph GPU["GPU"]
        direction TB
        C["인자 템플릿 복사<br/>InstanceCount = 0"] --> D["Cull.hlsl<br/>보이면 InstanceCount + 1<br/>visible 목록에 번호 쓰기"]
        D --> E["그림자 3패스<br/>ExecuteIndirect"] --> F["메인 패스<br/>ExecuteIndirect"]
    end
    B --> C
    T --> C
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 오브젝트 데이터 | [Engine_Struct.h L42–L60](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Struct.h#L42-L60) | `ObjectData` 112 B |
| 간접 인자 | [Engine_Struct.h L166–L177](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Struct.h#L166-L177) | `IndirectDrawArgs` 56 B |
| 컬링 입력 | [Engine_Struct.h L73–L83](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Struct.h#L73-L83) | `CullInstance` 32 B |
| 버퍼 한도 | [Engine_Config.h L222–L247](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Config.h#L222-L247) | `MAX_*`, 정적 구역의 시작 칸 |
| 셰이더가 읽는 길 | [Common.hlsl L69–L87](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L69-L87) | `LoadObjectData` |
| 루트 시그니처 (그리기) | [RootSignature.cpp L124–L138](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RootSignature.cpp#L124-L138) | slot 12 ~ 15 |
| 루트 시그니처 (컬링) | [RootSignature.cpp L277–L309](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/RootSignature.cpp#L277-L309) | `CullRS`, 63 DWORD |
| 커맨드 시그니처 | [Renderer_GpuDriven.cpp L19–L47](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L19-L47) | 인자 하나마다 GPU가 할 일 |
| 제출 | [Renderer_GpuDriven.cpp L49–L94](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L49-L94) | `Submit_Instance`, `Submit_Draw` |
| 정렬 · 묶기 규칙 | [Renderer_GpuDriven.cpp L131–L210](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L131-L210) | `DrawLess`, `Make_IndirectLists` |
| 동적 정리 | [Renderer_GpuDriven.cpp L217–L334](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L217-L334) | `Build_IndirectDraws` |
| 정적 등록 · 정리 | [Renderer_GpuDriven.cpp L97–L129](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L97-L129), [Renderer_GpuDriven.cpp L342–L500](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L342-L500) | `Submit_Static`, `Build_StaticDraws`, 업로드 |
| 컬링 기록 | [Renderer_GpuDriven.cpp L504–L642](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L504-L642) | `Dispatch_Culling` |
| 컬링 셰이더 | [Cull.hlsl L48–L57](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L48-L57), [Cull.hlsl L97–L157](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L97-L157) | 절두체 검사, 원자 덧셈 |
| 그리기 | [Renderer_GpuDriven.cpp L657–L697](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L657-L697) | `Render_Instanced` |
| 프레임 안의 위치 | [Renderer.cpp L151–L168](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L151-L168), [Renderer.cpp L190–L206](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer.cpp#L190-L206) | 정리 → 컬링 → 그림자 3패스 |
| 제출하는 쪽 예 | [Tree.cpp L150–L187](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Tree.cpp#L150-L187), [VIBuffer_Terrain.cpp L533–L601](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/VIBuffer_Terrain.cpp#L533-L601) | 나무(정적), 지형(동적) |

## 1. 무엇이 문제였나

예전 방식은 오브젝트마다 상수 버퍼 한 칸을 채우고, 주소를 걸고, Draw를 불렀습니다. 나무 하나를 그릴 때마다 이 일을 했습니다.

```cpp
// 예전 CTree::Render (줄임). 그림자 패스와 메인 패스에서 각각 불린다
for (size_t i = 0; i < activeCount; ++i)
{
    TI.m_CBBindingCom->Set_CBIndex();                   // 상수 버퍼 칸 받기
    Make_TransformMatrix(TI);                           // 월드 행렬 계산
    TI.m_CBBindingCom->Set_WorldMatrix(m_TransformCom);
    TI.m_CBBindingCom->Update_CBView();                 // 업로드 버퍼에 복사
    TI.m_CBBindingCom->Set_On_Shader();                 // 루트 CBV 바꾸기
    m_VIBuffers[TI.TreeType]->Render(1);                // DrawIndexedInstanced(..., 1, ...)
}
```

재 보니 나무 하나에 CPU 약 8 µs가 들었고, 시간은 나무 수에 정비례했습니다. 15,000그루면 명령 기록에만 124 ms입니다. GPU가 아무리 빨라도 CPU가 명령을 다 쓸 때까지 기다려야 합니다.

목표는 **CPU가 하는 일을 오브젝트 수에서 떼어 내는 것**이었습니다. 한 번에 바꾸지 않고 네 단계로 나눠서 갔습니다.

| 단계 | 없앤 것 |
| --- | --- |
| 1. 오브젝트 버퍼 | 오브젝트마다 상수 버퍼를 바꿔 거는 일 |
| 2. ExecuteIndirect | 메시마다 Draw를 부르는 일 |
| 3. Compute 컬링 | CPU가 보이는 것을 고르는 일 |
| 4. 정적 상주 | 안 움직이는 것을 매 프레임 다시 계산하고 올리는 일 |

## 2. 오브젝트 데이터를 버퍼 하나에

오브젝트마다 다른 값을 모두 `StructuredBuffer` 하나에 이어 붙입니다. 그러면 바인딩은 한 번이고, 셰이더가 번호로 자기 데이터를 찾습니다.

[Engine_Struct.h L46–L60](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Struct.h#L46-L60)

```cpp
struct ENGINE_DLL ObjectData
{
    XMFLOAT4X4 World = XMFLOAT4X4{};                        /* 0   */
    XMFLOAT4   UVScaleOffset = XMFLOAT4{ 1.f, 1.f, 0.f, 0.f };  /* 64  : uv * xy + zw. 이펙트 스프라이트 시트, UI. 옛 TexTransform(4x4) 대신 */
    UINT       MaterialIndex = 0;                           /* 80  */
    UINT       ExtraIndex = 0xFFFFFFFF;                 /* 84  : 추가 데이터 버퍼 칸 (탱크 궤도). 0xFFFFFFFF = 없음 */
    UINT       ObjectType = 0;                          /* 88  : 옛 ObjPad0. 지형 작전 구역 1, UI 모드 1~3 */
    UINT       Team = 0;                                /* 92  : 옛 ObjPad1. 팀 색 (Mesh.cpp), UI */
    float      Param = 0.f;                             /* 96  : 옛 ObjPad2. HP·팀 게이지 값(UI), 포탄 궤적 나이 */
    UINT       Pad0 = 0;                                /* 100 */
    UINT       Pad1 = 0;                                /* 104 */
    UINT       Pad2 = 0;                                /* 108 */
};
static_assert(sizeof(ObjectData) == 112, "ObjectData 크기가 Common.hlsl 과 달라짐");
static_assert(sizeof(ObjectData) % 16 == 0, "ObjectData 는 16바이트 배수로");
```

- `StructuredBuffer`는 `sizeof`가 그대로 간격이 됩니다. C++과 HLSL의 구조체가 어긋나면 두 번째 오브젝트부터 전부 틀어지므로 `static_assert`로 크기를 고정했습니다.
- 드물고 큰 값은 넣지 않았습니다. 탱크 궤도 변형 값(64 B)은 궤도 메시에만 필요해서 따로 버퍼를 두고, `ExtraIndex`로 가리킵니다. 캐릭터는 같은 칸에 뼈 행렬의 시작 번호를 넣습니다.
- 픽셀 셰이더는 이 버퍼를 읽지 않습니다. 정점 셰이더가 재질 번호와 팀을 넘겨주므로 기존 픽셀 셰이더를 그대로 씁니다.

## 3. 제출하고, 묶고, ExecuteIndirect

### 인자 하나 = 그리기 하나

ExecuteIndirect는 GPU 버퍼에 적힌 인자를 읽어 Draw를 실행합니다. 인자에 무엇이 들어 있는지는 **커맨드 시그니처**로 알려 줍니다.

[Renderer_GpuDriven.cpp L21–L39](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L21-L39)

```cpp
D3D12_INDIRECT_ARGUMENT_DESC args[4] = {};

args[0].Type = D3D12_INDIRECT_ARGUMENT_TYPE_VERTEX_BUFFER_VIEW;
args[0].VertexBuffer.Slot = 0;

args[1].Type = D3D12_INDIRECT_ARGUMENT_TYPE_INDEX_BUFFER_VIEW;

args[2].Type = D3D12_INDIRECT_ARGUMENT_TYPE_CONSTANT;
args[2].Constant.RootParameterIndex = 13;          // DefaultRS slot 13 = b4 gObjectBase
args[2].Constant.DestOffsetIn32BitValues = 0;
args[2].Constant.Num32BitValuesToSet = 1;

args[3].Type = D3D12_INDIRECT_ARGUMENT_TYPE_DRAW_INDEXED;

D3D12_COMMAND_SIGNATURE_DESC desc = {};
desc.ByteStride = sizeof(IndirectDrawArgs);
desc.NumArgumentDescs = _countof(args);
desc.pArgumentDescs = args;
desc.NodeMask = 0;
```

- **정점 · 인덱스 버퍼를 인자에 넣었기 때문에** 메시가 달라도 호출 한 번으로 이어서 그립니다. 이 둘이 없으면 메시마다 ExecuteIndirect를 불러야 합니다.
- 루트 상수 `gObjectBase`도 인자에 넣었습니다. `SV_InstanceID`는 `StartInstanceLocation`과 상관없이 늘 0부터 세기 때문에, "이 그리기의 데이터가 몇 번째 칸에서 시작하는지"를 따로 알려 줘야 합니다.
- 인자가 루트 상수를 바꾸면 시그니처를 만들 때 루트 시그니처를 함께 넘겨야 합니다([Renderer_GpuDriven.cpp L41](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L41)).
- GPU는 인자를 빈틈없이 이어서 읽습니다. 4바이트짜리 `ObjectBase`를 맨 앞에 두면 C++ 컴파일러가 뒤에 패딩 4바이트를 넣어 어긋납니다. 그래서 8바이트 정렬이 필요한 정점 버퍼 뷰를 앞에 두었습니다([Engine_Struct.h L166–L177](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/public/Engine_Struct.h#L166-L177)).

### 같은 것끼리 묶기

제출된 인스턴스를 정렬해서 같은 그리기를 옆자리로 모읍니다.

[Renderer_GpuDriven.cpp L145–L159](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L145-L159)

```cpp
template<class T> static bool SameDraw(const T& a, const T& b)
{
    return a.Pipeline == b.Pipeline && a.VBKey == b.VBKey && a.IBKey == b.IBKey
        && a.StartIndex == b.StartIndex && a.IndexCount == b.IndexCount && a.BaseVertex == b.BaseVertex;
}
template<class T> static bool DrawLess(const T& a, const T& b)
{
    if (a.Pipeline != b.Pipeline)     return a.Pipeline < b.Pipeline;
    if (a.VBKey != b.VBKey)           return a.VBKey < b.VBKey;
    if (a.IBKey != b.IBKey)           return a.IBKey < b.IBKey;
    if (a.StartIndex != b.StartIndex) return a.StartIndex < b.StartIndex;
    if (a.IndexCount != b.IndexCount) return a.IndexCount < b.IndexCount;
    if (a.BaseVertex != b.BaseVertex) return a.BaseVertex < b.BaseVertex;
    return MaskRank(a.PassMask) < MaskRank(b.PassMask);
}
```

- 정렬 키는 메시 객체의 포인터가 아니라 **정점 버퍼의 GPU 주소**입니다. 복제한 메시는 C++ 객체만 다르고 GPU 버퍼는 같습니다. 주소로 바꾸자 탱크 여러 대가 메시마다 그리기 하나로 합쳐졌습니다.
- 마지막 키인 패스 마스크의 순서는 **메인만 → 둘 다 → 그림자만**입니다([Renderer_GpuDriven.cpp L135–L138](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L135-L138)). 이렇게 놓으면 메인 패스가 그릴 것도(앞의 둘), 그림자 패스가 그릴 것도(뒤의 둘) 각각 끊기지 않은 구간이 됩니다. 오브젝트 데이터를 패스마다 따로 쓰지 않아도 됩니다.

## 4. Compute Shader가 보이는 것만 센다

### CPU는 0을 쓰고 GPU가 센다

CPU가 만드는 인자는 `InstanceCount`가 0인 틀입니다([Renderer_GpuDriven.cpp L196–L206](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L196-L206)). 컬링 셰이더는 스레드 하나가 인스턴스 하나를 맡아, 보이면 그 인자의 `InstanceCount`를 1 올립니다.

[Cull.hlsl L142–L147](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L142-L147)

```hlsl
if (visible)
{
    uint slot;
    gArgs.InterlockedAdd(inst.ArgIndex * ARG_STRIDE + INSTANCE_COUNT_OFFSET, 1, slot);
    gVisible[inst.VisibleBase + slot] = inst.ObjectIndex;
}
```

이 여섯 줄이 핵심입니다.

- 같은 메시의 인스턴스 수천 개를 여러 스레드가 동시에 셉니다. `InterlockedAdd`는 더하기 **전의 값**을 돌려주고, 이 값은 스레드마다 다릅니다. 그래서 그대로 **내 자리 번호**로 쓸 수 있습니다.
- 그 자리에 오브젝트 번호를 쓰면 보이는 것만 빈칸 없이 앞에서부터 채워집니다. 다 끝났을 때 `InstanceCount`는 목록 길이와 같습니다.
- 인자 버퍼를 `RWByteAddressBuffer`로 연 것은 56바이트 구조체 안의 4바이트(오프셋 40)에만 원자 연산을 해야 해서입니다.

정점 셰이더는 이 목록을 한 번 거쳐서 데이터를 읽습니다.

[Common.hlsl L84–L87](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L84-L87)

```hlsl
ObjectData LoadObjectData(uint instanceID)
{
    return gObjectData[gVisibleObjects[gObjectBase + instanceID]];
}
```

### 절두체 검사

경계 구 하나를 평면 6개와 비교합니다. 어느 평면이든 완전히 바깥이면 보이지 않습니다.

[Cull.hlsl L48–L57](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Cull.hlsl#L48-L57)

```hlsl
bool IsSphereVisible(float4 sphere)
{
    [unroll]
    for (int i = 0; i < 6; ++i)
    {
        if (dot(gPlanes[i].xyz, sphere.xyz) + gPlanes[i].w < -sphere.w)
            return false;       // 평면 하나라도 완전히 바깥이면 안 보임
    }
    return true;
}
```

- 평면은 ViewProj 행렬의 열을 더하고 빼서 얻습니다(Gribb-Hartmann, [Renderer_GpuDriven.cpp L581–L584](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L581-L584)). 카메라의 원근 투영과 그림자의 직교 투영에 같은 코드를 씁니다.
- 패스는 넷입니다. 그림자 캐스케이드 3개와 메인이 각자의 ViewProj로 따로 컬링합니다.
- 경계 구는 정점들의 AABB를 감싸는 구에 5% 여유를 준 것입니다([VIBuffer.cpp L36–L59](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/VIBuffer.cpp#L36-L59)). 궤도처럼 정점 셰이더가 정점을 조금 옮기는 메시가 있어서입니다.
- 메인 패스는 여기에 가림 검사(Hi-Z)를 하나 더 합니다. 다음 글에서 다룹니다.

### 상태 전환

한 프레임 동안 인자 버퍼의 상태는 이렇게 바뀝니다.

```text
COMMON → COPY_DEST            업로드 힙의 틀을 복사 (InstanceCount 0)
       → UNORDERED_ACCESS     컬링 셰이더가 센다
       → INDIRECT_ARGUMENT    ExecuteIndirect 가 읽는다
       → (ExecuteCommandLists 가 끝나면 COMMON 으로 저절로 돌아간다)
```

- 틀을 업로드 힙에서 Default 힙으로 복사하는 이유는 업로드 힙의 버퍼를 UAV로 쓸 수 없기 때문입니다.
- Dispatch는 패스마다 동적용과 정적용으로 나뉘지만 그 사이에 UAV 배리어는 없습니다. Dispatch마다 **인자와 visible 구간이 따로**라서 서로의 결과를 읽거나 덮지 않습니다.

## 5. 안 움직이는 것은 GPU에 올려 둔다

3단계까지 한 뒤 나무 15,000그루에서 다시 재 보니 프레임이 아직 28.3 ms였습니다. 그중 약 22 ms는 렌더 명령 기록 바깥이었습니다. 움직이지 않는 나무의 월드 행렬과 경계 구를 **매 프레임 다시 계산해서 제출**하는 시간이었습니다.

그래서 정적 오브젝트는 로딩 때 한 번만 등록하고, 데이터와 컬링 입력을 Default 힙에 둡니다. 정렬하고 묶는 규칙은 동적과 같은 템플릿 함수를 씁니다. 매 프레임 남는 CPU 일은 인자 틀 복사와 Dispatch를 기록하는 것뿐이고, 나무가 몇 그루든 같습니다.

[Renderer_GpuDriven.cpp L685–L692](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L685-L692)

```cpp
if (hasStatic)
{
    m_CommandList->SetGraphicsRootShaderResourceView(12, m_StaticObjectBuffer->GetGPUVirtualAddress());
    m_CommandList->ExecuteIndirect(m_InstancedCmdSignature, staticRange.Count,
        pArgBuffer, static_cast<UINT64>(staticRange.First) * sizeof(IndirectDrawArgs),
        nullptr, 0);
    m_CommandList->SetGraphicsRootShaderResourceView(12, m_GameInstance->Get_Current_FrameResource()->Get_ObjectBufferAddress());
}
```

셰이더는 고치지 않았습니다. visible 목록에 든 값은 "몇 번째 칸"일 뿐이고, **어느 버퍼의** 칸인지는 slot 12가 정합니다. 그래서 그리기 직전에 slot 12만 정적 버퍼로 바꿉니다. 되돌리지 않으면 다음 동적 그리기가 정적 버퍼를 읽어 엉뚱한 위치에 그려집니다.

이 구조가 풀숲의 바탕이 됐습니다. 지금 정적 인스턴스는 950,558개이고, 거의 전부가 풀 덤불입니다(덤불 475,178개 × 거리 단계 2). 간접 인자는 34개뿐입니다.

## 어떻게 가능했나

- **번호로 찾기**: 데이터를 바인딩으로 바꿔 끼우지 않고 버퍼에 모아 번호로 찾으면, 오브젝트가 바뀌어도 CPU가 할 일이 없습니다. 나머지는 모두 이 생각 위에 있습니다.
- **간접 인자는 그냥 버퍼**: Draw의 인자가 GPU 메모리에 있으므로 GPU가 직접 고칠 수 있습니다. CPU로 결과를 읽어 오지 않고도 "몇 개 그릴지"를 GPU가 정합니다.
- **원자 덧셈이 자리를 나눠 준다**: 잠금 없이도 수많은 스레드가 겹치지 않는 자리에 씁니다.
- **자리를 미리 넉넉히 잡는다**: 인자마다 인스턴스 수만큼 visible 칸을 예약해 두어서, 전부 보이는 최악의 경우에도 다음 인자의 구간을 침범하지 않습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 묶는 단위 | 메시마다 인자 하나 + 인스턴싱 | 인스턴스마다 인자 하나 | 풀 덤불 47만 개가 인자 몇 개로 끝난다. 대신 visible 목록을 한 번 더 거쳐 읽는다 |
| 인자 개수 | CPU가 정한 개수 고정, 안 보이면 `InstanceCount` 0 | count buffer로 빈 인자를 없앰 | 코드가 단순하고 인자 순서가 고정된다. 대신 빈 인자도 GPU가 읽는다 |
| 정점 · 인덱스 버퍼 | 메시마다 따로, 주소를 인자에 넣음 | 모든 메시를 큰 버퍼 하나에 | 기존 메시 로딩을 고치지 않아도 된다. 대신 인자가 뷰 2개만큼(32 B) 커진다 |
| 컬링 모양 | 경계 구 | AABB, OBB | 검사가 평면마다 내적 하나이고 회전해도 그대로다. 대신 길쭉한 물체는 덜 잘린다 |
| 묶기 | CPU에서 매 프레임 정렬 (동적) | GPU 정렬, 고정된 배치 번호 | 동적이 1,500개 정도라 버틴다. 수만 개가 되면 맞지 않는다 |
| 정적 갱신 | 전체를 다시 만들고 GPU를 기다림 | 바뀐 칸만 고치기, 버퍼 두 벌 + 펜스 | 바뀌는 때가 로딩뿐이라 가장 단순한 쪽을 골랐다 |

## 이득과 손해

**이득**
- 나무 15,000그루에서 프레임이 130.6 ms → 28.3 ms로 4.6배 빨라졌고, 정적 상주까지 하면 CPU 작업이 2.6 ms입니다.
- 정적 오브젝트는 수가 늘어도 CPU 시간이 거의 늘지 않습니다. 150그루 2.38 ms, 15,000그루 2.57 ms입니다.
- 그림자 캐스케이드처럼 패스가 늘어도 CPU가 고를 일이 없습니다. 컬링 입력과 Dispatch만 패스만큼 늘어납니다.

**손해**
- 메모리를 많이 씁니다. visible 목록과 컬링 결과 버퍼가 프레임 리소스 한 벌에 각각 17.8 MB, 세 벌이면 합쳐서 약 107 MB입니다. 네 패스 모두 정적 최대치(104만 칸)를 예약하는데, 그림자를 드리우지 않는 풀이 대부분이라 그림자 쪽 칸은 거의 비어 있습니다.
- 정적 데이터는 GPU에 약 137 MB(오브젝트 106.5 + 컬링 입력 30.4)입니다. 업로드용 버퍼도 같은 크기로 남아 있고, 다시 만들 때 쓰는 CPU 사본이 약 183 MB 더 있습니다.
- 작은 장면에서는 효과가 작습니다. 나무 150그루면 3.5 → 2.94 ms입니다.
- 그리기가 틀렸을 때 따라가기 어렵습니다. CPU 디버거에는 보이지 않고, 인자 버퍼와 visible 목록을 PIX로 봐야 합니다. 그래서 경계 구를 색으로 보여 주는 디버그 화면(Z 키)과 컬링 카메라 고정(Q 키)을 만들었습니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 인자 한도 넘침 | 넘치면 그 프레임의 동적 간접 그리기를 건너뛰고 로그를 남긴다. 상태 콘솔에 인자 수 표시 | 지금 5,933개 / 16,384개. 그런데 캐스케이드를 넣으며 패스가 2개 → 4개로 늘어, 지형 치마가 모두 붙는 이론상 최악은 19,968개((청크 1,024 + 치마 3,968) × 4패스)로 한도를 넘는다. 이웃한 청크의 LOD가 전부 달라야 해서 실제로 보지는 못했다 |
| 빈 인자 | 없음 | 완전히 잘린 메시도 인자는 남아 GPU가 읽는다. 지형 청크는 정점 구간이 저마다 달라 거의 묶이지 않아서, 인자 5,933개의 대부분이 지형이다. count buffer로 줄일 수 있는 자리다 |
| 정적 버퍼 다시 만들기 | GPU를 모두 기다린 뒤 이전 버퍼를 버린다 | 하나만 바뀌어도 95만 개를 전부 정렬하고 올리므로 그 프레임이 멈춘다. 나무가 쓰러지면 다시 만드는 코드가 있지만 지금은 부르는 곳이 없다. 게임에 넣으려면 바뀐 칸만 고치는 방식이 먼저 필요하다 |
| slot 12를 안 되돌림 | `Render_Instanced` 안에서 바로 되돌린다 | 루트 인자는 다시 걸 때까지 남는다. 틀려도 오류 없이 다른 오브젝트의 값으로 그려진다 |
| ExecuteIndirect 뒤의 바인딩 | slot 13을 0으로 다시 걸고, 정점 버퍼는 다음 그리기가 직접 건다 | 시그니처가 바꾼 바인딩은 호출이 끝나면 정해진 값으로 초기화된다(정점 · 인덱스 버퍼는 NULL). 코드 주석([Renderer_GpuDriven.cpp L694](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/Engine/private/Renderer_GpuDriven.cpp#L694))에는 "정의되지 않은 상태"라고 적혀 있는데, [공식 문서](https://learn.microsoft.com/windows/win32/direct3d12/indirect-drawing)를 확인해 보니 틀린 설명이었다 |
| 그리는 순서 | 불투명만 이 경로로 그린다 | 원자 덧셈의 순서는 매 프레임 다를 수 있다. 깊이가 똑같이 겹친 면은 깜빡일 수 있고, 순서가 중요한 반투명에는 쓸 수 없다. 반투명과 UI는 예전 경로다 |
| 경계 구가 실제보다 작음 | 5% 여유, 캐릭터는 1.5배 | 정점 셰이더가 정점을 여유보다 멀리 옮기면 화면 가장자리에서 사라진다 |

## 측정

**나무 수별 CPU 시간** (정적 상주 전)

| 나무 | 프레임 전 → 후 | 배수 | 렌더 명령 기록 전 → 후 |
| --- | --- | --- | --- |
| 150 | 3.5 → 2.94 ms | 1.2배 | 2.6 → 1.9 ms |
| 1,500 | 14.8 → 5.43 ms | 2.7배 | 13.4 → 2.3 ms |
| 15,000 | 130.6 → 28.3 ms | **4.6배** | 124.1 → 5.3 ms |

명령 기록만 보면 23배지만 대표 숫자로 쓰지 않습니다. 예전에는 행렬 계산이 렌더 함수 안에 있었고 바꾼 뒤에는 밖으로 나가서, 그만큼 빨라 보이기 때문입니다. 프레임 전체로 비교하는 것이 맞습니다.

**정적 상주** (카메라가 위 표와 달라 서로 바로 비교할 수는 없습니다)

| 상태 | 나무 | CPU 작업 | 프레임 |
| --- | --- | --- | --- |
| 상주 전, 풀 없음 | 15,000 | 27.3 ms | 28.3 ms |
| 상주 후, 풀 덤불 289,279개 | 15,000 | 2.57 ms | 3.90 ms |
| 상주 후, 풀 덤불 289,279개 | 150 | 2.38 ms | 2.59 ms |

**지금 장면**: 정적 950,558개와 동적 약 1,500개를 처리하는 컴퓨트 구간 전체가 GPU 0.22 ms입니다. 컬링 말고도 풀 눌림 맵과 연막 준비가 들어 있는 값입니다. 동적 제출을 정렬하고 묶는 CPU 시간은 약 1.9 ms입니다.

측정 조건: Debug 빌드, 1920x1080, Deferred, 상태 콘솔의 0.25초 평균. '전'은 GPU 주도로 바꾸기 직전 커밋에 같은 측정 코드만 얹은 빌드입니다. Debug라 CPU 시간이 크게 나오므로 절대값보다 배수로 봅니다. 컬링을 켜고 끈 GPU 시간은 아직 따로 재지 않았습니다.

## 만들면서 겪은 문제

- **나무가 탱크에 붙어 100배로 커짐**: 나무를 새 경로로 옮기면서 렌더 그룹을 바꾸지 않아 예전 셰이더로 그려졌습니다. 그 셰이더는 마지막에 걸려 있던 적 탱크의 상수를 읽었습니다. 루트 인자는 다시 걸 때까지 남는다는 것을 이때 배웠습니다.
- **조준 화면에서만 지형이 사라짐**: 카메라가 수평이 되자 보이는 지형 조각이 늘어 인자가 한도 1,024개를 넘었고, 그 프레임의 간접 그리기를 통째로 건너뛰었습니다. 한도를 16,384로 올리고 상태 콘솔에 인자 수를 띄웠습니다.
- **탱크 여러 대가 묶이지 않음**: 정렬 키가 메시 포인터라서 복제한 메시를 서로 다른 것으로 봤습니다. GPU 주소로 바꿔 해결했습니다.

자세한 내용은 [문제 해결 사례 문서](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/docs/07_troubleshooting.md)에 있습니다.

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>인스턴싱만 해도 Draw 수가 줄어드는데, ExecuteIndirect까지 쓴 이유는요?</summary>

인스턴싱만 쓰면 몇 개를 그릴지 CPU가 알아야 합니다. 컬링을 GPU에서 하면 그 개수가 GPU에 있으므로, CPU가 읽어 오려면 GPU를 기다려야 합니다. ExecuteIndirect는 GPU 버퍼에 적힌 개수로 바로 그리기 때문에 이 왕복이 없습니다. 정점 버퍼까지 인자에 넣어서 메시가 달라도 호출 한 번으로 그리는 것도 이유입니다.
</details>

<details markdown="1">
<summary>여러 스레드가 동시에 보이는 목록에 쓰는데 왜 겹치지 않나요?</summary>

`InterlockedAdd`가 더하기 전의 값을 돌려주고, 원자 연산이라 같은 값을 두 스레드가 받지 않습니다. 그 값을 자리 번호로 써서 서로 다른 칸에 씁니다. 인자마다 인스턴스 수만큼 칸을 예약해 두었기 때문에 다음 인자의 구간으로 넘어가지도 않습니다.
</details>

<details markdown="1">
<summary>컬링 Dispatch 사이에 UAV 배리어가 없는데 괜찮은가요?</summary>

Dispatch마다 쓰는 인자와 visible 구간이 따로라서 앞 Dispatch의 결과를 뒤 Dispatch가 읽거나 덮어쓰지 않습니다. 실행 순서가 섞여도 결과가 같으니 배리어가 필요 없습니다. 모두 끝난 뒤 그리기가 읽기 전에는 상태 전환 배리어를 넣습니다.
</details>

<details markdown="1">
<summary>GPU 주도로 바꿨는데도 28 ms가 남았던 이유는 무엇이고, 어떻게 찾았나요?</summary>

CPU 시간을 "전체 작업"과 "렌더 명령 기록"으로 나눠 재고 있었습니다. 27.3 ms 중 명령 기록은 5.3 ms뿐이라, 나머지 22 ms는 오브젝트의 업데이트 쪽이라는 것을 알 수 있었습니다. 코드를 보니 움직이지 않는 나무의 행렬과 경계 구를 매 프레임 다시 계산하고 있었습니다. 로딩 때 한 번만 GPU에 올리도록 바꿔 CPU 작업이 2.6 ms가 됐습니다.
</details>

<details markdown="1">
<summary>이 구조에서 다음으로 고칠 곳은 어디인가요?</summary>

지형입니다. LOD를 CPU가 고르느라 청크를 매 프레임 제출하고, 청크마다 정점 구간이 달라 묶이지도 않아서 인자와 정렬 비용의 대부분을 차지합니다. LOD 선택을 컬링 셰이더로 옮기면 지형도 정적으로 올릴 수 있습니다. 그다음은 count buffer로 빈 인자를 없애는 것입니다.
</details>
