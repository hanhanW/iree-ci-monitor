# iree-ci-monitor

_Updated: 2026-12-17 05:17 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 10 | 0 | — | — | 0 | [1h14m](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796126) | [2h31m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895200) | 0% (0/6) | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 5 | 0 | — | — | 0 | [1h09m](https://github.com/iree-org/iree/actions/runs/50011700299/job/154167958397) | [1h56m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895084) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 11 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | 0 | [40m29s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110252) | [1h36m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170381) | 0% (0/6) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 10 | 0 | — | — | 0 | [20m05s](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170575) | [1h04m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170462) | 0% (0/6) | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 5 | 0 | — | — | 0 | [56m33s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217795935) | [59m35s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110320) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 5 | 0 | — | — | 0 | [28m15s](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170345) | [48m15s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796264) | 0% (0/3) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 10 | 0 | — | — | 0 | [5m43s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110220) | [43m31s](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895051) | 0% (0/6) | `shark55-ci`, `shark75-ci` |
| `macos-15` | github-hosted | 18 | 0 | — | — | 1 | [4s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503413) | [2m27s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550323) | 0% (0/9) | 18 |
| `ubuntu-24.04-arm` | github-hosted | 18 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212502987) | [2m17s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550281) | 0% (0/9) | 18 |
| `windows-2022` | github-hosted | 17 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503165) | [2m04s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550102) | 0% (0/9) | 17 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [2m04s](https://github.com/iree-org/iree/actions/runs/50018831706/job/154186751238) | [2m04s](https://github.com/iree-org/iree/actions/runs/50018831706/job/154186751238) | 0% (0/1) | 1 |
| `azure-linux-scale` | ossci | 35 | 0 | — | — | 0 | [8s](https://github.com/iree-org/iree/actions/runs/50014497707/job/154172216140) | [1m26s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550497) | 9% (2/23) | 35 |
| `ubuntu-24.04` | github-hosted | 114 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/50026311858/job/154212354555) | [36s](https://github.com/iree-org/iree/actions/runs/50014497707/job/154172215580) | 6% (4/63) | 114 |
| `ubuntu-latest` | github-hosted | 18 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/50013735085/job/154169547994) | [15s](https://github.com/iree-org/iree/actions/runs/50013225105/job/154167914438) | 0% (0/9) | 18 |
| `azure-windows-scale` | ossci | 5 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503294) | [4s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550367) | 0% (0/3) | 5 |
| `Linux,X64,iree-w7900` | self-hosted | 5 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 5 | 0 | — | — | [1h44m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170388) | [2h31m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895200) | [2h31m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895200) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 5 | 0 | — | — | [1h14m](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796126) | [2h26m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895108) | [2h26m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895108) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 5 | 0 | — | — | [1h09m](https://github.com/iree-org/iree/actions/runs/50011700299/job/154167958397) | [1h56m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895084) | [1h56m](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895084) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 5 | 0 | — | — | [40m29s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110252) | [1h36m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170381) | [1h36m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170381) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 6 | 1 | [1h05m](https://github.com/iree-org/iree/actions/runs/49291851334/job/151669918633) | 2026-12-14 06:19 PST | [43m29s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796061) | [1h17m](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110479) | [1h17m](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110479) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 5 | 0 | — | — | [37m54s](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895187) | [1h04m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170462) | [1h04m](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170462) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 5 | 0 | — | — | [56m33s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217795935) | [59m35s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110320) | [59m35s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110320) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 5 | 0 | — | — | [28m15s](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170345) | [48m15s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796264) | [48m15s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796264) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 5 | 0 | — | — | [16m58s](https://github.com/iree-org/iree/actions/runs/50026311858/job/154218170202) | [43m31s](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895051) | [43m31s](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895051) | 2 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 5 | 0 | — | — | [14m55s](https://github.com/iree-org/iree/actions/runs/50014497581/job/154176895147) | [37m04s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796177) | [37m04s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796177) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 5 | 0 | — | — | [5m20s](https://github.com/iree-org/iree/actions/runs/50012300245/job/154170110315) | [25m32s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796074) | [25m32s](https://github.com/iree-org/iree/actions/runs/50026315051/job/154217796074) | 2 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 5 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50011700090/job/154162789385) | [2m41s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550290) | [2m41s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550290) | 5 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 5 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503245) | [2m27s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550323) | [2m27s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550323) | 5 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: console | `ubuntu-24.04-arm` | 5 | 0 | — | — | [5s](https://github.com/iree-org/iree/actions/runs/50011700090/job/154162789467) | [2m25s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550219) | [2m25s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550219) | 5 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04 | `ubuntu-24.04` | 5 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50011700090/job/154162789389) | [2m17s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550136) | [2m17s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550136) | 5 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 5 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503148) | [2m17s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550281) | [2m17s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550281) | 5 |
| `.github/workflows/ci.yml` | runtime_tracing :: windows-2022 :: tracy | `windows-2022` | 5 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503528) | [2m07s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550304) | [2m07s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550304) | 5 |
| `.github/workflows/ci.yml` | runtime :: windows-2022 | `windows-2022` | 5 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50014497707/job/154172215719) | [2m04s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550102) | [2m04s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550102) | 5 |
| `.github/workflows/ci_linux_arm64_clang.yml` | linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [2m04s](https://github.com/iree-org/iree/actions/runs/50018831706/job/154186751238) | [2m04s](https://github.com/iree-org/iree/actions/runs/50018831706/job/154186751238) | [2m04s](https://github.com/iree-org/iree/actions/runs/50018831706/job/154186751238) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 5 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/50026314940/job/154212503217) | [2m00s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550171) | [2m00s](https://github.com/iree-org/iree/actions/runs/50026311541/job/154212550171) | 5 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 448 | 0% (1/448) |  | 1h15m ago |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 379 | 0% (0/379) |  | 1h53m ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 2h31m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 1h56m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 1h04m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 1h36m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
