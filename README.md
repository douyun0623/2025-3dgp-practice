# DirectX 12 3D Game Programming Practice

C++와 Win32 API, DirectX 12를 이용해 3D 게임 프로그래밍의 기초 구조를 단계별로 구현한 실습 저장소입니다.

윈도우 생성부터 Direct3D 장치 초기화, 스왑 체인과 명령 큐, 깊이 버퍼, GPU 동기화, 프레임 타이머까지 작은 프로젝트 단위로 나누어 학습했습니다. 별도 실습에서는 직접 만든 점·폴리곤·메시 구조와 카메라 변환을 이용해 3D 파이프라인의 흐름도 구현했습니다.

> C++ · Win32 API · DirectX 12 · DXGI · DirectXMath · Visual Studio 2022

## 실습 구성

모든 프로젝트는 [`LabProjects/LabProjects.sln`](./LabProjects/LabProjects.sln)에서 확인할 수 있습니다.

| 프로젝트 | 학습 내용 |
| --- | --- |
| [`LabProject00`](./LabProjects/LabProject00/) | Win32 애플리케이션 기본 구조와 메시지 루프 |
| [`LabProject01`](./LabProjects/LabProject01/) | 640×480 클라이언트 영역을 목표로 한 윈도우 생성 |
| [`LabProject02`](./LabProjects/LabProject02/) | DirectX 12 장치, 스왑 체인, 명령 큐와 리스트, RTV/DSV, 펜스 초기화 |
| [`LabProject02-1`](./LabProjects/LabProject02-1/) | 직접 만든 메시·게임 오브젝트·카메라를 이용한 3D 좌표 변환 실습 |
| [`LabProject03`](./LabProjects/LabProject03/) | 프레임 타이머와 FPS 표시를 포함한 연속 렌더링 루프 |
| [`LabProject04`](./LabProjects/LabProject04/) | 창 모드와 전체 화면 스왑 체인 상태 전환 |
| [`LabProject05`](./LabProjects/LabProject05/) | 씬 기반 삼각형 렌더링과 후면 버퍼별 펜스 동기화(코드 수정 PR #2) |

## DirectX 12 프레임워크

`LabProject02`부터 다음 초기화 흐름을 직접 구성했습니다.

1. DXGI 팩토리와 Direct3D 12 장치 생성
2. Direct 명령 큐, 명령 할당자, 그래픽 명령 리스트 생성
3. 더블 버퍼 스왑 체인 생성
4. 렌더 타깃과 깊이·스텐실 서술자 힙 생성
5. 후면 버퍼용 RTV와 깊이 버퍼용 DSV 생성
6. 뷰포트와 시저 사각형 설정
7. 펜스를 이용한 CPU·GPU 동기화

렌더링 루프에서는 후면 버퍼를 `PRESENT` 상태에서 `RENDER_TARGET` 상태로 전환하고, 화면과 깊이 버퍼를 지운 뒤 다시 `PRESENT` 상태로 되돌려 명령 큐에 제출합니다.

하드웨어에서 요구하는 기능 수준을 지원하지 못할 경우 WARP 어댑터로 장치를 생성하는 대체 경로도 포함되어 있습니다.

## 3D 변환 실습

`LabProject02-1`은 DirectX 12 초기화 실습과 별도로, 3D 렌더링 파이프라인의 수학적 흐름을 작은 클래스로 나누어 구현한 프로젝트입니다.

- `CPoint3D`, `CVertex`, `CPolygon`, `CMesh`로 메시 데이터 구성
- `CCubeMesh`를 이용한 큐브 생성
- `CGameObject`의 위치와 회전을 이용한 월드 변환
- `CCamera`의 카메라·투영·화면 변환
- `CGraphicsPipeline`을 통한 모델 좌표의 화면 좌표 변환
- `CPlayer`와 카메라 연결
- `unique_ptr`, `shared_ptr`를 이용한 객체와 메시 수명 관리

## 프레임 루프 확장

### 프레임 타이머

`LabProject03`에서는 고정된 메시지 대기 방식 대신 `PeekMessage` 기반 루프에서 계속 `FrameAdvance()`를 호출합니다. 프레임마다 타이머를 갱신하고 계산한 FPS를 윈도우 제목에 표시합니다.

### 전체 화면 전환

`LabProject04`에서는 생성된 스왑 체인의 상태를 변경해 전체 화면 전환 과정을 실습했습니다. 윈도우 메시지는 게임 프레임워크로 전달하고, 렌더링은 메시지가 없을 때 계속 진행합니다.

### 프레임 동기화 확장

`main`의 `LabProject05`에는 Scene·셰이더 소스와 `MoveToNextFrame()` 구현이 누락되어 있었습니다. 코드 수정 PR #2에서는 같은 강의 계보의 공개 완성본을 교차 확인해 누락 파일을 복구하고, 씬 생성·렌더링·해제와 후면 버퍼별 펜스 값을 연결했습니다. 이 변경은 `Debug|x64` 빌드로 확인했으며 실제 삼각형 출력과 프레임 동기화 동작은 아직 실행 검증하지 않았습니다.

## 주요 코드

| 파일 | 역할 |
| --- | --- |
| `LabProject02/GameFramework.*` | DirectX 12 장치와 렌더링 기반 구조 |
| `LabProject02-1/Mesh.*` | 점, 정점, 폴리곤, 큐브 메시 |
| `LabProject02-1/GameObject.*` | 게임 오브젝트의 위치, 회전, 애니메이션 |
| `LabProject02-1/Camera.*` | 카메라, 투영, 화면 좌표 변환 |
| `LabProject02-1/GraphicsPipeline.*` | 월드 좌표에서 화면 좌표까지의 변환 연결 |
| `LabProject02-1/Scene.*` | 게임 오브젝트 생성, 업데이트, 렌더링 |
| `LabProject03/Timer.*` | 프레임 시간과 FPS 계산 |
| `LabProject05/Scene.*`, `Shaders.hlsl` | 루트 시그니처·PSO 생성과 `SV_VertexID` 삼각형 렌더링(코드 수정 PR #2) |

## 실행 환경

- Windows 10 또는 11
- Visual Studio 2022
- Desktop development with C++ 워크로드
- Windows 10/11 SDK
- DirectX 12를 지원하는 그래픽 장치 또는 WARP

```text
2025-3dgp-practice/
└─ LabProjects/
   └─ LabProjects.sln
```

솔루션을 연 뒤 실행할 프로젝트를 시작 프로젝트로 지정하고 `x64 Debug` 구성으로 빌드합니다.

## 현재 상태

2026-08-08에 Visual Studio 2022 Community 17.14의 MSBuild와 `Debug|x64` 구성으로 검증했습니다. `main` 기준에서는 `LabProject05`가 누락된 `Scene.h` 때문에 실패했으며, 별도 코드 브랜치 `agent/validate-3dgp-build`(`5985df3`)에서 최소 복구한 뒤 각 프로젝트를 개별 재빌드하고 전체 솔루션도 별도로 재빌드했습니다.

| 프로젝트 | 빌드 | 실행 | 확인 결과 |
| --- | --- | --- | --- |
| `LabProject00` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공 |
| `LabProject01` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공, 640×480 클라이언트 영역은 실측하지 못함 |
| `LabProject02` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공, Debug Layer 출력 미확인 |
| `LabProject02-1` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공, 좌표 계산 수정은 PR #2로 분리 |
| `LabProject03` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공, FPS 제목 표시는 실행 미확인 |
| `LabProject04` | **Build Passed** | **Runtime Not Tested** | 검증 브랜치 개별 빌드 성공, 전체 화면 전환은 실행 미확인 |
| `LabProject05` | **Build Passed** | **Runtime Not Tested** | `main`의 최초 오류 `C1083` 확인 후 PR #2에서 Scene·셰이더·펜스 연결을 복구해 실행 파일 생성 |

검증 브랜치에서는 전체 솔루션 재빌드도 성공했습니다. 실행 자동화 도구가 Windows 제어 프로세스를 시작하지 못해 실제 실행, 화면 캡처, DirectX 12 Debug Layer 출력 확인은 수행하지 않았습니다. 실행하지 않은 기능은 성공으로 표시하지 않았고, 검증되지 않은 대표 이미지는 추가하지 않았습니다.

상세 환경, 명령, 오류와 남은 문제는 [`docs/BUILD_VALIDATION.md`](./docs/BUILD_VALIDATION.md)에 기록했습니다. 확인된 `LabProject02-1` 계산 오류 두 건과 `LabProject05` 최소 복구는 [코드 수정 PR #2](https://github.com/douyun0623/2025-3dgp-practice/pull/2)에 분리했습니다.

이 저장소는 3D 게임 프로그래밍 수업의 단계별 실습 코드를 보관하기 위한 저장소입니다.
