# iree-ci-monitor

_Updated: 2026-12-17 14:11 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 9 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | 0 | [19m36s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840008) | [43m21s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744063) | — | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 8 | 0 | — | — | 0 | [7m14s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839620) | [37m03s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743903) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 4 | 0 | — | — | 0 | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | [25m03s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839745) | — | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 4 | 0 | — | — | 0 | [12m51s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743721) | [22m31s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839246) | — | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 8 | 0 | — | — | 0 | [13m54s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839951) | [21m24s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744039) | — | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 8 | 0 | — | — | 0 | [5m52s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068804) | [17m19s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840155) | — | `shark55-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 4 | 0 | — | — | 0 | [10m31s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743767) | [11m40s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068754) | — | `shark55-ci` |
| `azure-linux-scale` | ossci | 30 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418649) | [1m55s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121253) | — | 28 |
| `macos-15` | github-hosted | 15 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50086232833/job/154420131573) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | — | 15 |
| `ubuntu-24.04-arm` | github-hosted | 15 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/50086232833/job/154420131379) | [5s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506119756) | — | 15 |
| `ubuntu-24.04` | github-hosted | 94 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080242) | [3s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068565) | — | 94 |
| `windows-2022` | github-hosted | 15 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417412) | [3s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506119402) | — | 15 |
| `ubuntu-latest` | github-hosted | 3 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/50092103294/job/154440752521) | [3s](https://github.com/iree-org/iree/actions/runs/50092103294/job/154440752694) | — | 3 |
| `azure-windows-scale` | ossci | 5 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418590) | [2s](https://github.com/iree-org/iree/actions/runs/50092109388/job/154440936569) | — | 5 |
| `Linux,X64,iree-w7900` | self-hosted | 4 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 5 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | [26m58s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840145) | [43m21s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744063) | [43m21s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744063) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 4 | 0 | — | — | [19m36s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840008) | [37m26s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743946) | [37m26s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743946) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 0 | — | — | [24m35s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839851) | [37m03s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743903) | [37m03s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743903) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 4 | 0 | — | — | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | [25m03s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839745) | [25m03s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839745) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 4 | 0 | — | — | [12m51s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743721) | [22m31s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839246) | [22m31s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839246) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [13m54s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839951) | [21m24s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744039) | [21m24s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744039) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 4 | 0 | — | — | [16m28s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512069043) | [20m08s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840055) | [20m08s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840055) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 4 | 0 | — | — | [7m14s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447839620) | [19m23s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743986) | [19m23s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743986) | 2 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 4 | 0 | — | — | [14m31s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428744051) | [17m19s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840155) | [17m19s](https://github.com/iree-org/iree/actions/runs/50092109553/job/154447840155) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 4 | 0 | — | — | [5m52s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068804) | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 4 | 0 | — | — | [10m31s](https://github.com/iree-org/iree/actions/runs/50086642536/job/154428743767) | [11m40s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068754) | [11m40s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154512068754) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 5 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/50086642709/job/154422159365) | [2m01s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121372) | [2m01s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121372) | 4 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 5 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/50092109388/job/154440936153) | [1m55s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121253) | [1m55s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121253) | 5 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 5 | 0 | — | — | [23s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418870) | [1m42s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121379) | [1m42s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121379) | 5 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 5 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/50092109388/job/154440936052) | [1m25s](https://github.com/iree-org/iree/actions/runs/50086232833/job/154420132901) | [1m25s](https://github.com/iree-org/iree/actions/runs/50086232833/job/154420132901) | 5 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 5 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418723) | [1m23s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121091) | [1m23s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506121091) | 5 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 5 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50110527042/job/154506092550) | [21s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154623487518) | [21s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154623487518) | 4 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 5 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/50086232833/job/154420131573) | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | 5 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 5 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50110526806/job/154506119389) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | 5 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 5 | 0 | — | — | [9s](https://github.com/iree-org/iree/actions/runs/50086642709/job/154422158909) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | 5 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 471 | 0% (1/471) |  | 1h42m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 400 | 0% (0/400) |  | 1h48m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
