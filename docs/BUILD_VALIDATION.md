# Build and Runtime Validation

This checklist is kept separate from the portfolio README so that repository documentation does not claim successful execution before it has been verified on Windows.

## Target environment

- Windows 10 or 11
- Visual Studio 2022
- Desktop development with C++ workload
- Windows 10/11 SDK
- `x64 Debug` configuration

## Static inspection result

| Project | Static status | Notes |
| --- | --- | --- |
| `LabProject00` | Ready for build check | Win32 application template |
| `LabProject01` | Ready for build check | Fixed 640×480 client-area window |
| `LabProject02` | Ready for build check | DirectX 12 device, swap chain, command objects, RTV/DSV, fence |
| `LabProject02-1` | Build and behavior check required | Custom mesh, camera, game object, and software transform pipeline |
| `LabProject03` | Ready for build check | DirectX 12 frame loop with timer and FPS caption |
| `LabProject04` | Ready for build check | Swap-chain fullscreen state transition |
| `LabProject05` | Known compile blocker | `GameFramework.h` includes `Scene.h`, but `Scene.h` and `Scene.cpp` are not present in this project snapshot |

## Code points to verify

### LabProject02-1

- `CGameObject::Move(float x, float y, float z)` currently adds `z` to `m_fyPosition` instead of `m_fzPosition`.
- `CCamera::m_fAspectRatio` is initialized from integer constants. Confirm that the intended value is calculated as floating point.
- Verify camera, projection, and screen transforms using an actual rendered cube.

### LabProject05

- Restore or recreate the missing `Scene.h` and implementation before attempting a full solution build.
- Confirm that the scene interface matches the calls made by `GameFramework.cpp`.
- Verify the per-back-buffer fence values and `MoveToNextFrame()` flow.

## Manual build procedure

1. Open `LabProjects/LabProjects.sln` in Visual Studio 2022.
2. Select `Debug` and `x64`.
3. Build each project individually before building the entire solution.
4. Record compiler and linker errors per project.
5. Apply code fixes on a separate branch from the README-only PR.
6. Rebuild after each focused fix.

## Runtime checks

| Project | Expected check |
| --- | --- |
| `LabProject00` | Window opens and closes normally |
| `LabProject01` | Client area is 640×480 |
| `LabProject02` | DirectX 12 window initializes and presents frames without debug-layer errors |
| `LabProject02-1` | Cube/object renders and camera movement/rotation behaves correctly |
| `LabProject03` | Frame loop continues and FPS appears in the window title |
| `LabProject04` | Fullscreen/windowed swap-chain transition works and exits cleanly |
| `LabProject05` | Scene renders and frame synchronization works after missing files are restored |

## Evidence to collect

- Build result for every project
- First compiler/linker error for failed projects
- DirectX debug-layer output
- One screenshot per working project, or representative screenshots for grouped stages
- Final commit SHA used for validation
