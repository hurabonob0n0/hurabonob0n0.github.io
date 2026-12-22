---
title: "12. PhysX 탱크 주행 — 제자리 선회, 서스펜션, 그리고 땅을 뚫은 탱크"
date: 2026-12-22 22:05:30 +0900
categories: [탱크 게임, 애니메이션과 물리]
tags: [physx, vehicle, physics, debugging, tank]
mermaid: true
image:
  path: /assets/img/posts/physx/tank.jpg
  alt: 옆에서 본 탱크. 바퀴와 궤도가 지형을 따라 움직인다
---

> **한 줄 요약**: 주행은 PhysX의 탱크 차량(`PxVehicleDriveTank`)에 맡깁니다. 양쪽 궤도에 **서로 다른 부호의 추력**을 줄 수 있는 모드로 바꿔 제자리 선회를 만들고, 바퀴는 모델 자리에 둔 채 서스펜션의 **위아래 움직임만** 가져와 그립니다.
{: .prompt-info }

## 결과

<video src="/assets/img/posts/physx/track.mp4" controls muted loop autoplay playsinline style="width:100%"></video>

_바퀴와 궤도 링크가 함께 구르고, 땅의 굴곡에 따라 바퀴와 궤도가 휩니다. (사막 색을 넣기 전 화면)_

## 전체 흐름

```mermaid
flowchart TB
    K["키 입력<br/>좌우 궤도별 전진 · 후진"] --> T["궤도별 추력 -1 ~ 1"]
    T --> U["서스펜션 레이캐스트"]
    U --> V["PxVehicleUpdates<br/>엔진 · 타이어 · 서스펜션"]
    V --> S["simulate / fetchResults"]
    S --> C["차체 행렬"]
    S --> W["바퀴 위치 14개"]
    W -->|"차체 기준 높이 변화만"| D["바퀴 메시 + 궤도 휘기"]
    C -->|"지난 프레임과의 이동량"| R["바퀴 회전 + 궤도 링크 이동"]
    R --> D
```

## 코드 지도

링크는 모두 커밋 `0f9f6e0`에 고정돼 있습니다.

