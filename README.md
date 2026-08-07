# DirectX 12 3D Game Programming Practice

C++와 Win32 API, DirectX 12를 이용해 3D 게임 프로그래밍의 기초 구조를 단계별로 구현한 실습 저장소입니다.

윈도우 생성부터 Direct3D 장치 초기화, 스왑 체인과 명령 큐, 깊이 버퍼, GPU 동기화, 프레임 타이머까지 작은 프로젝트 단위로 나누어 학습했습니다. 별도 실습에서는 직접 만든 점·폴리곤·메시 구조와 카메라 변환을 이용해 3D 파이프라인의 흐름도 구현했습니다.

> C++ · Win32 API · DirectX 12 · DXGI · DirectXMath · Visual Studio 2022

## 실습 구성

모든 프로젝트는 [`LabProjects/LabProjects.sln`](./LabProjects/LabProjects.sln)에서 확인할 수 있습니다.

| 프로젝트 | 학습 내용 |
| --- | --- |
| [`LabProject00`](./LabProjects/LabProject00/) | Win32 애플리케이션 기본 구조와 메시지 루프 |
| [`LabProject01`](./LabProjects/LabProject01/) | 고정된 640×480 클라이언트 영역을 갖는 윈도우 생성 |
| [`LabProject02`](./LabProjects/LabProject02/) | DirectX 12 장치, 스왑 체인, 명령 큐와 리스트, RTV/DSV, 펜스 초기화 |
| [`LabProject02-1`](./LabProjects/LabProject02-1/) | 직접 만든 메시·게임 오브젝트·카메라를 이용한 3D 좌표 변환 실습 |
| [`LabProject03`](./LabProjects/LabProject03/) | 프레임 타이머와 FPS 표시를 포함한 연속 렌더링 루프 |
| [`LabProject04`](./LabProjects/LabProject04/) | 창 모드와 전체 화면 스왑 체인 상태 전환 |
| [`LabProject05`](./LabProjects/LabProject05/) | 씬 연결과 후면 버퍼별 펜스 값을 이용한 프레임 동기화 확장 |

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

`LabProject05`에서는 하나의 펜스 값 대신 각 후면 버퍼에 대응하는 펜스 값을 저장하는 구조와 `MoveToNextFrame()` 흐름을 추가했습니다. 씬 객체를 프레임워크에 연결하는 코드도 작성 중인 단계입니다.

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

README는 저장소의 소스 코드와 프로젝트 설정을 기준으로 작성했습니다. 아직 모든 프로젝트를 새 환경에서 일괄 빌드·실행 검증한 상태는 아닙니다.

특히 `LabProject05`는 `GameFramework.h`에서 `Scene.h`를 참조하지만 현재 저장소에는 해당 파일이 확인되지 않아, 실행 검증 과정에서 누락 파일 또는 프로젝트 구성을 먼저 점검해야 합니다.

이 저장소는 3D 게임 프로그래밍 수업의 단계별 실습 코드를 보관하기 위한 저장소입니다.
