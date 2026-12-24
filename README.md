# iree-ci-monitor

_Updated: 2026-12-24 06:05 PST_ — `iree-org/iree`, queue samples last 10h; queued observations up to 3d

Automated tracker of GitHub Actions runner health for the IREE project. 
Each tick, the collector pulls new run+job metadata via the GitHub REST API and the reporter regenerates this page.
The static benchmark dashboard is generated under [`docs/`](docs/) from PkgCI benchmark summary artifacts and can be published with GitHub Pages.

## Top of queue (sorted by p95, last 10h)

| label | type | jobs | queued | oldest queued | seen | running | p50 queue | p95 queue | main fail rate | runners |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `Linux,X64,iree-r9700` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027001) | [16m10s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396490986) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1100,persistent-cache` | self-hosted | 2 | 0 | — | — | 1 | [12m49s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491121) | [15m11s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027236) | 0% (0/1) | `shark55-ci` |
| `Linux,X64,rdna3` | self-hosted | 4 | 1 | [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027398) | 2026-12-24 06:04 PST | 0 | [8m36s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491105) | [14m05s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491577) | 0% (0/3) | `shark55-ci` |
| `self-hosted,persistent-cache,Linux,X64` | self-hosted | 4 | 0 | — | — | 1 | [11m26s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491395) | [13m49s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027162) | 0% (0/3) | `shark55-ci`, `shark75-ci` |
| `Linux,X64,gfx1201,persistent-cache` | self-hosted | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491134) | [12m31s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027317) | 0% (0/2) | `shark75-ci` |
| `Linux,X64,gfx1201` | self-hosted | 4 | 0 | — | — | 0 | [5m45s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027469) | [11m42s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027314) | 0% (0/4) | `shark75-ci` |
| `Linux,X64,gfx1100` | self-hosted | 4 | 1 | [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027359) | 2026-12-24 06:04 PST | 0 | [2m52s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491167) | [9m28s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027338) | 0% (0/3) | `shark55-ci` |
| `azure-linux-scale` | ossci | 16 | 0 | — | — | 1 | [1m22s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307490) | [1m39s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714110) | 7% (1/15) | 16 |
| `ah-ubuntu_22_04-c7g_4x-50` | github-hosted | 1 | 0 | — | — | 0 | [1m29s](https://github.com/iree-org/iree/actions/runs/51553805242/job/159331975727) | [1m29s](https://github.com/iree-org/iree/actions/runs/51553805242/job/159331975727) | 0% (0/1) | 1 |
| `ubuntu-latest` | github-hosted | 9 | 0 | — | — | 0 | [7s](https://github.com/iree-org/iree/actions/runs/51596733044/job/159475221781) | [22s](https://github.com/iree-org/iree/actions/runs/51571949962/job/159392553188) | 0% (0/6) | 9 |
| `macos-15` | github-hosted | 9 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307343) | [9s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713803) | 0% (0/7) | 9 |
| `ubuntu-24.04-arm` | github-hosted | 9 | 0 | — | — | 0 | [4s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713722) | [6s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307136) | 0% (0/6) | 9 |
| `ubuntu-24.04` | github-hosted | 55 | 0 | — | — | 1 | [2s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480026936) | [3s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027149) | 0% (0/44) | 55 |
| `windows-2022` | github-hosted | 8 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713783) | [3s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307448) | 0% (0/6) | 8 |
| `azure-windows-scale` | ossci | 2 | 0 | — | — | 0 | [2s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713978) | [2s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307627) | 0% (0/2) | 2 |
| `Linux,X64,iree-w7900` | self-hosted | 2 | 0 | — | — | 0 | 0s | 0s | — | 0 |

## Longest observed queued jobs (last 3d)

| wait | observed | workflow | job | labels | branch | event |
|---:|---:|---|---|---|---|---|
| [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027359) | 2026-12-24 06:04 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | `main` | push |
| [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027398) | 2026-12-24 06:04 PST | `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | `main` | push |

## Workflow/job waiting time (samples last 10h, queued observations up to 3d)