| 단계 | 파일 · 줄 | 하는 일 |
| --- | --- | --- |
| 조작 모드 | [MyPhysicsEngine.cpp L25–L32](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L25-L32) | `eSPECIAL`, 마찰 · 강성 값 |
| 탱크 만들기 | [MyPhysicsEngine.cpp L78–L143](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L78-L143) | 질량 · 크기 · 바퀴 14개 |
| 입력 → 추력 | [MyPhysicsEngine.cpp L152–L170](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L152-L170) | 궤도별 추력, 1단 고정 |
| 한 스텝 | [MyPhysicsEngine.cpp L172–L193](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L172-L193) | 레이캐스트 → 차량 → 장면 |
| 스텝 길이 제한 | [MainApp.cpp L488–L505](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/MainApp.cpp#L488-L505) | 최대 1/30초 |
| 바퀴와 궤도 맞추기 | [Tank.cpp L1290–L1338](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Tank.cpp#L1290-L1338) | 서스펜션 변화만 가져오기 |
| 바퀴 회전량 | [Tank.cpp L1187–L1219](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Tank.cpp#L1187-L1219) | 차체 이동에서 거꾸로 계산 |
| 궤도 셰이더 | [Common.hlsl L166–L302](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/bin/Shaders1/Common.hlsl#L166-L302) | 링크 이동, 휘기 |

## 1. 제자리 선회

왼쪽 궤도는 앞으로, 오른쪽 궤도는 뒤로 돌리면 탱크는 제자리에서 돕니다. 그런데 처음에는 아무리 눌러도 돌지 않았습니다.

PhysX의 탱크에는 조작 모드가 둘 있습니다.

| 모드 | 궤도별 추력 | 후진하는 방법 |
| --- | --- | --- |
| `eSTANDARD` | 0 ~ 1 | 기어를 후진으로 |
| `eSPECIAL` | **-1 ~ 1** | 추력을 음수로 |

기어는 차 전체에 하나입니다. `eSTANDARD`에서 후진 기어를 넣으면 양쪽이 함께 뒤로 갑니다. "한쪽만 뒤로"를 표현할 방법이 없습니다. 입력 코드가 아니라 고른 모드가 문제였습니다.

[MyPhysicsEngine.cpp L154–L165](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L154-L165)

```cpp
// 궤도별 추력 = 전진 - 후진 (W+X 처럼 둘 다 누르면 0)
const float leftThrust  = (TCS.leftThrust  ? 1.0f : 0.0f) - (TCS.leftReverse  ? 1.0f : 0.0f);
const float rightThrust = (TCS.rightThrust ? 1.0f : 0.0f) - (TCS.rightReverse ? 1.0f : 0.0f);

gVehicleInputData.setAnalogAccel((leftThrust != 0.0f || rightThrust != 0.0f) ? 1.0f : 0.0f);

// 방향은 추력 부호(바퀴 기어링 ±1)가 정하므로 기어는 항상 1단. 예전처럼 REVERSE 기어를 쓰면
// 한쪽 후진 추력(-1)과 곱해져 다시 전진이 된다
gTank->mDriveDynData.forceGearChange(PxVehicleGearsData::eFIRST);

gVehicleInputData.setAnalogLeftThrust(leftThrust);
gVehicleInputData.setAnalogRightThrust(rightThrust);
```

모드를 바꾼 뒤에는 기어를 1단에 고정해야 합니다. 방향을 추력의 부호가 정하는데 기어까지 후진이면, 음수에 음수가 곱해져 다시 앞으로 갑니다. 입력 데이터와 차량의 모드도 같아야 합니다. 다르면 PhysX가 assert로 멈춥니다.

## 2. 미끄러짐

기본값은 탱크가 얼음 위처럼 밀렸습니다. 세 가지를 바꿨습니다.

| 값 | 기본 | 지금 | 효과 |
| --- | --- | --- | --- |
| 땅과의 마찰 배수 | 1.0 | 1.6 | 잘 안 미끄러진다 |
| 옆 방향 타이어 강성 | x1 | x3 | 같은 힘에서 옆으로 덜 밀린다 |
| 키를 뗐을 때 브레이크 | 0 | 0.6 | 금방 서고 경사에서 덜 흘러내린다 |

실제 탱크의 값을 잰 것이 아니라 몰아 보며 맞춘 값입니다.

## 3. 물리의 바퀴와 그림의 바퀴

처음에는 PhysX가 준 바퀴 행렬을 그대로 바퀴 메시에 넣었습니다. 바퀴가 궤도 안쪽으로 밀려 보였습니다. PhysX는 차체 상자 크기로 바퀴 위치를 정해서 x가 ±1.3인데, 모델의 바퀴는 ±1.61에 있기 때문입니다.

그래서 물리에서 **필요한 것만** 가져옵니다. 바퀴는 모델 자리에 두고, 차체 기준으로 얼마나 오르내렸는지만 더합니다.

[Tank.cpp L1313–L1328](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Tank.cpp#L1313-L1328)

```cpp
/* PhysX 바퀴를 차체 기준으로 되돌려서, 쉴 때보다 얼마나 오르내렸는지만 뽑는다. */
const _vector vPhysXModelPos = XMVector3TransformCoord(
    pPhysXWheelMatrices[iSide * TRACK_WHEEL_COUNT + i].r[3], ChassisInverse);

fSag[i] = XMVectorGetY(vPhysXModelPos) - XMVectorGetY(RestMatrix.r[3]);

/* 송신용으로 같이 담아둔다(int8 한 칸 = 0.0031). */
m_WheelSagWire[iSide * TRACK_WHEEL_COUNT + i] = QuantizeWheelSag(fSag[i]);

/* 바퀴 = 모델 제자리에서 위아래로만 이동 + 차축으로 구름 */
_matrix WheelMatrix = RestMatrix;
WheelMatrix.r[3] = XMVectorSetY(WheelMatrix.r[3],
    XMVectorGetY(WheelMatrix.r[3]) + fSag[i]);
WheelMatrix = Spin_Wheel(WheelMatrix, m_fWheelSpin[iSide]);

m_VIBuffer->Set_Transform_Matrix(WHEEL_MESH[iSide][i] + 3, WheelMatrix * ChassisWorld);
```

같은 값 7개를 궤도 셰이더에도 넘겨 궤도를 휩니다. 바퀴와 궤도가 같은 숫자를 쓰니 어긋나지 않습니다.

바퀴의 회전은 물리의 바퀴 각도가 아니라 **차체가 움직인 거리**에서 구합니다. PhysX 차량은 내 탱크 하나뿐이라, 이렇게 해야 AI 탱크와 다른 플레이어의 탱크도 같은 코드로 바퀴가 돕니다. 대신 바퀴가 헛도는 모습은 표현하지 못합니다.

## 4. 시작하자마자 땅속으로

풀숲을 늘린 뒤로 게임을 시작하면 탱크가 땅 밑으로 떨어질 때가 있었습니다. 물리 코드는 건드리지 않았는데 말입니다.

**원인은 긴 프레임이었습니다.** 풀과 나무 95만 개를 처음 올리는 프레임이 최대 2.46초 걸렸고, 게임은 그 시간을 그대로 물리 한 스텝에 넘겼습니다. 탱크는 공중에서 떨어지며 시작하는데, 2.46초를 한 번에 계산하면 한 스텝에 수십 미터를 움직입니다. 다음 스텝에는 이미 땅 밑입니다.

[MainApp.cpp L493–L505](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/MainApp.cpp#L493-L505)

```cpp
static const float PHYSICS_MAX_STEP = 1.f / 30.f;

float CMainApp::Clamp_PhysicsDelta(float dt)
{
    if (dt <= PHYSICS_MAX_STEP)
        return dt;
#if defined(DEBUG) | defined(_DEBUG)
    char msg[128];
    sprintf_s(msg, "[Physics] long frame %.3f s -> step clamped to %.3f s\n", dt, PHYSICS_MAX_STEP);
    OutputDebugStringA(msg);
#endif
    return PHYSICS_MAX_STEP;
}
```

한 스텝을 최대 1/30초로 잘랐습니다. 긴 프레임에서는 물리가 잠깐 느리게 흐르지만 땅을 지나치지 않습니다. 렌더링을 바꾼 것이 물리 버그로 나타난 경우입니다.

## 5. 글을 쓰면서 찾은 것: 차체는 땅과 부딪히지 않는다

이 글을 쓰려고 코드를 다시 읽다가, 위 버그의 바탕에 있던 원인을 하나 더 찾았습니다.

[MyPhysicsEngine.cpp L107–L115](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/PhysicsEngine/Project1/MyPhysicsEngine.cpp#L107-L115)

```cpp
tankDesc.chassisSimFilterData = PxFilterData(COLLISION_FLAG_CHASSIS, COLLISION_FLAG_CHASSIS_AGAINST, 0, 0);

tankDesc.wheelMass = wheelMass;
tankDesc.wheelRadius = wheelRadius;
tankDesc.wheelWidth = wheelWidth;
tankDesc.wheelMOI = wheelMOI;
tankDesc.numWheels = nbWheels;
tankDesc.wheelMaterial = gMaterial;
tankDesc.chassisSimFilterData = PxFilterData(COLLISION_FLAG_WHEEL, COLLISION_FLAG_WHEEL_AGAINST, 0, 0);
```

`chassisSimFilterData`에 두 번 씁니다. 두 번째는 이름으로 보아 `wheelSimFilterData`에 써야 하는 값입니다. 그래서 차체가 바퀴의 충돌 설정을 갖게 되는데, 바퀴의 충돌 상대에는 땅이 없습니다. 바퀴는 충돌이 아니라 레이캐스트로 땅을 찾기 때문입니다.

PhysX 4.1의 공식 예제 `SnippetVehicleTank.cpp`에도 같은 줄이 있습니다. 예제를 바탕으로 만들면서 함께 들어온 것으로 보입니다.

코드대로라면 지금 탱크를 땅 위에 받치는 것은 서스펜션 레이캐스트뿐입니다. 평소에는 바퀴가 받쳐 주니 티가 나지 않습니다. 하지만 이런 경우에 문제가 됩니다.

- 바퀴가 한 스텝에 땅을 지나치면 레이가 땅 밑에서 출발해 땅을 못 찾고, 차체도 막아 주지 않아 계속 떨어집니다. 4번의 버그가 바로 끝없는 추락이 된 까닭으로 보입니다.
- 뒤집히거나 차체 앞이 언덕에 박히면 땅을 파고듭니다.

아직 고치지 않았고, 실행해서 확인한 것도 아닙니다. 고치면 차체가 땅에 닿기 시작해 주행 느낌이 바뀔 수 있어, 따로 시험해 보고 바꿀 생각입니다.

## 어떻게 가능했나

- **물리와 그림을 나눴다**: 물리는 상자와 레이 14개로 단순하게 두고, 그림은 거기서 숫자 몇 개만 받아 자세하게 그립니다.
- **궤도를 물리로 풀지 않았다**: 링크 하나하나를 강체로 잇는 대신 휘는 값 7개와 이동 거리 하나로 셰이더가 만듭니다.
- **높이 데이터가 같다**: 물리와 렌더링이 같은 1 m 간격 높이를 써서, 바퀴가 보이는 땅에 닿습니다.

## 설계 선택

| 주제 | 이 프로젝트 | 대안 | 고른 이유 |
| --- | --- | --- | --- |
| 차량 | PhysX 탱크 차량 | 강체에 힘을 직접 주기 | 엔진 · 타이어 · 서스펜션이 이미 있다. 대신 모드와 값의 뜻을 알아야 한다 |
| 긴 프레임 | 한 스텝 최댓값 | 고정 스텝을 여러 번 | 코드 한 줄이고 긴 프레임에 물리가 몰리지 않는다. 결과가 프레임률에 따라 조금 달라지는 문제는 남는다 |
| 바퀴 회전 | 차체 이동에서 계산 | 물리의 바퀴 각도 | 물리가 없는 탱크에도 쓸 수 있다 |

## 이득과 손해

**이득**
- 언덕에서 차체가 기울고 바퀴가 따로 오르내리는 움직임을 직접 계산하지 않아도 됩니다.
- 내 탱크, AI, 다른 플레이어가 같은 그리기 코드를 씁니다.

**손해**
- 물리의 바퀴 간격과 모델이 달라서 옮겨 맞추는 코드가 필요했습니다. 바퀴 위치를 모델에서 읽어 물리에 넣었다면 필요 없던 일입니다.
- 래퍼가 탱크 한 대를 전역 변수로 들고 있어, AI 탱크를 물리로 움직이려면 구조를 바꿔야 합니다.

## 위험한 곳과 한계

| 위험 | 막아 둔 것 | 남은 것 |
| --- | --- | --- |
| 긴 프레임 | 스텝 최대 1/30초 | 스텝 길이가 프레임마다 다르다. 고정 스텝과 남은 시간 누적으로 바꾸는 것이 정석이다 |
| 차체와 땅의 충돌 | 없음 | 위 5번. 고칠 예정이다 |
| 행렬 순서 | PhysX의 열 4개를 DirectXMath의 행 4개로 옮긴다 | PhysX는 열 우선, 열 벡터이고 DirectXMath는 행 벡터라 그대로 옮기면 전치가 끝난다. 코드의 주석은 "PxMat44는 row-major"라고 잘못 적혀 있다([Tank.cpp L889–L895](https://github.com/hurabonob0n0/250531/blob/0f9f6e0b6cd317a8ed1bf4a2164ed13d9f5ae9dd/Client/MainApp/private/Tank.cpp#L889-L895)) |
| 순간이동 | 한 프레임에 20 m 넘게 움직이면 바퀴 회전을 건너뛴다 | 없음 |

## 면접에서 나올 만한 질문

<details markdown="1">
<summary>제자리 선회가 안 된 원인을 어떻게 찾았나요?</summary>

입력은 좌우가 따로 들어가고 있었습니다. 그래서 그 값을 받는 PhysX 쪽의 뜻을 봤습니다. `eSTANDARD` 모드는 추력이 0 이상이고 후진은 기어로만 하는데, 기어는 차 전체에 하나입니다. 이 모드로는 한쪽만 뒤로 돌리는 것이 불가능해서 추력이 음수도 되는 `eSPECIAL`로 바꿨습니다.
</details>

<details markdown="1">
<summary>고정 스텝을 쓰지 않은 이유와, 쓴다면 어떻게 하겠나요?</summary>

급한 문제는 긴 프레임 하나가 한 스텝이 되는 것이라 최댓값으로 막았습니다. 고정 스텝으로 바꾸면 지난 시간을 쌓아 두고 1/60초씩 꺼내 여러 번 돌립니다. 물리가 느려서 밀리면 다음 프레임에 더 많이 돌려야 하는 악순환이 생기므로 한 프레임의 횟수도 제한해야 합니다. 남은 시간만큼은 지난 상태와 이번 상태를 보간해 그립니다.
</details>

<details markdown="1">
<summary>빠른 물체가 땅을 뚫는 것은 보통 어떻게 막나요?</summary>

스텝을 짧게 하거나, 지난 위치와 이번 위치 사이를 쓸어 보며 부딪힘을 찾는 연속 충돌 검사(CCD)를 켭니다. 다만 CCD는 충돌하기로 설정된 쌍에만 동작합니다. 이 프로젝트처럼 충돌 설정에서 빠져 있으면 CCD를 켜도 막지 못합니다.
</details>

<details markdown="1">
<summary>PhysX의 바퀴 행렬을 그대로 쓰지 않은 이유는요?</summary>

물리의 바퀴는 차체 상자 크기로 놓여서 모델의 바퀴 위치와 0.3 m쯤 다릅니다. 그대로 쓰면 바퀴가 궤도 밖으로 삐져나옵니다. 필요한 정보는 서스펜션이 얼마나 눌렸는지뿐이라 높이 변화만 가져왔습니다.
</details>
