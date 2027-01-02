<p align="center">
  <img alt="TensorLean: Formal Verification of Production GPU Kernels" src="assets/tensorlean-banner.png#gh-light-mode-only" width="71%">
  <img alt="TensorLean: Formal Verification of Production GPU Kernels" src="assets/tensorlean-banner-dark.png#gh-dark-mode-only" width="71%">
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.05654"><b>Paper</b></a> &nbsp;·&nbsp;
  <a href="https://tensorlean.ai"><b>Blog</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/TensorLean/TensorLean.proof"><b>Proofs</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/datasets/gxyang/TensorLean"><b>Hugging Face</b></a>
</p>

---

TensorLean is the first framework for formally verifying production GPU kernels. Developers write a kernel's tensor-level specification, and TensorLean proves that the kernel's PTX code is data-race free, terminates, and is functionally correct against the specification within floating-point tolerance, on every input that satisfies the specification's preconditions and in every execution.

## Release

This repository contains TensorLean's Lean 4 PTX semantics, kernel specifications, and exported proofs:

- [`lean/`](lean) — PTX operational semantics and proof-checking core.
- [`specs/`](specs) — Tensor-level kernel specifications.
- [`proofs/`](https://github.com/TensorLean/TensorLean.proof) — Exported Lean 4 proofs.

```bash
git clone --recurse-submodules https://github.com/TensorLean/TensorLean.git
cd TensorLean
lake -d lean exe cache get
python3 proofs/tools/verify.py --build
```

## Verified Kernels and Libraries

In our [paper](https://arxiv.org/abs/2612.05654), TensorLean evaluated all 143 kernels (2,078 instances) across five production GPU kernel libraries, proving 1,180 instances correct and finding 66 unique bugs across 888 instances. Exported Lean 4 certificates are in [`TensorLean.proof`](https://github.com/TensorLean/TensorLean.proof).

| Library | Kernels | Instances | Proved Correct | Buggy Instances | Unique Bugs |
|---|---:|---:|---:|---:|---:|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | 23 | 24 | 11 | 13 | 10 |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | 6 | 131 | 36 | 95 | 14 |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | 6 | 91 | 20 | 71 | 19 |
| [DeepSeek DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | 20 | 70 | 40 | 20 | 8 |
| [LinkedIn Liger Kernel](https://github.com/linkedin/Liger-Kernel) | 88 | 1,762 | 1,073 | 689 | 15 |
| Total | 143 | 2,078 | 1,180 | 888 | 66 |

## Kernel Bugs Found

Below, we share a growing list of correctness bugs found while verifying kernels with TensorLean. So far, we have reported 222 bugs to the developers of FlashAttention-2/-3/-4, DeepGEMM, FlashInfer, Flash Linear Attention, Liger Kernel, TileOPs, CuTe DSL, TileLang, and Triton. A bug of several categories is counted in each.

<p align="center">
  <img alt="Kernel bugs found by TensorLean by category and source" src="assets/bugs-overview.svg" width="100%">
</p>

<details>
<summary><b>Memory Access Error</b> &nbsp;·&nbsp; 115</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | dKGemmKernel | [#3433](https://github.com/Dao-AILab/flash-attention/issues/3433) |
|  | FlashAttentionForwardSm90 | [#3165](https://github.com/Dao-AILab/flash-attention/issues/3165), [#3166](https://github.com/Dao-AILab/flash-attention/issues/3166) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnBwdSm90 | [#3151](https://github.com/Dao-AILab/flash-attention/issues/3151) |
|  | FlashAttnFwd\* / FlashAttnBwd\* | [#3270](https://github.com/Dao-AILab/flash-attention/pull/3270) |
|  | FlashAttnFwdCombine | [#3104](https://github.com/Dao-AILab/flash-attention/issues/3104), [#3138](https://github.com/Dao-AILab/flash-attention/issues/3138) |
|  | FlashAttnFwdSm90 | [#3014](https://github.com/Dao-AILab/flash-attention/issues/3014), [#3142](https://github.com/Dao-AILab/flash-attention/issues/3142), [#3269](https://github.com/Dao-AILab/flash-attention/issues/3269) |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | flash\_bwd\_\* | [#3238](https://github.com/Dao-AILab/flash-attention/issues/3238), [#3279](https://github.com/Dao-AILab/flash-attention/issues/3279) |
|  | flash\_fwd\_\* / flash\_bwd\_\* | [#3162](https://github.com/Dao-AILab/flash-attention/issues/3162) |
|  | flash\_fwd\_kernel / flash\_fwd\_splitkv\_kernel | [#3075](https://github.com/Dao-AILab/flash-attention/issues/3075), [#3096](https://github.com/Dao-AILab/flash-attention/issues/3096), [#3097](https://github.com/Dao-AILab/flash-attention/issues/3097), [#3257](https://github.com/Dao-AILab/flash-attention/issues/3257), [#3259](https://github.com/Dao-AILab/flash-attention/issues/3259), [#3266](https://github.com/Dao-AILab/flash-attention/issues/3266) |
|  | flash\_fwd\_splitkv\_combine\_kernel | [#3190](https://github.com/Dao-AILab/flash-attention/issues/3190), [#3245](https://github.com/Dao-AILab/flash-attention/issues/3245) |
|  | flash\_fwd\_splitkv\_kernel | [#3004](https://github.com/Dao-AILab/flash-attention/pull/3004), [#3039](https://github.com/Dao-AILab/flash-attention/issues/3039), [#3246](https://github.com/Dao-AILab/flash-attention/issues/3246) |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | sm90/sm100\_tf32\_hc\_prenorm\_gemm | [#532](https://github.com/deepseek-ai/DeepGEMM/pull/532) |
|  | sm90\_\*\_m\_grouped\_gemm\_nt\_masked | [#514](https://github.com/deepseek-ai/DeepGEMM/issues/514) |
|  | sm90\_fp8\_mqa\_logits / sm90\_fp8\_paged\_mqa\_logits | [#524](https://github.com/deepseek-ai/DeepGEMM/issues/524), [#530](https://github.com/deepseek-ai/DeepGEMM/issues/530) |
|  | smxx\_layout | [#490](https://github.com/deepseek-ai/DeepGEMM/issues/490), [#518](https://github.com/deepseek-ai/DeepGEMM/issues/518) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | allToAllMetadataDevice / computeCountAndIndiceDevice / moveIndiceDevice | [#11344](https://github.com/flashinfer-ai/flashinfer/issues/11344), [#11534](https://github.com/flashinfer-ai/flashinfer/issues/11534), [#11541](https://github.com/flashinfer-ai/flashinfer/issues/11541) |
|  | alphamoe\_nvfp4\_{aligned,routed}\_moe | [#11326](https://github.com/flashinfer-ai/flashinfer/issues/11326), [#11342](https://github.com/flashinfer-ai/flashinfer/issues/11342) |
|  | AppendPagedKV\*CacheKernel | [#11462](https://github.com/flashinfer-ai/flashinfer/issues/11462) |
|  | BatchDecodeWithPagedKVCacheKernel | [#11350](https://github.com/flashinfer-ai/flashinfer/issues/11350), [#11352](https://github.com/flashinfer-ai/flashinfer/issues/11352), [#11354](https://github.com/flashinfer-ai/flashinfer/issues/11354), [#11355](https://github.com/flashinfer-ai/flashinfer/issues/11355), [#11356](https://github.com/flashinfer-ai/flashinfer/issues/11356), [#11357](https://github.com/flashinfer-ai/flashinfer/issues/11357), [#11359](https://github.com/flashinfer-ai/flashinfer/issues/11359), [#11360](https://github.com/flashinfer-ai/flashinfer/issues/11360) |
|  | BatchPrefillWith\*KVCacheKernel | [#11299](https://github.com/flashinfer-ai/flashinfer/issues/11299), [#11300](https://github.com/flashinfer-ai/flashinfer/issues/11300), [#11393](https://github.com/flashinfer-ai/flashinfer/issues/11393), [#11463](https://github.com/flashinfer-ai/flashinfer/issues/11463) |
|  | compute\_sm{100,120}\_cutlass\*\_group\_gemm\_args | [#11536](https://github.com/flashinfer-ai/flashinfer/issues/11536), [#11542](https://github.com/flashinfer-ai/flashinfer/issues/11542) |
|  | computeStridesTmaWarpSpecializedKernel | [#11316](https://github.com/flashinfer-ai/flashinfer/pull/11316), [#11319](https://github.com/flashinfer-ai/flashinfer/issues/11319) |
|  | ConcatMLAKKernel | [#11243](https://github.com/flashinfer-ai/flashinfer/issues/11243) |
|  | cutlass\_mla\_decode | [#11240](https://github.com/flashinfer-ai/flashinfer/issues/11240) |
|  | finalizeMoeRoutingKernel | [#11452](https://github.com/flashinfer-ai/flashinfer/issues/11452) |
|  | FMHACutlassSM100 / plan\_kernel | [#11330](https://github.com/flashinfer-ai/flashinfer/issues/11330), [#11335](https://github.com/flashinfer-ai/flashinfer/issues/11335), [#11464](https://github.com/flashinfer-ai/flashinfer/issues/11464) |
|  | fmhaReductionKernel | [#11535](https://github.com/flashinfer-ai/flashinfer/issues/11535) |
|  | fused\_dit\_\* | [#11242](https://github.com/flashinfer-ai/flashinfer/issues/11242), [#11318](https://github.com/flashinfer-ai/flashinfer/issues/11318), [#11520](https://github.com/flashinfer-ai/flashinfer/issues/11520) |
|  | GemmGrouped | [#11487](https://github.com/flashinfer-ai/flashinfer/issues/11487), [#11489](https://github.com/flashinfer-ai/flashinfer/issues/11489) |
|  | generalLayerNorm | [#11451](https://github.com/flashinfer-ai/flashinfer/issues/11451) |
|  | lamport\_style\_one\_shot\_all\_reduce\_norm\_kernel | [#11719](https://github.com/flashinfer-ai/flashinfer/issues/11719) |
|  | MergeState\*Kernel | [#11394](https://github.com/flashinfer-ai/flashinfer/issues/11394) |
|  | moe\_bgmv\_\*\_kernel | [#11537](https://github.com/flashinfer-ai/flashinfer/issues/11537), [#11653](https://github.com/flashinfer-ai/flashinfer/issues/11653) |
|  | moereduce\_\* / moefinalize\_allreduce\_fusion\_kernel\_oneshot\_lamport | [#11767](https://github.com/flashinfer-ai/flashinfer/issues/11767) |
|  | msa\_sparse\_attention | [#11341](https://github.com/flashinfer-ai/flashinfer/issues/11341) |
|  | nvfp4\_quant\_kernel | [#11540](https://github.com/flashinfer-ai/flashinfer/issues/11540) |
|  | NVFP4QuantizeAppendPagedKV\*CacheKernel | [#11364](https://github.com/flashinfer-ai/flashinfer/issues/11364) |
|  | oneShotAllReduceKernel | [#11691](https://github.com/flashinfer-ai/flashinfer/issues/11691) |
|  | OnlineSoftmax\*Kernel | [#11397](https://github.com/flashinfer-ai/flashinfer/issues/11397) |
|  | PackBitsKernel | [#11490](https://github.com/flashinfer-ai/flashinfer/issues/11490) |
|  | pcie\_ipc\_all\_reduce (ipc\_\*push\_param\_kernel) | [#11723](https://github.com/flashinfer-ai/flashinfer/issues/11723) |
|  | PersistentKernelTemplate | [#11647](https://github.com/flashinfer-ai/flashinfer/issues/11647) |
|  | qkv\_tma\_setup\_decode | [#11334](https://github.com/flashinfer-ai/flashinfer/issues/11334) |
|  | qkv\_tma\_setup\_prefill | [#11508](https://github.com/flashinfer-ai/flashinfer/issues/11508), [#11509](https://github.com/flashinfer-ai/flashinfer/issues/11509) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11383](https://github.com/flashinfer-ai/flashinfer/issues/11383), [#11387](https://github.com/flashinfer-ai/flashinfer/issues/11387), [#11389](https://github.com/flashinfer-ai/flashinfer/issues/11389), [#11408](https://github.com/flashinfer-ai/flashinfer/issues/11408) |
|  | rms\_pre\_post\_norm\_kernel / one\_shot\_prenorm\_all\_reduce\_norm\_kernel | [#11768](https://github.com/flashinfer-ai/flashinfer/issues/11768) |
|  | RopeQuantize\*Kernel | [#11538](https://github.com/flashinfer-ai/flashinfer/issues/11538), [#11539](https://github.com/flashinfer-ai/flashinfer/issues/11539) |
|  | scaled\_fp4\_quant\*\_kernel | [#11511](https://github.com/flashinfer-ai/flashinfer/issues/11511), [#11652](https://github.com/flashinfer-ai/flashinfer/issues/11652) |
|  | selective\_state\_update | [#11239](https://github.com/flashinfer-ai/flashinfer/issues/11239), [#11303](https://github.com/flashinfer-ai/flashinfer/pull/11303), [#11317](https://github.com/flashinfer-ai/flashinfer/issues/11317), [#11328](https://github.com/flashinfer-ai/flashinfer/issues/11328), [#11339](https://github.com/flashinfer-ai/flashinfer/issues/11339), [#11343](https://github.com/flashinfer-ai/flashinfer/issues/11343), [#11442](https://github.com/flashinfer-ai/flashinfer/issues/11442), [#11443](https://github.com/flashinfer-ai/flashinfer/issues/11443), [#11444](https://github.com/flashinfer-ai/flashinfer/issues/11444), [#11488](https://github.com/flashinfer-ai/flashinfer/issues/11488) |
|  | TopKTopPSamplingFromProbKernel / \*SamplingFromProbKernel | [#11340](https://github.com/flashinfer-ai/flashinfer/issues/11340), [#11384](https://github.com/flashinfer-ai/flashinfer/issues/11384) |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | kda\_gate\_{fwd,bwd}\_kernel | [#2457](https://github.com/fla-org/flash-linear-attention/issues/2457) |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | \_attn\_res\_{fwd,bwd}\_kernel | [#1733](https://github.com/linkedin/Liger-Kernel/issues/1733) |
|  | \_group\_norm\_\*\_kernel | [#1692](https://github.com/linkedin/Liger-Kernel/issues/1692) |
|  | \_mask\_{fwd,bwd}\_kernel | [#1659](https://github.com/linkedin/Liger-Kernel/issues/1659) |
|  | \_mhc\_\*\_sinkhorn\_\*\_kernel | [#1729](https://github.com/linkedin/Liger-Kernel/issues/1729) |
|  | \_neighborhood\_mask\_kernel | [#1728](https://github.com/linkedin/Liger-Kernel/issues/1728) |
|  | \_qwen2vl\_mrope\_kernel | [#1693](https://github.com/linkedin/Liger-Kernel/issues/1693) |
|  | \_swiglu\_kernel\_\* | [#1658](https://github.com/linkedin/Liger-Kernel/issues/1658) |
|  | \_triton\_rope | [#1730](https://github.com/linkedin/Liger-Kernel/issues/1730) |
|  | embedding\_{forward,backward}\_kernel | [#1570](https://github.com/linkedin/Liger-Kernel/issues/1570) |
|  | fused\_moe\_kernels.py | [#1731](https://github.com/linkedin/Liger-Kernel/issues/1731) |
|  | liger\_cross\_entropy\_kernel / group\_norm / kl\_div / jsd | [#1573](https://github.com/linkedin/Liger-Kernel/issues/1573) |
|  | matmul\_kernel (mm\_int8int2.py) | [#1727](https://github.com/linkedin/Liger-Kernel/issues/1727) |

</details>

<details>
<summary><b>Incorrect Algorithm</b> &nbsp;·&nbsp; 70</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | FlashAttentionBackwardSm90 / FlashAttentionBackwardSm100 | [#3434](https://github.com/Dao-AILab/flash-attention/issues/3434) |
|  | FlashAttentionForwardSm100 | [#3258](https://github.com/Dao-AILab/flash-attention/pull/3258) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnBwdSm90 | [#3236](https://github.com/Dao-AILab/flash-attention/issues/3236) |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | flash\_bwd\_\* | [#3278](https://github.com/Dao-AILab/flash-attention/issues/3278) |
|  | flash\_fwd\_\* / flash\_bwd\_\* | [#3432](https://github.com/Dao-AILab/flash-attention/issues/3432) |
|  | flash\_fwd\_kernel / flash\_fwd\_splitkv\_kernel | [#3001](https://github.com/Dao-AILab/flash-attention/pull/3001), [#3257](https://github.com/Dao-AILab/flash-attention/issues/3257), [#3267](https://github.com/Dao-AILab/flash-attention/issues/3267) |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | sm90\_fp8\_gemm\_1d2d | [#476](https://github.com/deepseek-ai/DeepGEMM/issues/476) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | AirTopPRenormRadixKernel | [#11460](https://github.com/flashinfer-ai/flashinfer/issues/11460) |
|  | allToAllMetadataDevice / computeCountAndIndiceDevice / moveIndiceDevice | [#11534](https://github.com/flashinfer-ai/flashinfer/issues/11534), [#11541](https://github.com/flashinfer-ai/flashinfer/issues/11541), [#11690](https://github.com/flashinfer-ai/flashinfer/issues/11690), [#11697](https://github.com/flashinfer-ai/flashinfer/issues/11697) |
|  | AppendPagedKV\*CacheKernel | [#11462](https://github.com/flashinfer-ai/flashinfer/issues/11462) |
|  | BatchDecodeWithPagedKVCacheKernel | [#11353](https://github.com/flashinfer-ai/flashinfer/issues/11353), [#11355](https://github.com/flashinfer-ai/flashinfer/issues/11355), [#11356](https://github.com/flashinfer-ai/flashinfer/issues/11356) |
|  | BatchPrefillWith\*KVCacheKernel | [#11299](https://github.com/flashinfer-ai/flashinfer/issues/11299), [#11300](https://github.com/flashinfer-ai/flashinfer/issues/11300), [#11327](https://github.com/flashinfer-ai/flashinfer/issues/11327), [#11463](https://github.com/flashinfer-ai/flashinfer/issues/11463) |
|  | ChainSpeculativeSampling | [#11648](https://github.com/flashinfer-ai/flashinfer/issues/11648) |
|  | compute\_sm{100,120}\_cutlass\*\_group\_gemm\_args | [#11241](https://github.com/flashinfer-ai/flashinfer/issues/11241), [#11542](https://github.com/flashinfer-ai/flashinfer/issues/11542) |
|  | computeStridesTmaWarpSpecializedKernel | [#11316](https://github.com/flashinfer-ai/flashinfer/pull/11316), [#11319](https://github.com/flashinfer-ai/flashinfer/issues/11319) |
|  | FMHACutlassSM100 / plan\_kernel | [#11464](https://github.com/flashinfer-ai/flashinfer/issues/11464) |
|  | fmhaReductionKernel | [#11535](https://github.com/flashinfer-ai/flashinfer/issues/11535) |
|  | GemmGrouped | [#11486](https://github.com/flashinfer-ai/flashinfer/issues/11486), [#11487](https://github.com/flashinfer-ai/flashinfer/issues/11487) |
|  | lamport\_style\_one\_shot\_all\_reduce\_norm\_kernel | [#11719](https://github.com/flashinfer-ai/flashinfer/issues/11719) |
|  | MergeState\*Kernel | [#11461](https://github.com/flashinfer-ai/flashinfer/issues/11461), [#11513](https://github.com/flashinfer-ai/flashinfer/issues/11513) |
|  | moe\_bgmv\_\*\_kernel | [#11537](https://github.com/flashinfer-ai/flashinfer/issues/11537), [#11653](https://github.com/flashinfer-ai/flashinfer/issues/11653), [#11710](https://github.com/flashinfer-ai/flashinfer/issues/11710) |
|  | moereduce\_\* / moefinalize\_allreduce\_fusion\_kernel\_oneshot\_lamport | [#11767](https://github.com/flashinfer-ai/flashinfer/issues/11767) |
|  | nvfp4\_quant\_kernel | [#11540](https://github.com/flashinfer-ai/flashinfer/issues/11540) |
|  | oneshotAllreduceFusionKernel / LamportFlags (MNNVL) | [#11766](https://github.com/flashinfer-ai/flashinfer/issues/11766) |
|  | oneShotAllReduceKernel | [#11691](https://github.com/flashinfer-ai/flashinfer/issues/11691) |
|  | OnlineSoftmax\*Kernel | [#11507](https://github.com/flashinfer-ai/flashinfer/issues/11507) |
|  | pcie\_ipc\_all\_reduce (ipc\_\*push\_param\_kernel) | [#11723](https://github.com/flashinfer-ai/flashinfer/issues/11723) |
|  | PersistentKernelTemplate | [#11647](https://github.com/flashinfer-ai/flashinfer/issues/11647) |
|  | qkv\_tma\_setup\_decode | [#11334](https://github.com/flashinfer-ai/flashinfer/issues/11334) |
|  | qkv\_tma\_setup\_prefill | [#11333](https://github.com/flashinfer-ai/flashinfer/issues/11333), [#11508](https://github.com/flashinfer-ai/flashinfer/issues/11508), [#11509](https://github.com/flashinfer-ai/flashinfer/issues/11509) |
|  | quantize\_bf16\_to\_nvfp4\_kernel | [#11765](https://github.com/flashinfer-ai/flashinfer/issues/11765) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11389](https://github.com/flashinfer-ai/flashinfer/issues/11389) |
|  | rms\_pre\_post\_norm\_kernel / one\_shot\_prenorm\_all\_reduce\_norm\_kernel | [#11768](https://github.com/flashinfer-ai/flashinfer/issues/11768) |
|  | RopeQuantize\*Kernel | [#11538](https://github.com/flashinfer-ai/flashinfer/issues/11538), [#11539](https://github.com/flashinfer-ai/flashinfer/issues/11539) |
|  | SamplingFromLogitsKernel | [#11398](https://github.com/flashinfer-ai/flashinfer/issues/11398) |
|  | scaled\_fp4\_quant\*\_kernel | [#11652](https://github.com/flashinfer-ai/flashinfer/issues/11652) |
|  | selective\_state\_update | [#11239](https://github.com/flashinfer-ai/flashinfer/issues/11239), [#11337](https://github.com/flashinfer-ai/flashinfer/issues/11337), [#11442](https://github.com/flashinfer-ai/flashinfer/issues/11442), [#11488](https://github.com/flashinfer-ai/flashinfer/issues/11488) |
|  | SparsePagedAttentionKernel | [#11512](https://github.com/flashinfer-ai/flashinfer/issues/11512) |
|  | TopKTopPSamplingFromProbKernel / \*SamplingFromProbKernel | [#11650](https://github.com/flashinfer-ai/flashinfer/issues/11650) |
|  | TopPRenormProbKernel | [#11649](https://github.com/flashinfer-ai/flashinfer/issues/11649) |
|  | twoShotAllReduceKernel | [#11702](https://github.com/flashinfer-ai/flashinfer/issues/11702) |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | chunk\_abc\_fwd\_kernel\_h | [#2414](https://github.com/fla-org/flash-linear-attention/issues/2414) |
|  | chunk\_gka\_\* / fused\_recurrent\_gka\_solve\_fwd\_kernel | [#2412](https://github.com/fla-org/flash-linear-attention/issues/2412) |
|  | fused\_recurrent\_slstm\_{fwd,bwd}\_kernel | [#2455](https://github.com/fla-org/flash-linear-attention/issues/2455) |
|  | kda\_gate\_{fwd,bwd}\_kernel | [#2457](https://github.com/fla-org/flash-linear-attention/issues/2457) |
|  | layer\_norm\_gated\_bwd\_kernel / \_chunk\_cyfa\_qk\_norm\_bwd\_kernel | [#2458](https://github.com/fla-org/flash-linear-attention/issues/2458) |
|  | parallel\_attn\_fwd\_kernel / parallel\_wall\_attn\_fwd\_kernel | [#2411](https://github.com/fla-org/flash-linear-attention/issues/2411) |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | \_softmax\_multi\_block\_forward\_kernel | [#1525](https://github.com/linkedin/Liger-Kernel/pull/1525) |

</details>

<details>
<summary><b>Numerical Bug</b> &nbsp;·&nbsp; 62</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | FlashAttentionBackwardSm90 / FlashAttentionBackwardSm100 | [#3434](https://github.com/Dao-AILab/flash-attention/issues/3434) |
|  | FlashAttentionForwardSm90 | [#3166](https://github.com/Dao-AILab/flash-attention/issues/3166) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnFwdSm90 | [#3269](https://github.com/Dao-AILab/flash-attention/issues/3269) |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | flash\_fwd\_\* / flash\_bwd\_\* | [#3162](https://github.com/Dao-AILab/flash-attention/issues/3162) |
|  | flash\_fwd\_kernel / flash\_fwd\_splitkv\_kernel | [#3001](https://github.com/Dao-AILab/flash-attention/pull/3001), [#3096](https://github.com/Dao-AILab/flash-attention/issues/3096), [#3191](https://github.com/Dao-AILab/flash-attention/issues/3191), [#3266](https://github.com/Dao-AILab/flash-attention/issues/3266) |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | sm90/sm100\_tf32\_hc\_prenorm\_gemm | [#532](https://github.com/deepseek-ai/DeepGEMM/pull/532) |
|  | smxx\_layout | [#490](https://github.com/deepseek-ai/DeepGEMM/issues/490) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | AirTopPRenormRadixKernel | [#11460](https://github.com/flashinfer-ai/flashinfer/issues/11460) |
|  | alphamoe\_nvfp4\_{aligned,routed}\_moe | [#11342](https://github.com/flashinfer-ai/flashinfer/issues/11342) |
|  | BatchDecodeWithPagedKVCacheKernel | [#11350](https://github.com/flashinfer-ai/flashinfer/issues/11350) |
|  | BatchPrefillWith\*KVCacheKernel | [#11327](https://github.com/flashinfer-ai/flashinfer/issues/11327), [#11393](https://github.com/flashinfer-ai/flashinfer/issues/11393) |
|  | fp8\_blockscale\_gemm\_sm90 | [#11345](https://github.com/flashinfer-ai/flashinfer/issues/11345) |
|  | FP8TokenHeadQuantizeAppendPagedKVCacheWithSlotMappingKernel | [#11453](https://github.com/flashinfer-ai/flashinfer/issues/11453) |
|  | FusedAddRMSNorm\*QuantKernel / RMSNormQuantKernel | [#11446](https://github.com/flashinfer-ai/flashinfer/issues/11446), [#11448](https://github.com/flashinfer-ai/flashinfer/issues/11448) |
|  | generalLayerNorm | [#11449](https://github.com/flashinfer-ai/flashinfer/issues/11449) |
|  | MergeState\*Kernel | [#11394](https://github.com/flashinfer-ai/flashinfer/issues/11394), [#11395](https://github.com/flashinfer-ai/flashinfer/issues/11395) |
|  | moe\_hash\_topk\_fused | [#11346](https://github.com/flashinfer-ai/flashinfer/issues/11346) |
|  | NVFP4QuantizeAppendPagedKV\*CacheKernel | [#11364](https://github.com/flashinfer-ai/flashinfer/issues/11364), [#11365](https://github.com/flashinfer-ai/flashinfer/issues/11365) |
|  | oneShotAllReduceKernel | [#11691](https://github.com/flashinfer-ai/flashinfer/issues/11691) |
|  | OnlineSoftmax\*Kernel | [#11396](https://github.com/flashinfer-ai/flashinfer/issues/11396), [#11397](https://github.com/flashinfer-ai/flashinfer/issues/11397), [#11507](https://github.com/flashinfer-ai/flashinfer/issues/11507) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11383](https://github.com/flashinfer-ai/flashinfer/issues/11383), [#11388](https://github.com/flashinfer-ai/flashinfer/issues/11388) |
|  | SamplingFromLogitsKernel | [#11398](https://github.com/flashinfer-ai/flashinfer/issues/11398), [#11651](https://github.com/flashinfer-ai/flashinfer/issues/11651) |
|  | selective\_state\_update | [#11443](https://github.com/flashinfer-ai/flashinfer/issues/11443), [#11445](https://github.com/flashinfer-ai/flashinfer/issues/11445) |
|  | TopKTopPSamplingFromProbKernel / \*SamplingFromProbKernel | [#11650](https://github.com/flashinfer-ai/flashinfer/issues/11650) |
|  | TopPRenormProbKernel | [#11649](https://github.com/flashinfer-ai/flashinfer/issues/11649) |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | chunk\_abc\_fwd\_kernel\_h | [#2414](https://github.com/fla-org/flash-linear-attention/issues/2414) |
|  | chunk\_gka\_\* / fused\_recurrent\_gka\_solve\_fwd\_kernel | [#2412](https://github.com/fla-org/flash-linear-attention/issues/2412) |
|  | chunk\_gla / chunk\_rwkv6 / cyfa / chunk\_ttt\_linear | [#2485](https://github.com/fla-org/flash-linear-attention/issues/2485) |
|  | chunk\_mesa\_net\_h\_kv\_bwd\_intra\_kernel\* | [#2483](https://github.com/fla-org/flash-linear-attention/issues/2483) |
|  | chunk\_ttt\_linear / fused\_chunk\_ttt\_linear | [#2422](https://github.com/fla-org/flash-linear-attention/issues/2422) |
|  | fused\_recurrent\_slstm\_{fwd,bwd}\_kernel | [#2455](https://github.com/fla-org/flash-linear-attention/issues/2455) |
|  | gdn\_gate\_bwd\_kernel / chunk\_gate\_cumsum\_bwd\_\* | [#2459](https://github.com/fla-org/flash-linear-attention/issues/2459) |
|  | kda\_gate\_{fwd,bwd}\_kernel | [#2457](https://github.com/fla-org/flash-linear-attention/issues/2457) |
|  | parallel\_attn / parallel\_nsa / parallel\_stickbreaking\_attn / parallel\_simple\_gla | [#2484](https://github.com/fla-org/flash-linear-attention/issues/2484) |
|  | parallel\_attn\_fwd\_kernel / parallel\_wall\_attn\_fwd\_kernel | [#2411](https://github.com/fla-org/flash-linear-attention/issues/2411) |
|  | prepare\_wy\_repr\_fwd\_kernel\_safe | [#2413](https://github.com/fla-org/flash-linear-attention/issues/2413) |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | \_attn\_res\_{fwd,bwd}\_kernel | [#1733](https://github.com/linkedin/Liger-Kernel/issues/1733) |
|  | \_group\_norm\_\*\_kernel | [#1692](https://github.com/linkedin/Liger-Kernel/issues/1692) |
|  | \_mask\_{fwd,bwd}\_kernel | [#1659](https://github.com/linkedin/Liger-Kernel/issues/1659) |
|  | \_qwen2vl\_mrope\_kernel | [#1693](https://github.com/linkedin/Liger-Kernel/issues/1693) |
|  | \_softmax\_multi\_block\_forward\_kernel | [#1525](https://github.com/linkedin/Liger-Kernel/pull/1525) |
|  | \_swiglu\_kernel\_\* | [#1658](https://github.com/linkedin/Liger-Kernel/issues/1658) |
|  | \_triton\_rope | [#1730](https://github.com/linkedin/Liger-Kernel/issues/1730) |
|  | embedding\_{forward,backward}\_kernel | [#1570](https://github.com/linkedin/Liger-Kernel/issues/1570) |
|  | fused\_moe\_kernels.py | [#1731](https://github.com/linkedin/Liger-Kernel/issues/1731) |
|  | liger\_cross\_entropy\_kernel / fused\_ce\_tvd / grpo | [#1660](https://github.com/linkedin/Liger-Kernel/issues/1660) |
|  | liger\_cross\_entropy\_kernel / group\_norm / kl\_div / jsd | [#1573](https://github.com/linkedin/Liger-Kernel/issues/1573) |
|  | liger\_vocab\_parallel\_ce\_{forward,backward}\_kernel | [#1661](https://github.com/linkedin/Liger-Kernel/issues/1661) |
|  | matmul\_kernel (mm\_int8int2.py) | [#1727](https://github.com/linkedin/Liger-Kernel/issues/1727) |
| [Triton](https://github.com/triton-lang/triton) | \_upcast\_from\_mxfp | [#12226](https://github.com/triton-lang/triton/pull/12226) |

</details>

<details>
<summary><b>Data Race</b> &nbsp;·&nbsp; 57</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | compute\_block\_sparsity | [#3195](https://github.com/Dao-AILab/flash-attention/issues/3195) |
|  | dKGemmKernel | [#3208](https://github.com/Dao-AILab/flash-attention/pull/3208) |
|  | dQdQvGemmKernelH64 | [#3260](https://github.com/Dao-AILab/flash-attention/issues/3260) |
|  | FlashAttentionForwardSm100 | [#3261](https://github.com/Dao-AILab/flash-attention/issues/3261) |
|  | FlashAttentionForwardSm100 / FlashAttentionMLAForward\*Sm100 | [#3447](https://github.com/Dao-AILab/flash-attention/pull/3447) |
|  | FlashAttentionMLAForward1CtaSm100 | [#3262](https://github.com/Dao-AILab/flash-attention/issues/3262) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnFwdCombine | [#3104](https://github.com/Dao-AILab/flash-attention/issues/3104) |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | sm100\_fp8\_fp4\_mqa\_logits / sm100\_fp8\_fp4\_paged\_mqa\_logits | [#528](https://github.com/deepseek-ai/DeepGEMM/issues/528) |
|  | sm100\_{bf16,fp8\_fp4}\_mega\_moe\_inference | [#595](https://github.com/deepseek-ai/DeepGEMM/pull/595), [#596](https://github.com/deepseek-ai/DeepGEMM/pull/596), [#599](https://github.com/deepseek-ai/DeepGEMM/pull/599), [#600](https://github.com/deepseek-ai/DeepGEMM/pull/600), [#601](https://github.com/deepseek-ai/DeepGEMM/pull/601), [#602](https://github.com/deepseek-ai/DeepGEMM/issues/602), [#606](https://github.com/deepseek-ai/DeepGEMM/issues/606) |
|  | sm90/sm100\_tf32\_hc\_prenorm\_gemm | [#532](https://github.com/deepseek-ai/DeepGEMM/pull/532) |
|  | sm90\_\* | [#547](https://github.com/deepseek-ai/DeepGEMM/issues/547) |
|  | sm90\_\*\_m\_grouped\_gemm\_nt\_masked | [#514](https://github.com/deepseek-ai/DeepGEMM/issues/514) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | AirTopPRenormRadixKernel | [#11570](https://github.com/flashinfer-ai/flashinfer/issues/11570) |
|  | allToAllMetadataDevice / computeCountAndIndiceDevice / moveIndiceDevice | [#11690](https://github.com/flashinfer-ai/flashinfer/issues/11690), [#11697](https://github.com/flashinfer-ai/flashinfer/issues/11697) |
|  | AppendPagedKV\*CacheKernel | [#11462](https://github.com/flashinfer-ai/flashinfer/issues/11462) |
|  | BatchDecodeWithPagedKVCacheKernel | [#11350](https://github.com/flashinfer-ai/flashinfer/issues/11350), [#11359](https://github.com/flashinfer-ai/flashinfer/issues/11359) |
|  | BatchMLAPagedAttentionKernel | [#11714](https://github.com/flashinfer-ai/flashinfer/issues/11714) |
|  | BatchPrefillWith\*KVCacheKernel | [#11299](https://github.com/flashinfer-ai/flashinfer/issues/11299), [#11393](https://github.com/flashinfer-ai/flashinfer/issues/11393) |
|  | checkpointing\_ssu\_main\_kernel | [#11724](https://github.com/flashinfer-ai/flashinfer/issues/11724) |
|  | fused\_dit\_\* | [#11520](https://github.com/flashinfer-ai/flashinfer/issues/11520) |
|  | helixAllToAllKernel | [#11761](https://github.com/flashinfer-ai/flashinfer/issues/11761) |
|  | MergeState\*Kernel | [#11394](https://github.com/flashinfer-ai/flashinfer/issues/11394) |
|  | moeA2ADispatchKernel / moeA2ACombineKernel / moeA2APrepareCombineKernel | [#11759](https://github.com/flashinfer-ai/flashinfer/issues/11759), [#11760](https://github.com/flashinfer-ai/flashinfer/issues/11760), [#11762](https://github.com/flashinfer-ai/flashinfer/issues/11762) |
|  | moeA2ASentinelCombineKernel | [#11764](https://github.com/flashinfer-ai/flashinfer/issues/11764) |
|  | moereduce\_\* / moefinalize\_allreduce\_fusion\_kernel\_oneshot\_lamport | [#11767](https://github.com/flashinfer-ai/flashinfer/issues/11767) |
|  | nvfp4\_quantize\_append\_sparse\_mla\_cache | [#11302](https://github.com/flashinfer-ai/flashinfer/pull/11302) |
|  | NVFP4QuantizeAppendPagedKV\*CacheKernel | [#11364](https://github.com/flashinfer-ai/flashinfer/issues/11364) |
|  | oneshotAllreduceFusionKernel / LamportFlags (MNNVL) | [#11763](https://github.com/flashinfer-ai/flashinfer/issues/11763) |
|  | OnlineSoftmax\*Kernel | [#11397](https://github.com/flashinfer-ai/flashinfer/issues/11397) |
|  | pcie\_ipc\_all\_gather / pcie\_ipc\_reduce\_scatter | [#11725](https://github.com/flashinfer-ai/flashinfer/issues/11725) |
|  | Publish\*TensorMap\* / Publish\*CheckpointMap (KDA) | [#11712](https://github.com/flashinfer-ai/flashinfer/pull/11712) |
|  | quantize\_bf16\_to\_nvfp4\_kernel | [#11765](https://github.com/flashinfer-ai/flashinfer/issues/11765) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11383](https://github.com/flashinfer-ai/flashinfer/issues/11383) |
|  | scaled\_fp4\_quant\*\_kernel | [#11652](https://github.com/flashinfer-ai/flashinfer/issues/11652) |
|  | selective\_state\_update | [#11518](https://github.com/flashinfer-ai/flashinfer/issues/11518) |
|  | sparse\_mla\_sm120 | [#11517](https://github.com/flashinfer-ai/flashinfer/issues/11517) |
|  | trtllm\_\*allreduce\_fusion (SyncComm / LamportComm) | [#11704](https://github.com/flashinfer-ai/flashinfer/issues/11704) |
|  | twoShotAllReduceKernel | [#11702](https://github.com/flashinfer-ai/flashinfer/issues/11702) |
| [Flash Linear Attention](https://github.com/fla-org/flash-linear-attention) | layer\_norm\_gated\_bwd\_kernel / \_chunk\_cyfa\_qk\_norm\_bwd\_kernel | [#2458](https://github.com/fla-org/flash-linear-attention/issues/2458) |
| [TileOPs](https://github.com/tile-ai/TileOPs) | BatchNormFwdTrainKernel | [#1727](https://github.com/tile-ai/TileOPs/issues/1727) |
|  | EngramGateConvBwdKernel | [#1729](https://github.com/tile-ai/TileOPs/issues/1729) |
|  | MHCPostKernel | [#1584](https://github.com/tile-ai/TileOPs/issues/1584) |
| [CuTe DSL](https://github.com/NVIDIA/cutlass) | CuTe DSL primitives | [#4173](https://github.com/NVIDIA/cutlass/issues/4173), [#4174](https://github.com/NVIDIA/cutlass/issues/4174) |
| [TileLang](https://github.com/tile-ai/tilelang) | chunk\_intra\_token\_parallel | [#2699](https://github.com/tile-ai/tilelang/issues/2699) |
|  | deepseek\_nsa\_mean\_pooling\_fwd | [#2703](https://github.com/tile-ai/tilelang/issues/2703) |

</details>

<details>
<summary><b>Uninitialized Memory</b> &nbsp;·&nbsp; 29</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnBwdSm90 | [#3236](https://github.com/Dao-AILab/flash-attention/issues/3236) |
|  | FlashAttnFwdCombine | [#3104](https://github.com/Dao-AILab/flash-attention/issues/3104), [#3194](https://github.com/Dao-AILab/flash-attention/issues/3194), [#3243](https://github.com/Dao-AILab/flash-attention/issues/3243) |
|  | FlashAttnFwdSm90 | [#3136](https://github.com/Dao-AILab/flash-attention/issues/3136) |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | flash\_bwd\_\* | [#3278](https://github.com/Dao-AILab/flash-attention/issues/3278) |
|  | flash\_fwd\_splitkv\_combine\_kernel | [#3245](https://github.com/Dao-AILab/flash-attention/issues/3245) |
|  | flash\_fwd\_splitkv\_kernel | [#3004](https://github.com/Dao-AILab/flash-attention/pull/3004), [#3239](https://github.com/Dao-AILab/flash-attention/issues/3239) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | BatchDecodeWithPagedKVCacheKernel | [#11350](https://github.com/flashinfer-ai/flashinfer/issues/11350), [#11353](https://github.com/flashinfer-ai/flashinfer/issues/11353) |
|  | BatchPrefillWith\*KVCacheKernel | [#11393](https://github.com/flashinfer-ai/flashinfer/issues/11393) |
|  | compute\_sm{100,120}\_cutlass\*\_group\_gemm\_args | [#11542](https://github.com/flashinfer-ai/flashinfer/issues/11542) |
|  | computeStridesTmaWarpSpecializedKernel | [#11319](https://github.com/flashinfer-ai/flashinfer/issues/11319) |
|  | FMHACutlassSM100 / plan\_kernel | [#11464](https://github.com/flashinfer-ai/flashinfer/issues/11464) |
|  | GemmGrouped | [#11487](https://github.com/flashinfer-ai/flashinfer/issues/11487) |
|  | lamport\_style\_one\_shot\_all\_reduce\_norm\_kernel | [#11719](https://github.com/flashinfer-ai/flashinfer/issues/11719) |
|  | MergeState\*Kernel | [#11394](https://github.com/flashinfer-ai/flashinfer/issues/11394) |
|  | NVFP4QuantizeAppendPagedKV\*CacheKernel | [#11364](https://github.com/flashinfer-ai/flashinfer/issues/11364) |
|  | oneshotAllreduceFusionKernel / LamportFlags (MNNVL) | [#11766](https://github.com/flashinfer-ai/flashinfer/issues/11766) |
|  | OnlineSoftmax\*Kernel | [#11397](https://github.com/flashinfer-ai/flashinfer/issues/11397) |
|  | qkv\_tma\_setup\_prefill | [#11508](https://github.com/flashinfer-ai/flashinfer/issues/11508), [#11509](https://github.com/flashinfer-ai/flashinfer/issues/11509) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11383](https://github.com/flashinfer-ai/flashinfer/issues/11383) |
|  | rms\_pre\_post\_norm\_kernel / one\_shot\_prenorm\_all\_reduce\_norm\_kernel | [#11768](https://github.com/flashinfer-ai/flashinfer/issues/11768) |
|  | scaled\_fp4\_quant\*\_kernel | [#11652](https://github.com/flashinfer-ai/flashinfer/issues/11652) |
|  | selective\_state\_update | [#11303](https://github.com/flashinfer-ai/flashinfer/pull/11303), [#11443](https://github.com/flashinfer-ai/flashinfer/issues/11443) |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | \_swiglu\_kernel\_\* | [#1658](https://github.com/linkedin/Liger-Kernel/issues/1658) |

</details>

<details>
<summary><b>Undefined Behavior</b> &nbsp;·&nbsp; 22</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | FlashAttentionBackwardSm100 / FlashAttentionMLAForward\*Sm100 | [#3197](https://github.com/Dao-AILab/flash-attention/issues/3197) |
|  | FlashAttentionForwardSm90 | [#3166](https://github.com/Dao-AILab/flash-attention/issues/3166) |
|  | FlashAttentionMLAForwardSm100 / FlashAttentionSparseMLABackwardSm100 | [#3264](https://github.com/Dao-AILab/flash-attention/issues/3264) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnBwdSm90 | [#3151](https://github.com/Dao-AILab/flash-attention/issues/3151) |
|  | FlashAttnFwd\* / FlashAttnBwd\* | [#3270](https://github.com/Dao-AILab/flash-attention/pull/3270) |
|  | FlashAttnFwdCombine | [#3192](https://github.com/Dao-AILab/flash-attention/issues/3192), [#3194](https://github.com/Dao-AILab/flash-attention/issues/3194) |
|  | FlashAttnFwdSm90 | [#3269](https://github.com/Dao-AILab/flash-attention/issues/3269) |
|  | prepare\_varlen\_num\_blocks\_kernel | [#3184](https://github.com/Dao-AILab/flash-attention/issues/3184) |
| [FlashAttention‑2](https://github.com/Dao-AILab/flash-attention) | flash\_bwd\_\* | [#3238](https://github.com/Dao-AILab/flash-attention/issues/3238), [#3279](https://github.com/Dao-AILab/flash-attention/issues/3279) |
|  | flash\_fwd\_kernel / flash\_fwd\_splitkv\_kernel | [#3266](https://github.com/Dao-AILab/flash-attention/issues/3266) |
|  | flash\_fwd\_splitkv\_combine\_kernel | [#3245](https://github.com/Dao-AILab/flash-attention/issues/3245) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | alphamoe\_nvfp4\_{aligned,routed}\_moe | [#11342](https://github.com/flashinfer-ai/flashinfer/issues/11342) |
|  | fused\_dit\_\* | [#11520](https://github.com/flashinfer-ai/flashinfer/issues/11520) |
|  | GemmGrouped | [#11489](https://github.com/flashinfer-ai/flashinfer/issues/11489) |
|  | quantize\_bf16\_to\_nvfp4\_kernel | [#11765](https://github.com/flashinfer-ai/flashinfer/issues/11765) |
|  | selective\_state\_update | [#11443](https://github.com/flashinfer-ai/flashinfer/issues/11443), [#11518](https://github.com/flashinfer-ai/flashinfer/issues/11518) |
|  | smooth\_quantize\_legacy\_kernel | [#11519](https://github.com/flashinfer-ai/flashinfer/issues/11519) |
|  | sparse\_mla\_sm120 | [#11517](https://github.com/flashinfer-ai/flashinfer/issues/11517) |
| [CuTe DSL](https://github.com/NVIDIA/cutlass) | CuTe DSL primitives | [#4172](https://github.com/NVIDIA/cutlass/issues/4172) |

</details>

<details>
<summary><b>Non-Termination</b> &nbsp;·&nbsp; 13</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [FlashAttention‑4](https://github.com/Dao-AILab/flash-attention) | FlashAttentionMLAForwardSm100 / FlashAttentionSparseMLABackwardSm100 | [#3264](https://github.com/Dao-AILab/flash-attention/issues/3264) |
| [FlashAttention‑3](https://github.com/Dao-AILab/flash-attention) | FlashAttnFwdSm90 | [#3193](https://github.com/Dao-AILab/flash-attention/issues/3193) |
| [DeepGEMM](https://github.com/deepseek-ai/DeepGEMM) | sm100\_{bf16,fp8\_fp4}\_mega\_moe\_inference | [#596](https://github.com/deepseek-ai/DeepGEMM/pull/596) |
| [FlashInfer](https://github.com/flashinfer-ai/flashinfer) | allToAllMetadataDevice / computeCountAndIndiceDevice / moveIndiceDevice | [#11690](https://github.com/flashinfer-ai/flashinfer/issues/11690), [#11697](https://github.com/flashinfer-ai/flashinfer/issues/11697) |
|  | lamport\_style\_one\_shot\_all\_reduce\_norm\_kernel | [#11716](https://github.com/flashinfer-ai/flashinfer/issues/11716) |
|  | moereduce\_\* / moefinalize\_allreduce\_fusion\_kernel\_oneshot\_lamport | [#11767](https://github.com/flashinfer-ai/flashinfer/issues/11767) |
|  | pcie\_ipc\_all\_reduce (ipc\_\*push\_param\_kernel) | [#11723](https://github.com/flashinfer-ai/flashinfer/issues/11723) |
|  | RadixTopK\*Kernel / FilteredTopKUnifiedKernel | [#11382](https://github.com/flashinfer-ai/flashinfer/issues/11382) |
|  | rms\_pre\_post\_norm\_kernel / one\_shot\_prenorm\_all\_reduce\_norm\_kernel | [#11768](https://github.com/flashinfer-ai/flashinfer/issues/11768) |
|  | smooth\_quantize\_legacy\_kernel | [#11519](https://github.com/flashinfer-ai/flashinfer/issues/11519) |
| [Liger Kernel](https://github.com/linkedin/Liger-Kernel) | fused\_moe\_kernels.py | [#1731](https://github.com/linkedin/Liger-Kernel/issues/1731) |
|  | liger\_cross\_entropy\_kernel / group\_norm / kl\_div / jsd | [#1573](https://github.com/linkedin/Liger-Kernel/issues/1573) |

</details>

<details>
<summary><b>Miscompilation</b> &nbsp;·&nbsp; 5</summary>

| Source | Kernel | Issues / PRs |
|---|---|---|
| [CuTe DSL](https://github.com/NVIDIA/cutlass) | CuTe DSL primitives | [#4172](https://github.com/NVIDIA/cutlass/issues/4172), [#4173](https://github.com/NVIDIA/cutlass/issues/4173), [#4174](https://github.com/NVIDIA/cutlass/issues/4174) |
| [TileLang](https://github.com/tile-ai/tilelang) | chunk\_intra\_token\_parallel | [#2699](https://github.com/tile-ai/tilelang/issues/2699) |
|  | deepseek\_nsa\_mean\_pooling\_fwd | [#2703](https://github.com/tile-ai/tilelang/issues/2703) |

</details>

## Citation

```bibtex
@misc{qiang2026tensorleanformalverificationproduction,
  title={TensorLean: Formal Verification of Production GPU Kernels},
  author={Wei Qiang and Ganxiang Yang and Yi Rong and Ronghui Gu},
  year={2026},
  eprint={2612.05654},
  archivePrefix={arXiv},
  primaryClass={cs.PL},
  url={https://arxiv.org/abs/2612.05654},
}
```

## Contact

contact@tensorlean.ai
