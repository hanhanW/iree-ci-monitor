# iree-ci-monitor

_Updated: 2026-12-29 12:04 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1100` | self-hosted | 24 | 0 | — | — | 0 | [1h02m](https://github.com/iree-org/iree/actions/runs/52565772119/job/162659692791) | [2h09m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700363) | 0% (0/10) | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 24 | 0 | — | — | 0 | [48m39s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449962) | [1h43m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700590) | 0% (0/10) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 24 | 0 | — | — | 0 | [1h00m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700369) | [1h37m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662450038) | 0% (0/10) | `shark55-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 12 | 0 | — | — | 0 | [42m43s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700197) | [1h15m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449637) | 0% (0/5) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 12 | 0 | — | — | 0 | [15m19s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015873) | [1h12m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700332) | 0% (0/5) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 24 | 0 | — | — | 0 | [24m44s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015831) | [56m52s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700316) | 0% (0/10) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 12 | 0 | — | — | 0 | [26m51s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015924) | [43m51s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449762) | 0% (0/5) | `shark75-ci` |
| `macos-15` | github-hosted | 36 | 0 | — | — | 0 | [31s](https://github.com/iree-org/iree/actions/runs/52570057671/job/162659617109) | [6m17s](https://github.com/iree-org/iree/actions/runs/52561133475/job/162629033034) | 0% (0/15) | 36 |
| `azure-linux-scale` | ossci | 79 | 0 | — | — | 0 | [1m17s](https://github.com/iree-org/iree/actions/runs/52554967626/job/162626633037) | [2m50s](https://github.com/iree-org/iree/actions/runs/52546127162/job/162576339841) | 0% (0/36) | 79 |
| `ubuntu-24.04-arm` | github-hosted | 36 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/52554190042/job/162606658543) | [2m16s](https://github.com/iree-org/iree/actions/runs/52561133475/job/162629032976) | 0% (0/15) | 36 |
| `ubuntu-latest` | github-hosted | 24 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/52546119290/job/162576173599) | [1m53s](https://github.com/iree-org/iree/actions/runs/52534925723/job/162537636201) | 0% (0/15) | 24 |
| `ubuntu-24.04` | github-hosted | 261 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/52570057798/job/162665121460) | [1m32s](https://github.com/iree-org/iree/actions/runs/52561133475/job/162661035487) | 0% (0/102) | 257 |
| `windows-2022` | github-hosted | 36 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540327) | [1m21s](https://github.com/iree-org/iree/actions/runs/52534926774/job/162538032232) | 0% (0/15) | 36 |
| `azure-windows-scale` | ossci | 12 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/52561133475/job/162629033474) | [2s](https://github.com/iree-org/iree/actions/runs/52564160200/job/162639076016) | 0% (0/5) | 12 |
| `Linux,X64,iree-w7900` | self-hosted | 12 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

_No queued jobs observed._

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 12 | 0 | — | — | [56m50s](https://github.com/iree-org/iree/actions/runs/52565772119/job/162659692848) | [2h41m](https://github.com/iree-org/iree/actions/runs/52530094688/job/162526936071) | [2h41m](https://github.com/iree-org/iree/actions/runs/52530094688/job/162526936071) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 12 | 0 | — | — | [1h11m](https://github.com/iree-org/iree/actions/runs/52564160192/job/162660946769) | [2h01m](https://github.com/iree-org/iree/actions/runs/52554967626/job/162632727953) | [2h01m](https://github.com/iree-org/iree/actions/runs/52554967626/job/162632727953) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 12 | 0 | — | — | [1h01m](https://github.com/iree-org/iree/actions/runs/52546127245/job/162590059730) | [1h59m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700649) | [1h59m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700649) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 12 | 0 | — | — | [48m39s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449962) | [1h52m](https://github.com/iree-org/iree/actions/runs/52554967626/job/162632727721) | [1h52m](https://github.com/iree-org/iree/actions/runs/52554967626/job/162632727721) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 12 | 0 | — | — | [41m18s](https://github.com/iree-org/iree/actions/runs/52554967626/job/162632727804) | [1h43m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700590) | [1h43m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700590) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 12 | 0 | — | — | [1h00m](https://github.com/iree-org/iree/actions/runs/52570057798/job/162665121697) | [1h36m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662450378) | [1h36m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662450378) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 12 | 0 | — | — | [42m43s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700197) | [1h15m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449637) | [1h15m](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449637) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 12 | 0 | — | — | [15m19s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015873) | [1h12m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700332) | [1h12m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700332) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 12 | 0 | — | — | [27m24s](https://github.com/iree-org/iree/actions/runs/52565772119/job/162659692755) | [1h05m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700242) | [1h05m](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700242) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 12 | 0 | — | — | [24m44s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015831) | [56m52s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700316) | [56m52s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700316) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 12 | 0 | — | — | [26m51s](https://github.com/iree-org/iree/actions/runs/52561133465/job/162635015924) | [43m51s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449762) | [43m51s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162662449762) | 1 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: console | `macos-15` | 12 | 0 | — | — | [8s](https://github.com/iree-org/iree/actions/runs/52564160200/job/162639075540) | [10m14s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540332) | [10m14s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540332) | 12 |
| `.github/workflows/ci.yml` | runtime_tracing :: macos-15 :: tracy | `macos-15` | 12 | 0 | — | — | [48s](https://github.com/iree-org/iree/actions/runs/52564160200/job/162639075720) | [8m23s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540279) | [8m23s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540279) | 12 |
| `.github/workflows/ci.yml` | runtime :: macos-15 | `macos-15` | 12 | 0 | — | — | [31s](https://github.com/iree-org/iree/actions/runs/52570057671/job/162659617109) | [6m15s](https://github.com/iree-org/iree/actions/runs/52554967734/job/162626540111) | [6m17s](https://github.com/iree-org/iree/actions/runs/52561133475/job/162629032707) | 12 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 12 | 0 | — | — | [1m31s](https://github.com/iree-org/iree/actions/runs/52530094507/job/162521135604) | [4m06s](https://github.com/iree-org/iree/actions/runs/52546127162/job/162576339723) | [4m06s](https://github.com/iree-org/iree/actions/runs/52546127162/job/162576339723) | 12 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: cpu_llvm_sync_O2 | `ubuntu-24.04` | 12 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/52587689078/job/162728289933) | [3m29s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700677) | [3m29s](https://github.com/iree-org/iree/actions/runs/52534926878/job/162541700677) | 12 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04-arm :: tracy | `ubuntu-24.04-arm` | 12 | 0 | — | — | [4s](https://github.com/iree-org/iree/actions/runs/52587689086/job/162720842657) | [3m24s](https://github.com/iree-org/iree/actions/runs/52534926774/job/162538032557) | [3m24s](https://github.com/iree-org/iree/actions/runs/52534926774/job/162538032557) | 12 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 12 | 0 | — | — | [3s](https://github.com/iree-org/iree/actions/runs/52554190042/job/162606658591) | [3m11s](https://github.com/iree-org/iree/actions/runs/52557093581/job/162626767039) | [3m11s](https://github.com/iree-org/iree/actions/runs/52557093581/job/162626767039) | 12 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 12 | 0 | — | — | [1m08s](https://github.com/iree-org/iree/actions/runs/52566645694/job/162647747999) | [3m08s](https://github.com/iree-org/iree/actions/runs/52587689078/job/162720850261) | [3m08s](https://github.com/iree-org/iree/actions/runs/52587689078/job/162720850261) | 12 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 12 | 0 | — | — | [1m07s](https://github.com/iree-org/iree/actions/runs/52557093581/job/162626767320) | [3m05s](https://github.com/iree-org/iree/actions/runs/52546127162/job/162576339641) | [3m05s](https://github.com/iree-org/iree/actions/runs/52546127162/job/162576339641) | 12 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 236 | 0% (0/236) |  | 55m50s ago |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 289 | 0% (0/289) |  | 1h00m ago |

## Alerts

- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 1h12m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 2h09m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 1h43m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 1h15m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 1h37m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
