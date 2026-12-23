# iree-ci-monitor

_Updated: 2026-12-23 05:57 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 6 | 0 | — | — | 0 | [4m48s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771867) | [37m20s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459772073) | 0% (0/4) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 6 | 0 | — | — | 1 | [18m52s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847155) | [35m58s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771871) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [20m21s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174014) | [34m52s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771479) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 3 | 0 | — | — | 0 | [4m02s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174105) | [32m54s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771684) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 6 | 0 | — | — | 1 | [14m04s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847151) | [30m13s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771926) | 0% (0/3) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 6 | 0 | — | — | 0 | [8m04s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771584) | [19m09s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771498) | 0% (0/4) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 3 | 1 | [22m42s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | 2026-12-23 05:56 PST | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493173908) | [3m43s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771732) | 0% (0/1) | `shark75-ci` |
| `azure-linux-scale` | ossci | 22 | 0 | — | — | 1 | [7s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454480049) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | 7% (1/15) | 22 |
| `ubuntu-24.04-arm` | github-hosted | 12 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621276) | [1m42s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479709) | 0% (0/6) | 12 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m24s](https://github.com/iree-org/iree/actions/runs/51296053038/job/158458942445) | [1m24s](https://github.com/iree-org/iree/actions/runs/51296053038/job/158458942445) | 0% (0/1) | 1 |
| `windows-2022` | github-hosted | 11 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619620862) | [1m09s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479585) | 0% (0/6) | 11 |
| `macos-15` | github-hosted | 12 | 0 | — | — | 0 | [30s](https://github.com/iree-org/iree/actions/runs/51304496344/job/158487756373) | [1m00s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479604) | 0% (0/7) | 12 |
| `ubuntu-latest` | github-hosted | 16 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51343187980/job/158619455835) | [19s](https://github.com/iree-org/iree/actions/runs/51299458521/job/158470500801) | 0% (0/7) | 16 |
| `ubuntu-24.04` | github-hosted | 86 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/51304496344/job/158487755610) | [3s](https://github.com/iree-org/iree/actions/runs/51333929211/job/158609330876) | 0% (0/45) | 82 |
| `azure-windows-scale` | ossci | 3 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622249) | [2s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454480197) | 0% (0/2) | 3 |
| `Linux,X64,iree-w7900` | self-hosted | 3 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [22m42s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | 2026-12-23 05:56 PST | `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | `main` | push |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 3 | 0 | — | — | [8m04s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493175051) | [37m20s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459772073) | [37m20s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459772073) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [21m19s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493175045) | [35m58s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771871) | [35m58s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771871) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 3 | 0 | — | — | [20m21s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174014) | [34m52s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771479) | [34m52s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771479) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 3 | 0 | — | — | [4m02s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174105) | [32m54s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771684) | [32m54s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771684) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [14m04s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847151) | [30m13s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771926) | [30m13s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771926) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 3 | 0 | — | — | [18m52s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625847155) | [25m38s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771421) | [25m38s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771421) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 3 | 0 | — | — | [16m37s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846750) | [22m43s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771457) | [22m43s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771457) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 3 | 1 | [22m42s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846463) | 2026-12-23 05:56 PST | [1s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493173908) | [3m43s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771732) | [3m43s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771732) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [9m54s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174042) | [19m09s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771498) | [19m09s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771498) | 2 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 3 | 0 | — | — | [8m04s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771584) | [14m53s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174443) | [14m53s](https://github.com/iree-org/iree/actions/runs/51304496395/job/158493174443) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 3 | 0 | — | — | [4m48s](https://github.com/iree-org/iree/actions/runs/51294678344/job/158459771867) | [6m34s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846968) | [6m34s](https://github.com/iree-org/iree/actions/runs/51343189034/job/158625846968) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 2 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51304496344/job/158487756558) | [3m22s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622186) | [3m22s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622186) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 3 | 0 | — | — | [1m30s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454480546) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | [3m20s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622447) | 3 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454480049) | [3m09s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622370) | [3m09s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619622370) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 3 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621425) | [2m18s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479610) | [2m18s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479610) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 3 | 0 | — | — | [43s](https://github.com/iree-org/iree/actions/runs/51304496344/job/158487756462) | [1m45s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479702) | [1m45s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479702) | 3 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 3 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621136) | [1m42s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479709) | [1m42s](https://github.com/iree-org/iree/actions/runs/51294678805/job/158454479709) | 3 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 3 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/51304496344/job/158487756380) | [1m33s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621790) | [1m33s](https://github.com/iree-org/iree/actions/runs/51343188904/job/158619621790) | 3 |
| `.github/workflows/ci_linux_x64_clang_tsan.yml` | linux_x64_clang_tsan | `azure-linux-scale` | 1 | 0 | — | — | [1m25s](https://github.com/iree-org/iree/actions/runs/51296040133/job/158458898599) | [1m25s](https://github.com/iree-org/iree/actions/runs/51296040133/job/158458898599) | [1m25s](https://github.com/iree-org/iree/actions/runs/51296040133/job/158458898599) | 1 |
| `.github/workflows/ci_linux_arm64_clang.yml` | linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [1m24s](https://github.com/iree-org/iree/actions/runs/51296053038/job/158458942445) | [1m24s](https://github.com/iree-org/iree/actions/runs/51296053038/job/158458942445) | [1m24s](https://github.com/iree-org/iree/actions/runs/51296053038/job/158458942445) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 439 | 0% (0/438) | yes | running |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 530 | 0% (0/529) | yes | running |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
