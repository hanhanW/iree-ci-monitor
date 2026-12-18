# iree-ci-monitor

_Updated: 2026-12-17 21:30 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [2m06s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080964) | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | — | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [8m44s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080478) | [8m44s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080478) | — | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080713) | [8m02s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080352) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [1m45s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080337) | [7m50s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080851) | — | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080274) | [3m01s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080599) | — | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [41s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080373) | [41s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080373) | — | `shark55-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418649) | [23s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418870) | — | 6 |
| `macos-15` | github-hosted | 5 | 0 | — | — | 1 | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | — | 5 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417877) | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636789) | — | 6 |
| `ubuntu-24.04` | github-hosted | 32 | 0 | — | — | 3 | [2s](https://github.com/iree-org/iree/actions/runs/50222968973/job/154894667036) | [3s](https://github.com/iree-org/iree/actions/runs/50222968973/job/154899103301) | 0% (0/4) | 32 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417550) | [3s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636735) | — | 5 |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418590) | [1s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418590) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | [12m19s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080877) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | [11m17s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080360) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [8m44s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080478) | [8m44s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080478) | [8m44s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080478) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [8m02s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080352) | [8m02s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080352) | [8m02s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080352) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [7m50s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080851) | [7m50s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080851) | [7m50s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080851) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 1 | 0 | — | — | [3m01s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080599) | [3m01s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080599) | [3m01s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080599) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [2m06s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080964) | [2m06s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080964) | [2m06s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080964) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [1m45s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080337) | [1m45s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080337) | [1m45s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080337) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [41s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080373) | [41s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080373) | [41s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154633080373) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [23s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418870) | [23s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418870) | [23s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418870) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [21s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154623487518) | [21s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154623487518) | [21s](https://github.com/iree-org/iree/actions/runs/50099985677/job/154623487518) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | [15s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417805) | 1 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 1 | 0 | — | — | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417311) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | [14s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623417470) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418723) | [8s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418723) | [8s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418723) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418365) | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418365) | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418365) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418649) | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418649) | [7s](https://github.com/iree-org/iree/actions/runs/50099985614/job/154623418649) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636789) | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636789) | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636789) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636710) | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636710) | [5s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636710) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636788) | [4s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636788) | [4s](https://github.com/iree-org/iree/actions/runs/50229960339/job/154917636788) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 448 | 0% (1/448) |  | 9h02m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 379 | 0% (0/379) |  | 9h07m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
