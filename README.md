# iree-ci-monitor

_Updated: 2026-12-05 12:35 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [35m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728413) | [35m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728413) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [30m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728530) | [30m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728530) | — | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [23m37s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728364) | [27m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728409) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [14m19s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728418) | [25m01s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728423) | — | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [8m54s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728365) | [18m42s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728440) | — | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728355) | [7m13s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728293) | — | `shark55-ci`, `shark75-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819541) | [1m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145767829805) | — | 6 |
| `ubuntu-24.04-arm` | github-hosted | 3 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819391) | [18s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819333) | — | 3 |
| `ubuntu-24.04` | github-hosted | 21 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47550159390/job/145767762707) | [3s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145782933384) | 0% (0/1) | 21 |
| `ubuntu-latest` | github-hosted | 6 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47528712836/job/145700912612) | [3s](https://github.com/iree-org/iree/actions/runs/47528713076/job/145700964022) | — | 6 |
| `macos-15` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819366) | [2s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819369) | — | 3 |
| `windows-2022` | github-hosted | 3 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819351) | [1s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819385) | — | 3 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819572) | [1s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819572) | — | 1 |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728233) | [1s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728233) | — | `shark75-ci` |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [35m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728413) | [35m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728413) | [35m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728413) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [30m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728530) | [30m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728530) | [30m24s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728530) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [27m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728409) | [27m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728409) | [27m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728409) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [25m01s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728423) | [25m01s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728423) | [25m01s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728423) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 1 | 0 | — | — | [23m37s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728364) | [23m37s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728364) | [23m37s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728364) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [18m42s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728440) | [18m42s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728440) | [18m42s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728440) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [14m19s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728418) | [14m19s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728418) | [14m19s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728418) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [8m54s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728365) | [8m54s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728365) | [8m54s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728365) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [7m13s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728293) | [7m13s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728293) | [7m13s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728293) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [1m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145767829805) | [1m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145767829805) | [1m51s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145767829805) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 1 | 0 | — | — | [18s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819333) | [18s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819333) | [18s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819333) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819487) | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819487) | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819487) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819715) | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819715) | [8s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819715) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819541) | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819541) | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819541) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819504) | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819504) | [7s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819504) | 1 |
| `.github/workflows/pkgci.yml` | Test TensorFlow / Linux (x86_64) | `ubuntu-24.04` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728446) | [7s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728446) | [7s](https://github.com/iree-org/iree/actions/runs/47550159509/job/145770728446) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819199) | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819199) | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819199) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819391) | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819391) | [4s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145767819391) | 1 |
| `.github/workflows/ci.yml` | ci_summary / summary | `ubuntu-24.04` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145782933384) | [3s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145782933384) | [3s](https://github.com/iree-org/iree/actions/runs/47550159366/job/145782933384) | 1 |
| `dynamic/pages/pages-build-deployment` | deploy | `ubuntu-latest` | 1 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/47528713076/job/145700964022) | [3s](https://github.com/iree-org/iree/actions/runs/47528713076/job/145700964022) | [3s](https://github.com/iree-org/iree/actions/runs/47528713076/job/145700964022) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 25 | 0% (0/25) |  | 1h56m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 19 | 0% (0/19) |  | 1h59m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
