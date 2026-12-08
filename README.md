# iree-ci-monitor

_Updated: 2026-12-08 10:41 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,iree-r9700` | self-hosted | 24 | 15 | [3h37m](https://github.com/iree-org/iree/actions/runs/48086892324/job/147555188782) | 2026-12-08 10:38 PST | 0 | [3h41m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085458) | [5h41m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125371) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 48 | 42 | [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125518) | 2026-12-08 10:38 PST | 0 | [4h28m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085626) | [5h01m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125612) | — | `shark55-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 24 | 17 | [3h43m](https://github.com/iree-org/iree/actions/runs/48085090024/job/147550522324) | 2026-12-08 10:38 PST | 0 | [3h22m](https://github.com/iree-org/iree/actions/runs/48085946131/job/147552269205) | [4h58m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660089) | 0% (0/3) | `shark75-ci` |
| `Linux,X64,rdna3` | self-hosted | 48 | 42 | [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125660) | 2026-12-08 10:38 PST | 0 | [4h29m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085740) | [4h57m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085631) | — | `shark55-ci` |
| `Linux,X64,gfx1201` | self-hosted | 48 | 31 | [6h14m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085603) | 2026-12-08 10:38 PST | 0 | [3h22m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125639) | [4h44m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660309) | 50% (2/4) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 48 | 19 | [3h08m](https://github.com/iree-org/iree/actions/runs/48086899294/job/147576551927) | 2026-12-08 10:38 PST | 2 | [2h24m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660338) | [3h17m](https://github.com/iree-org/iree/actions/runs/48086898358/job/147566151962) | 0% (0/6) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 24 | 10 | [3h08m](https://github.com/iree-org/iree/actions/runs/48086899294/job/147576551434) | 2026-12-08 10:38 PST | 0 | [2h23m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486659919) | [3h14m](https://github.com/iree-org/iree/actions/runs/48086898485/job/147565071385) | 0% (0/3) | `shark55-ci` |
| `azure-linux-scale` | ossci | 152 | 0 | — | — | 0 | [3m37s](https://github.com/iree-org/iree/actions/runs/48086898386/job/147551136083) | [41m40s](https://github.com/iree-org/iree/actions/runs/48087061320/job/147559941440) | 3% (1/35) | 152 |
| `ubuntu-24.04` | github-hosted | 504 | 0 | — | — | 0 | [4m05s](https://github.com/iree-org/iree/actions/runs/48085090024/job/147550522567) | [30m11s](https://github.com/iree-org/iree/actions/runs/48086900020/job/147562666101) | 1% (1/94) | 488 |
| `windows-2022` | github-hosted | 72 | 0 | — | — | 0 | [2m21s](https://github.com/iree-org/iree/actions/runs/48093802220/job/147588710735) | [29m12s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559818413) | 0% (0/15) | 72 |
| `ubuntu-24.04-arm` | github-hosted | 72 | 0 | — | — | 0 | [2m13s](https://github.com/iree-org/iree/actions/runs/48086901762/job/147554354578) | [28m19s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559818135) | 0% (0/15) | 72 |
| `macos-15` | github-hosted | 72 | 0 | — | — | 0 | [2m42s](https://github.com/iree-org/iree/actions/runs/48104842248/job/147615856522) | [27m57s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559818189) | 0% (0/15) | 72 |
| `ubuntu-latest` | github-hosted | 61 | 0 | — | — | 0 | [16s](https://github.com/iree-org/iree/actions/runs/48085962080/job/147546406239) | [14m47s](https://github.com/iree-org/iree/actions/runs/48093790990/job/147574285240) | 0% (0/19) | 61 |
| `azure-windows-scale` | ossci | 24 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/48104842248/job/147615857209) | [8m53s](https://github.com/iree-org/iree/actions/runs/48086899188/job/147554735457) | 0% (0/5) | 24 |
| `Linux,X64,iree-w7900` | self-hosted | 24 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125518) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `tvarghese/ppc64le-upstream` | pull_request |
| [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125660) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `tvarghese/ppc64le-upstream` | pull_request |
| [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125673) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `tvarghese/ppc64le-upstream` | pull_request |
| [6h14m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085603) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `compiler-encode-parameters` | pull_request |
| [6h14m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085649) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `compiler-encode-parameters` | pull_request |
| [5h50m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425608) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `main` | push |
| [5h50m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425668) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `main` | push |
| [5h50m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425699) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `main` | push |
| [5h50m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425823) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `main` | push |
| [5h18m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486659962) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `main` | push |
| [5h18m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660290) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `main` | push |
| [5h18m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660340) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `main` | push |
| [5h18m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660496) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `main` | push |
| [3h43m](https://github.com/iree-org/iree/actions/runs/48085090024/job/147550522324) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | `security/gguf-alignment-bounds` | pull_request |
| [3h43m](https://github.com/iree-org/iree/actions/runs/48085090024/job/147550522547) | 2026-12-08 10:38 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `security/gguf-alignment-bounds` | pull_request |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 24 | 22 | [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125518) | 2026-12-08 10:38 PST | [2h44m](https://github.com/iree-org/iree/actions/runs/48086898443/job/147558205695) | [2h44m](https://github.com/iree-org/iree/actions/runs/48086898443/job/147558205695) | [2h44m](https://github.com/iree-org/iree/actions/runs/48086898443/job/147558205695) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 24 | 22 | [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125660) | 2026-12-08 10:38 PST | [4h29m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085740) | [4h29m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085740) | [4h29m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085740) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 24 | 20 | [6h19m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125673) | 2026-12-08 10:38 PST | [3h23m](https://github.com/iree-org/iree/actions/runs/48086895961/job/147555288896) | [4h57m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085631) | [4h57m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085631) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 24 | 17 | [6h14m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085603) | 2026-12-08 10:38 PST | [3h24m](https://github.com/iree-org/iree/actions/runs/48086899782/job/147558257691) | [5h03m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486659964) | [5h03m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486659964) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 24 | 20 | [5h50m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425823) | 2026-12-08 10:38 PST | [4h28m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085626) | [5h01m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125612) | [5h01m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125612) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 24 | 15 | [3h37m](https://github.com/iree-org/iree/actions/runs/48086892324/job/147555188782) | 2026-12-08 10:38 PST | [3h41m](https://github.com/iree-org/iree/actions/runs/48057957611/job/147453085458) | [5h41m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125371) | [5h41m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125371) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 24 | 17 | [3h43m](https://github.com/iree-org/iree/actions/runs/48085090024/job/147550522324) | 2026-12-08 10:38 PST | [3h22m](https://github.com/iree-org/iree/actions/runs/48085946131/job/147552269205) | [4h58m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660089) | [4h58m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660089) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 24 | 14 | [3h41m](https://github.com/iree-org/iree/actions/runs/48085946131/job/147552269060) | 2026-12-08 10:38 PST | [3h13m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467426665) | [4h44m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660309) | [4h44m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486660309) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 24 | 10 | [3h08m](https://github.com/iree-org/iree/actions/runs/48086899294/job/147576551927) | 2026-12-08 10:38 PST | [2h20m](https://github.com/iree-org/iree/actions/runs/48062295233/job/147467425591) | [3h17m](https://github.com/iree-org/iree/actions/runs/48086898358/job/147566151962) | [3h21m](https://github.com/iree-org/iree/actions/runs/48086898485/job/147565071826) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 24 | 10 | [3h08m](https://github.com/iree-org/iree/actions/runs/48086899294/job/147576551434) | 2026-12-08 10:38 PST | [2h23m](https://github.com/iree-org/iree/actions/runs/48067519591/job/147486659919) | [3h14m](https://github.com/iree-org/iree/actions/runs/48086898485/job/147565071385) | [3h58m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125498) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 24 | 9 | [3h01m](https://github.com/iree-org/iree/actions/runs/48086898832/job/147581816340) | 2026-12-08 10:38 PST | [2h29m](https://github.com/iree-org/iree/actions/runs/48054079746/job/147450125388) | [3h05m](https://github.com/iree-org/iree/actions/runs/48086898358/job/147566152184) | [3h08m](https://github.com/iree-org/iree/actions/runs/48086899294/job/147576550786) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 24 | 0 | — | — | [4m27s](https://github.com/iree-org/iree/actions/runs/48091295083/job/147591899580) | [47m31s](https://github.com/iree-org/iree/actions/runs/48087061320/job/147559941725) | [53m46s](https://github.com/iree-org/iree/actions/runs/48086900590/job/147555412039) | 24 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 24 | 0 | — | — | [5m26s](https://github.com/iree-org/iree/actions/runs/48086899188/job/147554735129) | [45m34s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559819904) | [51m02s](https://github.com/iree-org/iree/actions/runs/48086900590/job/147555412122) | 24 |
| `.github/workflows/ci.yml` | linux_x64_clang_tsan / linux_x64_clang_tsan | `azure-linux-scale` | 1 | 0 | — | — | [43m09s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559819527) | [43m09s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559819527) | [43m09s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559819527) | 1 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 24 | 0 | — | — | [4m08s](https://github.com/iree-org/iree/actions/runs/48086898386/job/147551136727) | [42m30s](https://github.com/iree-org/iree/actions/runs/48086899900/job/147559699323) | [44m30s](https://github.com/iree-org/iree/actions/runs/48087061320/job/147559941214) | 24 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 24 | 0 | — | — | [4m13s](https://github.com/iree-org/iree/actions/runs/48085946178/job/147546575550) | [39m51s](https://github.com/iree-org/iree/actions/runs/48087061320/job/147559941244) | [40m05s](https://github.com/iree-org/iree/actions/runs/48086900590/job/147555412421) | 24 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 24 | 0 | — | — | [3m37s](https://github.com/iree-org/iree/actions/runs/48086898386/job/147551136083) | [39m51s](https://github.com/iree-org/iree/actions/runs/48087061320/job/147559941452) | [45m34s](https://github.com/iree-org/iree/actions/runs/48086898367/job/147559819722) | 24 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 24 | 0 | — | — | [2m03s](https://github.com/iree-org/iree/actions/runs/48093802279/job/147595945386) | [38m18s](https://github.com/iree-org/iree/actions/runs/48086899724/job/147559443255) | [41m16s](https://github.com/iree-org/iree/actions/runs/48086902478/job/147559334021) | 24 |
| `.github/workflows/pkgci.yml` | Test PJRT plugin / Build and test (ubuntu-24.04, cuda) | `ubuntu-24.04` | 24 | 0 | — | — | [11m31s](https://github.com/iree-org/iree/actions/runs/48086892324/job/147555189127) | [35m14s](https://github.com/iree-org/iree/actions/runs/48086898485/job/147565072438) | [36m16s](https://github.com/iree-org/iree/actions/runs/48086898358/job/147566152329) | 24 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: cpu_llvm_sync_O0 | `ubuntu-24.04` | 24 | 0 | — | — | [9m44s](https://github.com/iree-org/iree/actions/runs/48086899724/job/147592675567) | [33m39s](https://github.com/iree-org/iree/actions/runs/48086898485/job/147565071606) | [34m09s](https://github.com/iree-org/iree/actions/runs/48086898358/job/147566152183) | 24 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 73 | 0% (0/72) | yes | running |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 60 | 10% (6/59) | yes | running |

## Alerts

- **[stale-queued]** `Linux,X64,gfx1100,persistent-cache` oldest queued job observed waiting 3h08m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1100` oldest queued job observed waiting 6h19m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201,persistent-cache` oldest queued job observed waiting 3h43m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201` oldest queued job observed waiting 6h14m (> 2h00m)
- **[stale-queued]** `Linux,X64,iree-r9700` oldest queued job observed waiting 3h37m (> 2h00m)
- **[stale-queued]** `Linux,X64,rdna3` oldest queued job observed waiting 6h19m (> 2h00m)
- **[stale-queued]** `self-hosted,persistent-cache,Linux,X64` oldest queued job observed waiting 3h08m (> 2h00m)
- **[queue-starved]** `Linux,X64,gfx1100,persistent-cache` p95 queue 3h14m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 5h01m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 4h58m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 4h44m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 5h41m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 4h57m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 3h17m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
