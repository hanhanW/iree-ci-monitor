# iree-ci-monitor

_Updated: 2026-12-24 22:14 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [18m42s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771407) | [18m42s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771407) | — | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [17m24s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771729) | [17m24s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771729) | — | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [10m48s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772073) | [15m50s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772194) | — | `shark55-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [5m05s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772095) | [15m01s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772121) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [10m38s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772024) | [11m27s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772017) | — | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771419) | [9m06s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771788) | — | `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166961) | [2m48s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166972) | — | 6 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166658) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765312) | — | 6 |
| `ubuntu-24.04` | github-hosted | 33 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159779880448) | [3s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765229) | 0% (0/4) | 33 |
| `macos-15` | github-hosted | 5 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166750) | [3s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765311) | — | 5 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765396) | [3s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765388) | — | 5 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755167000) | [1s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755167000) | — | 1 |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771810) | [1s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771810) | — | `shark55-ci` |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [18m42s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771407) | [18m42s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771407) | [18m42s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771407) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [17m24s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771729) | [17m24s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771729) | [17m24s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771729) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [15m50s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772194) | [15m50s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772194) | [15m50s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772194) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [15m01s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772121) | [15m01s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772121) | [15m01s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772121) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [11m27s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772017) | [11m27s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772017) | [11m27s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772017) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [10m48s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772073) | [10m48s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772073) | [10m48s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772073) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [10m38s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772024) | [10m38s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772024) | [10m38s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772024) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [9m06s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771788) | [9m06s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771788) | [9m06s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759771788) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [5m05s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772095) | [5m05s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772095) | [5m05s](https://github.com/iree-org/iree/actions/runs/51643692166/job/159759772095) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [2m48s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166972) | [2m48s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166972) | [2m48s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166972) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [2m46s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166800) | [2m46s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166800) | [2m46s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166800) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [2m08s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166989) | [2m08s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166989) | [2m08s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166989) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166961) | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166961) | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166961) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166822) | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166822) | [1m27s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166822) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765200) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765200) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765200) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765297) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765297) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765297) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765312) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765312) | [5s](https://github.com/iree-org/iree/actions/runs/51729695529/job/159915765312) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166600) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166600) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166600) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166564) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166564) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166564) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166658) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166658) | [5s](https://github.com/iree-org/iree/actions/runs/51643692185/job/159755166658) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 382 | 0% (0/382) |  | 6h57m ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 456 | 0% (0/456) |  | 7h02m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
