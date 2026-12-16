# iree-ci-monitor

_Updated: 2026-12-16 00:39 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1201` | self-hosted | 6 | 4 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917980) | 2026-12-16 00:38 PST | 1 | [3m44s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745348) | [6m57s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745159) | 0% (0/1) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 7 | 4 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | 1 | [3m55s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917890) | [6m21s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745107) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 6 | 5 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745213) | 2026-12-16 00:38 PST | 0 | [3m24s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745324) | [3m24s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745324) | 0% (0/1) | `shark55-ci` |
| `macos-15` | github-hosted | 11 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/49723965953/job/153174235403) | [2m23s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094055) | 0% (0/9) | 11 |
| `windows-2022` | github-hosted | 11 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503052) | [2m20s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270093949) | 0% (0/9) | 11 |
| `ubuntu-24.04` | github-hosted | 62 | 0 | — | — | 8 | [3s](https://github.com/iree-org/iree/actions/runs/49716372387/job/153148976808) | [2m02s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745291) | 0% (0/48) | 62 |
| `azure-linux-scale` | ossci | 21 | 0 | — | — | 9 | [58s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094478) | [1m23s](https://github.com/iree-org/iree/actions/runs/49751572706/job/153264131631) | 0% (0/12) | 21 |
| `ubuntu-24.04-arm` | github-hosted | 12 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503130) | [1m14s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094163) | 0% (0/9) | 12 |
| `ubuntu-latest` | github-hosted | 9 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/49751570460/job/153264017056) | [43s](https://github.com/iree-org/iree/actions/runs/49753001106/job/153268771390) | 0% (0/9) | 9 |
| `azure-windows-scale` | ossci | 3 | 0 | — | — | 2 | [1s](https://github.com/iree-org/iree/actions/runs/49751572706/job/153264131960) | [1s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094496) | 0% (0/1) | 3 |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 3 | 2 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917851) | 2026-12-16 00:38 PST | 0 | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745077) | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745077) | 0% (0/1) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 6 | 6 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745081) | 2026-12-16 00:38 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,iree-r9700` | self-hosted | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745069) | 2026-12-16 00:38 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745178) | 2026-12-16 00:38 PST | 0 | 0s | 0s | — | 0 |
| `Linux,X64,iree-w7900` | self-hosted | 3 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `compiler-driver` | pull_request |
| [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745069) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |
| [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745081) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | `main` | push |
| [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745178) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `main` | push |
| [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745213) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `main` | push |
| [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745347) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917570) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917777) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917851) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917854) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917879) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917911) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917980) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273918032) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `main` | push |
| [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273918086) | 2026-12-16 00:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `main` | push |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 4 | 3 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745366) | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745366) | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745366) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745069) | 2026-12-16 00:38 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745178) | 2026-12-16 00:38 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745081) | 2026-12-16 00:38 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745213) | 2026-12-16 00:38 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 3 | [13m54s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745347) | 2026-12-16 00:38 PST | 0s | 0s | 0s | 0 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 3 | 2 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917980) | 2026-12-16 00:38 PST | [6m57s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745159) | [6m57s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745159) | [6m57s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745159) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 3 | 1 | [3m15s](https://github.com/iree-org/iree/actions/runs/49753003426/job/153274858169) | 2026-12-16 00:38 PST | [3m55s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917890) | [6m21s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745107) | [6m21s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745107) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 3 | 2 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273917851) | 2026-12-16 00:38 PST | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745077) | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745077) | [1s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745077) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 3 | 2 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273918172) | 2026-12-16 00:38 PST | [3m24s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745324) | [3m24s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745324) | [3m24s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745324) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 3 | 2 | [4m52s](https://github.com/iree-org/iree/actions/runs/49752876973/job/153273918032) | 2026-12-16 00:38 PST | [3m44s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745348) | [3m44s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745348) | [3m44s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745348) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 3 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/49751572706/job/153264131654) | [2m26s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094034) | [2m26s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094034) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503195) | [2m23s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094055) | [2m23s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094055) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503173) | [2m21s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094078) | [2m21s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094078) | 3 |
| `.github/workflows/ci.yml` | runtime :: windows-2022 | `windows-2022` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503052) | [2m20s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270093949) | [2m20s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270093949) | 3 |
| `.github/workflows/pkgci.yml` | Test PJRT plugin / Build and test (ubuntu-24.04, cpu) | `ubuntu-24.04` | 3 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49753003426/job/153274858204) | [2m12s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745331) | [2m12s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745331) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: windows-2022 :: console | `windows-2022` | 3 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268503193) | [2m07s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094095) | [2m07s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153270094095) | 3 |
| `.github/workflows/ci.yml` | setup / setup | `ubuntu-24.04` | 3 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49752876803/job/153268339664) | [2m06s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153268770210) | [2m06s](https://github.com/iree-org/iree/actions/runs/49753003422/job/153268770210) | 3 |
| `.github/workflows/pkgci.yml` | Test PJRT plugin / Build and test (ubuntu-24.04, cuda) | `ubuntu-24.04` | 3 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49753003426/job/153274858256) | [2m02s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745291) | [2m02s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745291) | 3 |
| `.github/workflows/pkgci.yml` | Unit Test / Linux (x86_64) | `ubuntu-24.04` | 3 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/49753003426/job/153274857907) | [1m59s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745200) | [1m59s](https://github.com/iree-org/iree/actions/runs/49751572689/job/153268745200) | 3 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 508 | 0% (1/507) | yes | running |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 429 | 0% (2/428) | yes | running |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