| workflow | job | labels | jobs | queued | oldest queued | seen | p50 queue | p95 queue | max queue | runners |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `.github/workflows/pkgci.yml` | Test AMD R9700 / test_r9700 | `Linux,X64,iree-r9700` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027001) | [16m10s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396490986) | [16m10s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396490986) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1100_O3 | `Linux,X64,gfx1100` | 2 | 1 | [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027359) | 2026-12-24 06:04 PST | [2s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491145) | [2s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491145) | [2s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491145) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_vulkan_rdna3_O3 | `Linux,X64,rdna3` | 2 | 1 | [15m47s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027398) | 2026-12-24 06:04 PST | [14m05s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491577) | [14m05s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491577) | [14m05s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491577) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna3 | `Linux,X64,gfx1100,persistent-cache` | 2 | 0 | — | — | [12m49s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491121) | [15m11s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027236) | [15m11s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027236) | 1 |
| `.github/workflows/pkgci.yml` | Test Sharktank / sharktank_tests :: cpu_task | `self-hosted,persistent-cache,Linux,X64` | 2 | 0 | — | — | [11m26s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491395) | [13m49s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027162) | [13m49s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027162) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: amdgpu_hip_rdna4 | `Linux,X64,gfx1201,persistent-cache` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491134) | [12m31s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027317) | [12m31s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027317) | 1 |
| `.github/workflows/pkgci.yml` | Test Torch / test_torch_ops :: amdgpu_hip_gfx1201_O3 | `Linux,X64,gfx1201` | 2 | 0 | — | — | [4m40s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491181) | [11m42s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027314) | [11m42s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027314) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna3_O3 | `Linux,X64,gfx1100` | 2 | 0 | — | — | [2m52s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491167) | [9m28s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027338) | [9m28s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027338) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_vulkan_rdna3_O0 | `Linux,X64,rdna3` | 2 | 0 | — | — | [5m16s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027394) | [8m36s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491105) | [8m36s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491105) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_ops :: amdgpu_hip_rdna4_O3 | `Linux,X64,gfx1201` | 2 | 0 | — | — | [5m28s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491255) | [5m45s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027469) | [5m45s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027469) | 1 |
| `.github/workflows/pkgci.yml` | Test ONNX / test_onnx_models :: cpu_llvm_task | `self-hosted,persistent-cache,Linux,X64` | 2 | 0 | — | — | [2s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159480027167) | [3m06s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491144) | [3m06s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159396491144) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang / linux_x64_clang | `azure-linux-scale` | 2 | 0 | — | — | [1m21s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307419) | [2m03s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714103) | [2m03s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714103) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_ubsan / linux_x64_clang_ubsan | `azure-linux-scale` | 2 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307604) | [1m39s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714110) | [1m39s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714110) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_debug / linux_x64_clang_debug | `azure-linux-scale` | 2 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307471) | [1m37s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713980) | [1m37s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713980) | 2 |
| `.github/workflows/ci.yml` | linux_x64_clang_dynamic_plugins / linux_x64_clang_dynamic_plugins | `azure-linux-scale` | 2 | 0 | — | — | [1m23s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307452) | [1m37s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714203) | [1m37s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392714203) | 2 |
| `.github/workflows/ci_linux_arm64_clang.yml` | linux_arm64_clang | `ah-ubuntu_22_04-c7g_4x-50` | 1 | 0 | — | — | [1m29s](https://github.com/iree-org/iree/actions/runs/51553805242/job/159331975727) | [1m29s](https://github.com/iree-org/iree/actions/runs/51553805242/job/159331975727) | [1m29s](https://github.com/iree-org/iree/actions/runs/51553805242/job/159331975727) | 1 |
| `.github/workflows/ci.yml` | linux_x64_bazel / linux_x64_bazel | `azure-linux-scale` | 2 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51571950664/job/159392713710) | [1m22s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307490) | [1m22s](https://github.com/iree-org/iree/actions/runs/51596733622/job/159475307490) | 2 |
| `.github/workflows/pkgci.yml` | Build Packages / Linux Release (x86_64) | `azure-linux-scale` | 2 | 0 | — | — | [1s](https://github.com/iree-org/iree/actions/runs/51571950709/job/159392645745) | [1m22s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159475313999) | [1m22s](https://github.com/iree-org/iree/actions/runs/51596733555/job/159475313999) | 2 |
| `dynamic/github-code-scanning/codeql` | Analyze (python) | `ubuntu-latest` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51596733044/job/159475221781) | [22s](https://github.com/iree-org/iree/actions/runs/51571949962/job/159392553188) | [22s](https://github.com/iree-org/iree/actions/runs/51571949962/job/159392553188) | 3 |
| `dynamic/github-code-scanning/codeql` | Analyze (javascript) | `ubuntu-latest` | 3 | 0 | — | — | [7s](https://github.com/iree-org/iree/actions/runs/51553986135/job/159332589327) | [11s](https://github.com/iree-org/iree/actions/runs/51596733044/job/159475222109) | [11s](https://github.com/iree-org/iree/actions/runs/51596733044/job/159475222109) | 3 |

## Self-hosted runners (last 7d)

| runner | labels | jobs | fail rate | running | last seen |
|---|---|---:|---:|:---:|---:|
| `shark55-ci` | `Linux,X64,gfx1100`, `Linux,X64,gfx1100,persistent-cache`, `Linux,X64,rdna3`, `self-hosted,persistent-cache,Linux,X64` | 504 | 0% (0/503) | yes | running |
| `shark75-ci` | `Linux,X64,gfx1201`, `Linux,X64,gfx1201,persistent-cache`, `Linux,X64,iree-r9700`, `self-hosted,persistent-cache,Linux,X64` | 420 | 0% (0/419) | yes | running |

## Alerts

- **[spof]** `Linux,X64,gfx1100,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1100` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201,persistent-cache` single runner observed in last 7d
- **[spof]** `Linux,X64,gfx1201` single runner observed in last 7d
- **[spof]** `Linux,X64,iree-r9700` single runner observed in last 7d
- **[spof]** `Linux,X64,rdna3` single runner observed in last 7d

See [`status.md`](status.md) for the full per-label breakdown including all-jobs failure rates, methodology, and thresholds. See [`daily.md`](daily.md) for a snapshot of the most recently completed Pacific calendar day. See [`docs/README.md`](docs/README.md) for dashboard generation, local viewing, and chart interaction notes.
