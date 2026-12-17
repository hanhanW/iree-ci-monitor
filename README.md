# iree-ci-monitor

_Updated: 2026-12-16 21:59 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,rdna3` | self-hosted | 3 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | 0 | [8m24s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776002) | [27m50s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776403) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [27m21s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775960) | [27m21s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775960) | — | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 2 | 0 | — | — | 0 | [15m00s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776182) | [26m25s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776616) | — | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 2 | 0 | — | — | 0 | [16m04s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776390) | [19m13s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776044) | — | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 1 | 0 | — | — | 0 | [8m30s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775625) | [8m30s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775625) | — | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 1 | 0 | — | — | 0 | [4m56s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776059) | [4m56s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776059) | — | `shark55-ci` |
| `azure-linux-scale` | ossci | 6 | 0 | — | — | 0 | [1m32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608857) | [1m55s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153793723114) | — | 6 |
| `ubuntu-24.04-arm` | github-hosted | 6 | 0 | — | — | 2 | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608770) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045624) | — | 6 |
| `macos-15` | github-hosted | 5 | 0 | — | — | 1 | [3s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045497) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608873) | — | 5 |
| `ubuntu-24.04` | github-hosted | 34 | 0 | — | — | 2 | [2s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153822503239) | [3s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775985) | 17% (1/6) | 34 |
| `ubuntu-latest` | github-hosted | 3 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49902572828/job/153793433991) | [3s](https://github.com/iree-org/iree/actions/runs/49902572828/job/153793434446) | — | 3 |
| `windows-2022` | github-hosted | 5 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608671) | [2s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045423) | — | 5 |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775925) | [2s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775961) | — | `shark55-ci`, `shark75-ci` |
| `azure-windows-scale` | ossci | 1 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608799) | [1s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608799) | — | 1 |
| `Linux,X64,iree-w7900` | self-hosted | 1 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `compiler-driver` | pull_request |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 2 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | [27m50s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776403) | [27m50s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776403) | [27m50s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776403) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 1 | 0 | — | — | [27m21s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775960) | [27m21s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775960) | [27m21s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775960) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [26m25s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776616) | [26m25s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776616) | [26m25s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776616) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [19m13s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776044) | [19m13s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776044) | [19m13s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776044) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 1 | 0 | — | — | [16m04s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776390) | [16m04s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776390) | [16m04s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776390) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 1 | 0 | — | — | [15m00s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776182) | [15m00s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776182) | [15m00s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776182) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 1 | 0 | — | — | [8m30s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775625) | [8m30s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775625) | [8m30s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801775625) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 1 | 0 | — | — | [8m24s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776002) | [8m24s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776002) | [8m24s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776002) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 1 | 0 | — | — | [4m56s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776059) | [4m56s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776059) | [4m56s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153801776059) | 1 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 1 | 0 | — | — | [1m55s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153793723114) | [1m55s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153793723114) | [1m55s](https://github.com/iree-org/iree/actions/runs/49902585137/job/153793723114) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 1 | 0 | — | — | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609146) | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609146) | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609146) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 1 | 0 | — | — | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609033) | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609033) | [1m33s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793609033) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 1 | 0 | — | — | [1m32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608857) | [1m32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608857) | [1m32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608857) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 1 | 0 | — | — | [32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608581) | [32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608581) | [32s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608581) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build main-dist-linux Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045624) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045624) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045624) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-compiler-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045427) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045427) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045427) | 1 |
| `.github/workflows/candidate_release.yml` | Build / linux-aarch64 :: Build py-runtime-pkg Package | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045441) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045441) | [4s](https://github.com/iree-org/iree/actions/runs/49981319456/job/154063045441) | 1 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04-arm | `ubuntu-24.04-arm` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608615) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608615) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608615) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608873) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608873) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608873) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 1 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608865) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608865) | [4s](https://github.com/iree-org/iree/actions/runs/49902584912/job/153793608865) | 1 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 416 | 0% (1/416) |  | 8h23m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 356 | 0% (0/356) |  | 8h24m ago |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
