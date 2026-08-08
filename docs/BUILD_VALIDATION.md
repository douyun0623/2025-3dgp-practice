# Build and Runtime Validation

Validation date: 2026-08-08 (KST)

This report separates confirmed build results from runtime behavior. No feature is marked as executed unless it was actually observed.

## Validated revisions

- Baseline: `main` at `35aed7c0c54c3ff8b8915fb063ba2a52039351af`
- Focused code-fix branch: `agent/validate-3dgp-build` at `5985df3ab571dc1a0cbc7b6ce582d61dd2421a6d`
- Documentation branch: `agent/portfolio-readme-3dgp-practice`
- The two LabProject02-1 fixes and the validated LabProject05 recovery are isolated in [PR #2](https://github.com/douyun0623/2025-3dgp-practice/pull/2). This document remains in README PR #1.

On the baseline, projects 00 through 04 built and `LabProject05` failed at its first missing-header error. The focused branch contains the two `LabProject02-1` calculation fixes plus the minimal `LabProject05` recovery described below; all seven individual builds and the complete solution rebuild passed there.

## Environment

- Windows 11
- Visual Studio 2022 Community 17.14.25
- MSBuild 17.14.40.60911 (`amd64`)
- Platform toolset `v143`, MSVC 14.38.33130
- Windows SDK 10.0.26100.0
- `Debug|x64`
- DirectX 12 runtime and Graphics Tools / D3D12 Debug Layer installed

The Codex host exposed both `Path` and `PATH`, which prevented Developer PowerShell and the compiler child process from starting normally. The build shell normalized those duplicate process-local entries and invoked the absolute `amd64\MSBuild.exe` path. A stale `mspdbsrv.exe` was also stopped once during the baseline pass after it locked linker PDB output. Neither workaround changed repository files.

## Commands

Each project was rebuilt individually by replacing the project name in this command:

```powershell
$processEnvironment = [System.Environment]::GetEnvironmentVariables('Process')
$buildPath = ($processEnvironment.GetEnumerator() |
  Where-Object { $_.Key -ceq 'PATH' } |
  Select-Object -First 1).Value
[System.Environment]::SetEnvironmentVariable('PATH', $null, 'Process')
[System.Environment]::SetEnvironmentVariable('Path', $null, 'Process')
[System.Environment]::SetEnvironmentVariable('Path', $buildPath, 'Process')

$msbuild = 'C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\amd64\MSBuild.exe'

& $msbuild '.\LabProjects\LabProject00\LabProject00.vcxproj' `
  /t:Rebuild `
  /p:Configuration=Debug `
  /p:Platform=x64 `
  /p:PreferredToolArchitecture=x64 `
  /m:1 /nr:false /nologo /v:minimal
```

The complete solution was rebuilt separately:

```powershell
& $msbuild '.\LabProjects\LabProjects.sln' `
  /t:Rebuild `
  /p:Configuration=Debug `
  /p:Platform=x64 `
  /p:PreferredToolArchitecture=x64 `
  /m:1 /nr:false /nologo /v:minimal
```

The restored LabProject05 shader entry points were also compiled independently:

```powershell
$fxc = 'C:\Program Files (x86)\Windows Kits\10\bin\10.0.26100.0\x64\fxc.exe'
Push-Location '.\LabProjects\LabProject05'
& $fxc /nologo /T vs_5_1 /E VSMain /Fo LabProject05-VS.cso '.\Shaders.hlsl'
& $fxc /nologo /T ps_5_1 /E PSMain /Fo LabProject05-PS.cso '.\Shaders.hlsl'
Pop-Location
```

## Results

| Project | Build | Runtime | Evidence and limits |
| --- | --- | --- | --- |
| `LabProject00` | **Build Passed** | **Runtime Not Tested** | Focused-branch executable produced; window creation and close were not observed. |
| `LabProject01` | **Build Passed** | **Runtime Not Tested** | Focused-branch executable produced; 640×480 client size was not measured. |
| `LabProject02` | **Build Passed** | **Runtime Not Tested** | Focused-branch executable produced; device, swap chain, RTV/DSV, fence, presentation, and Debug Layer output were not observed at runtime. |
| `LabProject02-1` | **Build Passed** | **Runtime Not Tested** | Executable produced on both baseline and focused-fix branches; cube rendering and controls were not observed. |
| `LabProject03` | **Build Passed** | **Runtime Not Tested** | Focused-branch executable produced; continuous frames and FPS title updates were not observed. |
| `LabProject04` | **Build Passed** | **Runtime Not Tested** | Focused-branch executable produced; windowed/fullscreen transition was not observed. |
| `LabProject05` | **Build Passed** | **Runtime Not Tested** | Baseline first failed at missing `Scene.h`; after the focused-branch recovery, the individual rebuild produced `LabProject05.exe`, and both HLSL entry points compiled with FXC. Triangle rendering and per-back-buffer synchronization were not observed. |

The complete focused-branch solution rebuild also passed. This confirms compilation and linking only; it does not establish runtime behavior.

### Baseline first build error

```text
LabProjects\LabProject05\GameFramework.h(3,10): error C1083:
Cannot open include file: 'Scene.h': No such file or directory
```

After recovery, `LabProject02`, `LabProject03`, `LabProject04`, and `LabProject05` emit warning `C4715` because `wWinMain` does not return a value on every control path. The warning does not fail the current build and was not changed under the requested minimal-fix rule.

FXC emits warning `X4000` for `VSMain` because `output` has no fallback initialization outside vertex IDs 0 through 2. The current draw call requests exactly three vertices, but this was recorded rather than changed because shader runtime behavior remains untested.

## Focused source findings

### LabProject02-1

Two confirmed calculation defects were fixed only on the separate code branch:

- `CGameObject::Move(x, y, z)` added `z` to `m_fyPosition`; it now updates `m_fzPosition`.
- `CCamera::m_fAspectRatio` evaluated `640 / 480` as integer division; the numerator is now converted to `float`.

The normal demo path later recalculates the aspect ratio in `SetViewport`, so the initializer defect is latent in that path. Runtime behavior remains untested.

### LabProject01

The window class owns a menu, but `AdjustWindowRect` is called with `FALSE` for the menu flag. The source therefore does not by itself prove a 640×480 client area. A runtime `GetClientRect` measurement is still required.

### LabProject05

The target repository's Git history and refs contain no copy of the missing files, and `LabProject02-1/Scene.*` uses an incompatible GDI/camera interface. No Scene implementation was invented from the PDF alone.

A byte-complete same-course source was then located in [D4LGONA/2025_3DGP at `bc9a3c7d`](https://github.com/D4LGONA/2025_3DGP/commit/bc9a3c7da2022dba9ab240bb7b2bf26835956411). Its `LabProject05` framework is the closest public match to this repository, and the following three restored files are byte-identical to that commit:

- [`Scene.h`](https://github.com/D4LGONA/2025_3DGP/blob/bc9a3c7da2022dba9ab240bb7b2bf26835956411/%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0/LabProject05/Scene.h) — Git blob `adec9e867eb5d33e38a3c964104b8af71c69c033`
- [`Scene.cpp`](https://github.com/D4LGONA/2025_3DGP/blob/bc9a3c7da2022dba9ab240bb7b2bf26835956411/%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0/LabProject05/Scene.cpp) — Git blob `682cfc413b923b30ce98f4db71be5e83c33d5d4d`
- [`Shaders.hlsl`](https://github.com/D4LGONA/2025_3DGP/blob/bc9a3c7da2022dba9ab240bb7b2bf26835956411/%EB%94%B0%EB%9D%BC%ED%95%98%EA%B8%B0/LabProject05/Shaders.hlsl) — Git blob `3d5f3bc4abe323055df742d1d6b24b18fe451e01`

The Scene creates an empty root signature and graphics PSO, compiles `VSMain`/`PSMain`, and issues `DrawInstanced(3, 1, 0, 0)` for a yellow triangle. The same Scene/shader design was independently cross-checked against [SH4MDEL/2022_3DGP at `8dd16997`](https://github.com/SH4MDEL/2022_3DGP/tree/8dd16997df8ea03ec8db17cc08bb679e74839082/LabProjects/LabProject05).

Only the missing integration required by the current declarations was added around those files:

- register Scene and HLSL files in the Visual Studio project;
- initialize `m_nFenceValues[]` and replace the stale undeclared scalar use;
- create, animate, render, release, and delete `m_pScene`;
- define and call `MoveToNextFrame()` using the current back buffer's fence value.

The full source repository was not copied, because its unrelated framework edits and variable names differ. The focused result builds and links, but shader loading, triangle output, and fence behavior still require runtime observation. Two concrete runtime risks remain:

- `D3DCompileFromFile(L"Shaders.hlsl", ...)` uses a relative path and does not check its HRESULT; a different working directory can lead to a null shader blob dereference.
- The swap-chain setup can combine `FLIP_DISCARD` with 4× MSAA when reported available; swap-chain creation failure is unchecked, so this must be exercised on the target GPU before claiming runtime success.

## HRESULT handling

DirectX 12 initialization failure handling is not sufficient for a robust application. Most HRESULTs are assigned and then ignored, and several calls discard the result entirely. Important unchecked paths include:

- DXGI factory, adapter, WARP device, MSAA query, fence, and event creation
- command queue, allocator, list, and initial `Close`
- swap chain, descriptor heaps, back-buffer `GetBuffer`, and depth resource creation
- root-signature serialization/creation, HLSL compilation, and graphics PSO creation in the restored Scene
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
6. Run `LabProject05` with its project directory as the working directory, then verify shader loading, yellow-triangle output, and per-back-buffer fence progression.
