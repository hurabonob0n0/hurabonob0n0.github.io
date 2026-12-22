---
title: "탱크 게임 렌더링 뜯어보기 — 시리즈 소개"
date: 2026-12-22 20:00:00 +0900
categories: [탱크 게임, 소개]
tags: [dx12, rendering, hlsl, 자체엔진]
mermaid: true
pin: true
image:
  path: /assets/img/posts/intro/overview_desert.jpg
  alt: 사막 지형과 풀숲 위를 달리는 탱크
---

DX12로 만든 자체엔진 위에서 돌아가는 3D 탱크 게임이 있습니다. 이 시리즈는 그 게임의 큰 기능을 하나씩 골라 다음 네 가지를 정리합니다.

- 코드의 **몇 번째 줄부터 몇 번째 줄까지**가 무슨 일을 하는지
- **어떤 원리**로 가능했는지
- **어디가 위험한지**, 그 위험을 어떻게 막았고 무엇이 남았는지
- 이 설계로 **무엇을 얻고 무엇을 잃었는지**

## 프로젝트 한눈에

- 저장소: [hurabonob0n0/250531](https://github.com/hurabonob0n0/250531)
- 구성: DX12 자체엔진(DLL), 게임, PhysX 4.1 래퍼, IOCP 서버
- 팀 프로젝트이고, 서버와 네트워크는 팀원이 맡았습니다. 이 시리즈는 클라이언트 엔진, 렌더링, 게임 쪽만 다룹니다.
- 기술: C++, Direct3D 12, HLSL, PhysX 4.1

![캐스케이드 그림자 보기와 SSAO 보기](/assets/img/posts/intro/csm_ssao.jpg)
_왼쪽: 그림자 캐스케이드 3단계를 색으로 나눠 본 화면. 오른쪽: SSAO만 본 화면._

## 한 프레임의 흐름

```mermaid
flowchart TB
    subgraph P1["1. 준비"]
        direction LR
        A[BeginFrame<br/>펜스 대기] --> B[제출 정리<br/>정렬 · 묶기] --> C[GPU 컬링 CS<br/>절두체 + Hi-Z]
    end
    subgraph P2["2. 장면 그리기"]
        direction LR
        D[Shadow<br/>CSM 4096² ×3] --> E[G-Buffer<br/>ExecuteIndirect] --> F[SSAO CS<br/>½ 해상도] --> G[Deferred Lighting<br/>+ 점광원] --> H[Sky · 연막<br/>· 파티클]
    end
    subgraph P3["3. 마무리"]
        direction LR
        I[Hi-Z 피라미드 CS<br/>다음 프레임용] --> J[Bloom CS<br/>6단계] --> K[합성 + ACES<br/>+ sRGB] --> L[UI] --> M[Present]
    end
    P1 --> P2 --> P3
```

## 지금 프레임 비용 (2026-12-22)

TPS 기본 카메라, 사막 지형, 풀 덤불 475,178개와 나무 150그루(정적 인스턴스 950,558개), 적 탱크 1대, 점광원 0개인 장면입니다. 엔진 GPU 타이머(타임스탬프 쿼리)를 0.25초 동안 평균한 값입니다.

| 항목 | ms |
| --- | --- |
| 프레임 | 3.88 (258 fps) |
| CPU 작업 (펜스 대기 뒤 ~ Present 직전) | 3.46 |
| **GPU 전체** | **3.51** |
| 컴퓨트 (컬링 · 눌림 맵 · 연막 준비) | 0.22 |
| 그림자 (캐스케이드 3장) | 1.11 |
| 씬 (G-Buffer, 풀 포함) | 1.67 |
| 라이팅 / SSAO | 0.11 / 0.10 |
| Hi-Z 피라미드 | 0.02 ~ 0.12 |
| 후처리 (그중 Bloom) | 0.17 (0.14) |

측정 조건: Debug 빌드(셰이더는 최적화해서 런타임 컴파일), NVIDIA GeForce RTX 4070, 1920x1080 창 모드, 싱글플레이. CPU 시간은 Release보다 크게 나오므로 절대값보다 비교용으로 봅니다.

## 글마다 같은 순서로 씁니다

1. 한 줄 요약과 결과 화면
2. 전체 흐름 그림
3. **코드 지도**: 단계, 파일과 줄(링크), 하는 일
4. 단계별 핵심 코드와 그렇게 짠 이유
5. **어떻게 가능했나**: 핵심 원리
6. **설계 선택**: 이 방식과 대안 비교
7. **이득과 손해**
8. **위험한 곳과 한계**: 동기화, 한 프레임 지연, 메모리, 버퍼 한도, 정밀도, 최악의 경우
9. 측정값과 측정 조건
10. 만들면서 겪은 문제
11. 면접에서 나올 만한 질문

## 코드 링크 읽는 법

코드 링크는 `github.com/.../blob/<커밋 해시>/파일#L40-L108`처럼 커밋에 고정합니다. 나중에 코드를 고쳐도 링크는 글을 쓴 시점의 코드와 줄 번호를 그대로 보여 줍니다.

## 시리즈 목록

글이 올라오면 제목에 링크를 겁니다.

| # | 글 | 다루는 것 |
| --- | --- | --- |
| 0 | [엔진 뼈대](/posts/engine-skeleton/) | FrameResource, 디스크립터 힙 구간, 렌더 타깃, Compute 경로, GPU 타이머 |
| 1 | [GPU 주도 렌더링](/posts/gpu-driven-rendering/) | 오브젝트 버퍼, ExecuteIndirect, Compute 절두체 컬링, 정적 오브젝트 상주 |
| 2 | [Hi-Z 가림 컬링](/posts/hiz-occlusion-culling/) | 깊이 피라미드, 지난 프레임 깊이, 한 프레임 지연 |
| 3 | [Deferred와 점광원](/posts/deferred-point-lights/) | G-Buffer, 점광원 3가지 그리기 방식 비교 |
| 4 | [HDR · Bloom · 톤매핑](/posts/hdr-bloom-tonemapping/) | Compute 6단계 체인, groupshared 블러, ACES |
| 5 | [CSM과 텍셀 스내핑](/posts/cascaded-shadow-maps/) | 캐스케이드 분할, 그림자 떨림 제거, bias |
| 6 | [SSAO](/posts/ssao/) | 절반 해상도, 반구 샘플, bilateral 블러 |
| 7 | [볼류메트릭 연막](/posts/volumetric-smoke/) | 플러드 필, 3D 텍스처, 레이마칭, 탱크가 연막을 헤침 |
| 8 | [풀숲](/posts/grass-field/) | 풀잎 곡선, 바람, 눌림 맵, 거리 LOD |
| 9 | [바퀴 자국](/posts/track-marks/) | Compute로 자국 찍기, 지형 셰이더, 페이드 |
| 10 | [전투 파티클](/posts/combat-particles/) | 발사·폭발 파티클, 연막 뒤 이펙트 가리기 |
| 11 | [스키닝 애니메이션](/posts/skinning-animation/) | 모델 굽기, 키프레임 보간, 크로스페이드, 1D 블렌드 |
| 12 | [PhysX 탱크 주행](/posts/physx-tank/) | 제자리 선회, 물리 스텝 제한 |

![연막 뒤에서 터지는 포탄](/assets/img/posts/intro/smoke_explosion.jpg)
_연막 뒤에서 터진 포탄. 연막이 폭발 이펙트를 가립니다(7번, 10번 글)._
