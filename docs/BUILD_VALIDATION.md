# Build and Runtime Validation

Validation date: 2026-08-08 (KST)

This report separates confirmed build results from runtime behavior. No feature is marked as executed unless it was actually observed.

## Validated revisions

- Baseline: `main` at `35aed7c0c54c3ff8b8915fb063ba2a52039351af`
- Focused code-fix branch: `agent/validate-3dgp-build` at `6075a08a2d7d7b9715365b7cd44477c47eb93307`
- Documentation branch: `agent/portfolio-readme-3dgp-practice`
- Code fixes are isolated in [PR #2](https://github.com/douyun0623/2025-3dgp-practice/pull/2); this document remains in README PR #1.

The focused branch changes only two `LabProject02-1` calculations. Build pass/fail results were otherwise identical to the baseline.

## Environment

- Windows 11
- Visual Studio 2022 Community 17.14.25
- MSBuild 17.14.40.60911 (`amd64`)
- Platform toolset `v143`, MSVC 14.38.33130
- Windows SDK 10.0.26100.0
- `Debug|x64`
- DirectX 12 runtime and Graphics Tools / D3D12 Debug Layer installed

The Codex host exposed both `Path` and `PATH`, which prevented Developer PowerShell and the compiler child process from starting normally. The build shell removed the duplicate process-local entry and invoked the absolute `amd64\MSBuild.exe` path. A stale `mspdbsrv.exe` was also stopped once after it locked linker PDB output. Neither workaround changed repository files.

## Commands

Each project was rebuilt individually by replacing the project name in this command:

```powershell
$msbuild = 'C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\amd64\MSBuild.exe'

& $msbuild '.\LabProjects\LabProject00\LabProject00.vcxproj' `
  /t:Rebuild `
  /p:Configuration=Debug `
  /p:Platform=x64 `
  /p:PreferredToolArchitecture=x64 `
  /m:1 /nologo /v:minimal
```

The complete solution was rebuilt separately:

```powershell
& $msbuild '.\LabProjects\LabProjects.sln' `
  /t:Rebuild `
  /p:Configuration=Debug `
  /p:Platform=x64 `
  /p:PreferredToolArchitecture=x64 `
  /m:1 /nologo /v:minimal
```

## Results

| Project | Build | Runtime | Evidence and limits |
| --- | --- | --- | --- |
| `LabProject00` | **Build Passed** | **Runtime Not Tested** | Executable produced; window creation and close were not observed. |
| `LabProject01` | **Build Passed** | **Runtime Not Tested** | Executable produced; 640×480 client size was not measured. |
| `LabProject02` | **Build Passed** | **Runtime Not Tested** | Executable produced; device, swap chain, RTV/DSV, fence, presentation, and Debug Layer output were not observed at runtime. |
| `LabProject02-1` | **Build Passed** | **Runtime Not Tested** | Executable produced on both baseline and focused-fix branches; the fixes did not affect build status. Cube rendering and controls were not observed. |
| `LabProject03` | **Build Passed** | **Runtime Not Tested** | Executable produced; continuous frames and FPS title updates were not observed. |
| `LabProject04` | **Build Passed** | **Runtime Not Tested** | Executable produced; windowed/fullscreen transition was not observed. |
| `LabProject05` | **Build Failed** | **Runtime Not Tested** | First error: missing `Scene.h`; no current executable was produced. |

The solution rebuild failed at the same `LabProject05` error after the other six projects built successfully.

### First build error

```text
LabProjects\LabProject05\GameFramework.h(3,10): error C1083:
Cannot open include file: 'Scene.h': No such file or directory
```

`LabProject02`, `LabProject03`, and `LabProject04` also emit warning `C4715` because `wWinMain` does not return a value on every control path. The warning does not fail the current build.

## Focused source findings

### LabProject02-1

Two confirmed calculation defects were fixed only on the separate code branch:

- `CGameObject::Move(x, y, z)` added `z` to `m_fyPosition`; it now updates `m_fzPosition`.
- `CCamera::m_fAspectRatio` evaluated `640 / 480` as integer division; the numerator is now converted to `float`.

The normal demo path later recalculates the aspect ratio in `SetViewport`, so the initializer defect is latent in that path. Runtime behavior remains untested.

### LabProject01

The window class owns a menu, but `AdjustWindowRect` is called with `FALSE` for the menu flag. The source therefore does not by itself prove a 640×480 client area. A runtime `GetClientRect` measurement is still required.

### LabProject05

Git history, all available refs, and other projects contain no compatible original `LabProject05/Scene.h` or `Scene.cpp`. `LabProject02-1/Scene.*` uses an incompatible GDI/camera interface and was not copied.

The bundled `따라하기(06).pdf` describes the intended Scene, shader, and synchronization changes, but it does not contain byte-complete original project files or exact project XML. A PDF-based reconstruction was therefore not retained under the rule that Scene code must come from an exact existing source.

Additional static blockers remain behind the first missing-header error:

- `GameFramework.h` declares `m_nFenceValues[]`, while `GameFramework.cpp` still references undeclared `m_nFenceValue`.
- `MoveToNextFrame()` is declared but has no definition or call.
- The Scene pointer is assigned `NULL` but never instantiated or used.
- The intended shader file is also absent.

## HRESULT handling

DirectX 12 initialization failure handling is not sufficient for a robust application. Most HRESULTs are assigned and then ignored, and several calls discard the result entirely. Important unchecked paths include:

- DXGI factory, adapter, WARP device, MSAA query, fence, and event creation
- command queue, allocator, list, and initial `Close`
- swap chain, descriptor heaps, back-buffer `GetBuffer`, and depth resource creation
- command-list `Reset`/`Close`, queue `Signal`, `SetEventOnCompletion`, and `Present`/`Present1`
- fullscreen state, resize target, and resize buffers

`OnCreate()` always returns `true`, and its callers ignore the return value. A failed `Signal` or `SetEventOnCompletion` can still lead to an infinite wait. No broad HRESULT refactor was made because it falls outside the requested minimal-fix scope.

## Runtime and Debug Layer status

The machine has `d3d12sdklayers.dll`, `dxgidebug.dll`, and the Graphics Tools capability installed. The Debug builds attempt `D3D12GetDebugInterface` and enable the layer when that call succeeds.

Actual applications were not launched. The approved Windows automation runtime failed before enumerating any window because its helper process could not start:

```text
Error: spawn EPERM
```

Consequently:

- all projects remain **Runtime Not Tested**;
- no DirectX 12 Debug Layer output was captured;
- no runtime screenshot was created under `docs/images/`;
- no fullscreen transition, FPS update, cube render, client-area size, or clean shutdown is claimed.

## Remaining work

1. Restore a working Windows UI automation session or run the executables manually under Visual Studio.
2. Capture one bounded window screenshot for each executable project.
3. Measure `LabProject01` with `GetClientRect`.
4. Run DirectX projects under a debugger and record Debug Layer messages.
5. Verify `LabProject02-1` movement and camera transforms after PR #2.
6. Locate byte-complete original LabProject05 Scene/shader sources before restoring that project.
