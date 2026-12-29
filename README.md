# iree-ci-monitor

_Updated: 2026-12-28 23:17 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [2m01s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762803) | [15m12s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762355) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [3m52s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762292) | [14m23s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762565) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [4m15s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762391) | [10m14s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762508) | — | `shark75-ci` |
| `macos-15` | github-hosted | 6 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061952647) | [10m03s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953059) | — | 6 |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762259) | [9m35s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762619) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [2m56s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762320) | [2m56s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762320) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [2m32s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762354) | [2m32s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762354) | — | `shark55-ci` |
| `azure-linux-scale` | ossci | 8 | 0 | — | — | 0 | [1m59s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953767) | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953329) | — | 8 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m25s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953285) | [1m25s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953285) | — | 1 |
| `ubuntu-latest` | github-hosted | 3 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/52392124738/job/162059072498) | [22s](https://github.com/iree-org/iree/actions/runs/52391588480/job/162057251572) | 0% (0/3) | 3 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061952890) | [4s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541689) | — | 6 |
| `ubuntu-24.04` | github-hosted | 37 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953629) | [3s](https://github.com/iree-org/iree/actions/runs/52430385838/job/162188076655) | 0% (0/4) | 36 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061952918) | [3s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541661) | — | 5 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953541) | [1s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953541) | — | 1 |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762306) | [1s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762306) | — | `shark75-ci` |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [15m12s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762355) | [15m12s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762355) | [15m12s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762355) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [14m23s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762565) | [14m23s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762565) | [14m23s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762565) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [10m14s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762508) | [10m14s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762508) | [10m14s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762508) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [10m03s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953059) | [10m03s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953059) | [10m03s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953059) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [9m35s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762619) | [9m35s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762619) | [9m35s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762619) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [4m15s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762391) | [4m15s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762391) | [4m15s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762391) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [3m52s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762292) | [3m52s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762292) | [3m52s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762292) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [2m56s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762320) | [2m56s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762320) | [2m56s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762320) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [2m32s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762354) | [2m32s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762354) | [2m32s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762354) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953082) | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953082) | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953082) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_tsan / linux_x64_clang_tsan | `azure-linux-scale` | 1 | 0 | — | — | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953329) | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953329) | [2m24s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953329) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [2m02s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953050) | [2m02s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953050) | [2m02s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953050) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [2m01s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762803) | [2m01s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762803) | [2m01s](https://github.com/iree-org/iree/actions/runs/52392913664/job/162066762803) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 1 | 0 | — | — | [1m59s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953767) | [1m59s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953767) | [1m59s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953767) | 1 |
| `.github/workflows/ci.yml` | linux_arm64_clang / linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [1m25s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953285) | [1m25s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953285) | [1m25s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953285) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [1m06s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953364) | [1m06s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953364) | [1m06s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953364) | 1 |
| `dynamic/dependabot/dependabot-updates` | Dependabot | `ubuntu-latest` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/52392124738/job/162059072498) | [22s](https://github.com/iree-org/iree/actions/runs/52391588480/job/162057251572) | [22s](https://github.com/iree-org/iree/actions/runs/52391588480/job/162057251572) | 3 |
| `.github/workflows/candidate_release.yml` | Build / macos :: Build py-compiler-pkg Package | `macos-15` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541671) | [6s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541671) | [6s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541671) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [6s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953467) | [6s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953467) | [6s](https://github.com/iree-org/iree/actions/runs/52392913697/job/162061953467) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541684) | [4s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541684) | [4s](https://github.com/iree-org/iree/actions/runs/52454881083/job/162288541684) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 218 | 0% (0/218) |  | 8h58m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 177 | 0% (0/177) |  | 9h07m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
