# iree-ci-monitor

_Updated: 2026-12-11 07:17 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,gfx1201` | self-hosted | 44 | 26 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824048) | 2026-12-11 07:15 PST | 1 | [3h17m](https://github.com/iree-org/iree/actions/runs/48767111815/job/149929149342) | [5h17m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753431) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 22 | 11 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759872115/job/149901526303) | 2026-12-11 07:15 PST | 0 | [2h16m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788840) | [4h25m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847337) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,iree-r9700` | self-hosted | 22 | 12 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759768256/job/149901455775) | 2026-12-11 07:15 PST | 0 | [1h16m](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144387) | [4h24m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823593) | 0% (0/3) | `shark75-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 44 | 17 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759872115/job/149901526495) | 2026-12-11 07:15 PST | 1 | [46m06s](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788720) | [3h44m](https://github.com/iree-org/iree/actions/runs/48766300884/job/149926673702) | 0% (0/11) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 44 | 37 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823611) | 2026-12-11 07:15 PST | 0 | [1h04m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824007) | [1h55m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753287) | 0% (0/3) | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 44 | 37 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823728) | 2026-12-11 07:15 PST | 0 | [1h09m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753354) | [1h26m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788802) | 0% (0/2) | `shark55-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 22 | 14 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759768256/job/149901456334) | 2026-12-11 07:15 PST | 0 | [6m01s](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847275) | [31m04s](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144266) | 0% (0/3) | `shark55-ci` |
| `azure-linux-scale` | ossci | 142 | 0 | — | — | 1 | [1m33s](https://github.com/iree-org/iree/actions/runs/48776278610/job/149953008146) | [9m39s](https://github.com/iree-org/iree/actions/runs/48766300997/job/149919347072) | 7% (4/58) | 142 |
| `ubuntu-24.04` | github-hosted | 444 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847314) | [7m33s](https://github.com/iree-org/iree/actions/runs/48745754827/job/149850494215) | 1% (2/151) | 438 |
| `azure-windows-scale` | ossci | 22 | 0 | — | — | 0 | [1s](https://github.com/iree-org/iree/actions/runs/48765035126/job/149914567516) | [7m12s](https://github.com/iree-org/iree/actions/runs/48795916985/job/150021036228) | 0% (0/8) | 22 |
| `macos-15` | github-hosted | 67 | 0 | — | — | 0 | [18s](https://github.com/iree-org/iree/actions/runs/48767111861/job/149921703188) | [4m28s](https://github.com/iree-org/iree/actions/runs/48745744269/job/149848875385) | 0% (0/25) | 67 |
| `ubuntu-24.04-arm` | github-hosted | 66 | 0 | — | — | 0 | [5s](https://github.com/iree-org/iree/actions/runs/48803268233/job/150046944557) | [3m28s](https://github.com/iree-org/iree/actions/runs/48747494717/job/149859635507) | 0% (0/24) | 66 |
| `windows-2022` | github-hosted | 66 | 0 | — | — | 0 | [3s](https://github.com/iree-org/iree/actions/runs/48747438263/job/149855698127) | [3m21s](https://github.com/iree-org/iree/actions/runs/48747494717/job/149859635527) | 0% (0/24) | 66 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m53s](https://github.com/iree-org/iree/actions/runs/48753446116/job/149874748451) | [1m53s](https://github.com/iree-org/iree/actions/runs/48753446116/job/149874748451) | 0% (0/1) | 1 |
| `ubuntu-latest` | github-hosted | 65 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/48799169521/job/150032354266) | [1m45s](https://github.com/iree-org/iree/actions/runs/48747494171/job/149854719393) | 0% (0/26) | 65 |
| `Linux,X64,iree-w7900` | self-hosted | 22 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823611) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `irpa-linked-archive-header` | pull_request |
| [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823728) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `irpa-linked-archive-header` | pull_request |
| [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824048) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | `irpa-linked-archive-header` | pull_request |
| [6h31m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753446) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `tokenizer-sequence-double-free` | pull_request |
| [6h31m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753455) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `tokenizer-sequence-double-free` | pull_request |
| [6h31m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788743) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `tokenizer-nfc-nfd-malformed-utf8` | pull_request |
| [6h31m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788759) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `tokenizer-nfc-nfd-malformed-utf8` | pull_request |
| [6h31m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788813) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `tokenizer-nfc-nfd-malformed-utf8` | pull_request |
| [6h10m](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345452) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `main` | push |
| [6h10m](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345600) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `main` | push |
| [6h10m](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345702) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `main` | push |
| [6h08m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847246) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | `main` | push |
| [6h08m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847525) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | `main` | push |
| [6h08m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847539) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | `main` | push |
| [6h08m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847555) | 2026-12-11 07:15 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `main` | push |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 22 | 19 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823728) | 2026-12-11 07:15 PST | [8m40s](https://github.com/iree-org/iree/actions/runs/48744040646/job/149847785000) | [1h09m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753354) | [1h09m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753354) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 22 | 18 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823611) | 2026-12-11 07:15 PST | [1h25m](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345606) | [1h55m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753287) | [1h55m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753287) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 22 | 14 | [6h35m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824048) | 2026-12-11 07:15 PST | [2h29m](https://github.com/iree-org/iree/actions/runs/48766300884/job/149926674348) | [6h07m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847558) | [6h07m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847558) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 22 | 19 | [6h31m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753446) | 2026-12-11 07:15 PST | [40m13s](https://github.com/iree-org/iree/actions/runs/48744040646/job/149847785167) | [1h04m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824007) | [1h04m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852824007) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 22 | 18 | [6h31m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753455) | 2026-12-11 07:15 PST | [1h18m](https://github.com/iree-org/iree/actions/runs/48744040646/job/149847785229) | [1h26m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788802) | [1h26m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788802) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 22 | 12 | [6h08m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847525) | 2026-12-11 07:15 PST | [3h58m](https://github.com/iree-org/iree/actions/runs/48755777969/job/149926635906) | [5h17m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753431) | [5h17m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753431) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 22 | 14 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759768256/job/149901456334) | 2026-12-11 07:15 PST | [6m01s](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847275) | [31m04s](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144266) | [31m04s](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144266) | 1 |
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 22 | 12 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759768256/job/149901455775) | 2026-12-11 07:15 PST | [1h16m](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144387) | [4h24m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823593) | [4h24m](https://github.com/iree-org/iree/actions/runs/48745744407/job/149852823593) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 22 | 11 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759872115/job/149901526303) | 2026-12-11 07:15 PST | [2h16m](https://github.com/iree-org/iree/actions/runs/48745754878/job/149854788840) | [4h25m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847337) | [4h25m](https://github.com/iree-org/iree/actions/runs/48747439228/job/149866847337) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 22 | 10 | [5h04m](https://github.com/iree-org/iree/actions/runs/48759872115/job/149901526495) | 2026-12-11 07:15 PST | [1h09m](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345336) | [1h56m](https://github.com/iree-org/iree/actions/runs/48757704006/job/149912144510) | [3h44m](https://github.com/iree-org/iree/actions/runs/48766300884/job/149926673702) | 2 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 22 | 7 | [3h13m](https://github.com/iree-org/iree/actions/runs/48755258894/job/149960806383) | 2026-12-11 07:15 PST | [35m06s](https://github.com/iree-org/iree/actions/runs/48747494733/job/149865345577) | [1h18m](https://github.com/iree-org/iree/actions/runs/48745747797/job/149854753309) | [3h54m](https://github.com/iree-org/iree/actions/runs/48766300884/job/149926673472) | 2 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 22 | 0 | — | — | [2m05s](https://github.com/iree-org/iree/actions/runs/48759768256/job/149896514751) | [13m16s](https://github.com/iree-org/iree/actions/runs/48763928217/job/149910794804) | [14m27s](https://github.com/iree-org/iree/actions/runs/48747439228/job/149855773358) | 22 |
| `.github/workflows/ci.yml` | linux_x64_clang_asan / linux_x64_clang_asan | `azure-linux-scale` | 22 | 0 | — | — | [1m33s](https://github.com/iree-org/iree/actions/runs/48755254326/job/149956615419) | [12m20s](https://github.com/iree-org/iree/actions/runs/48766300997/job/149919347289) | [12m38s](https://github.com/iree-org/iree/actions/runs/48763928164/job/149910778202) | 22 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 8 | 0 | — | — | [2m14s](https://github.com/iree-org/iree/actions/runs/48759872100/job/149897268191) | [11m56s](https://github.com/iree-org/iree/actions/runs/48747438263/job/149855698346) | [11m56s](https://github.com/iree-org/iree/actions/runs/48747438263/job/149855698346) | 8 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: console | `ubuntu-24.04` | 22 | 0 | — | — | [11s](https://github.com/iree-org/iree/actions/runs/48755258756/job/149956521214) | [9m46s](https://github.com/iree-org/iree/actions/runs/48745744269/job/149848875333) | [17m53s](https://github.com/iree-org/iree/actions/runs/48745754827/job/149850494475) | 22 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 22 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/48795429414/job/150019318378) | [9m26s](https://github.com/iree-org/iree/actions/runs/48755777608/job/149918491863) | [9m39s](https://github.com/iree-org/iree/actions/runs/48766300997/job/149919347204) | 22 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 22 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/48745747775/job/149848894391) | [9m14s](https://github.com/iree-org/iree/actions/runs/48755777608/job/149918492186) | [12m18s](https://github.com/iree-org/iree/actions/runs/48766300997/job/149919347090) | 22 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 22 | 0 | — | — | [2m08s](https://github.com/iree-org/iree/actions/runs/48759872100/job/149897268071) | [9m13s](https://github.com/iree-org/iree/actions/runs/48747438263/job/149855698258) | [9m31s](https://github.com/iree-org/iree/actions/runs/48763928164/job/149910778352) | 22 |
| `.github/workflows/ci.yml` | runtime :: ubuntu-24.04 | `ubuntu-24.04` | 22 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/48803268233/job/150046944920) | [9m05s](https://github.com/iree-org/iree/actions/runs/48747438263/job/149855697886) | [9m12s](https://github.com/iree-org/iree/actions/runs/48745744269/job/149848875169) | 22 |
| `.github/workflows/ci.yml` | runtime_tracing :: ubuntu-24.04 :: tracy | `ubuntu-24.04` | 22 | 0 | — | — | [12s](https://github.com/iree-org/iree/actions/runs/48755258756/job/149956521212) | [8m59s](https://github.com/iree-org/iree/actions/runs/48745744269/job/149848875275) | [14m16s](https://github.com/iree-org/iree/actions/runs/48745754827/job/149850494367) | 22 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 307 | 4% (13/306) | yes | running |
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 350 | 0% (0/349) | yes | running |

## Alerts

- **[stale-queued]** `Linux,X64,gfx1100,persistent-cache` oldest queued job observed waiting 5h04m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1100` oldest queued job observed waiting 6h35m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201,persistent-cache` oldest queued job observed waiting 5h04m (> 2h00m)
- **[stale-queued]** `Linux,X64,gfx1201` oldest queued job observed waiting 6h35m (> 2h00m)
- **[stale-queued]** `Linux,X64,iree-r9700` oldest queued job observed waiting 5h04m (> 2h00m)
- **[stale-queued]** `Linux,X64,rdna3` oldest queued job observed waiting 6h35m (> 2h00m)
- **[stale-queued]** `self-hosted,persistent-cache,Linux,X64` oldest queued job observed waiting 5h04m (> 2h00m)
- **[queue-starved]** `Linux,X64,gfx1100` p95 queue 1h55m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201,persistent-cache` p95 queue 4h25m (> 1h00m)
- **[queue-starved]** `Linux,X64,gfx1201` p95 queue 5h17m (> 1h00m)
- **[queue-starved]** `Linux,X64,iree-r9700` p95 queue 4h24m (> 1h00m)
- **[queue-starved]** `Linux,X64,rdna3` p95 queue 1h26m (> 1h00m)
- **[queue-starved]** `self-hosted,persistent-cache,Linux,X64` p95 queue 3h44m (> 1h00m)
- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
