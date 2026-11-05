**TL;DR:** This fork branch starts at upstream v0.1.1 and backports only typed F32/BF16 scalar loading from d4c24e86 so BF16-stored GDN vectors are widened exactly; it does not add FP8 inference or claim completed Turn qualification.

Last touched: 2026-11

The Turn BR checkpoint stores linear_attn.A_log and linear_attn.norm.weight as
BF16, including in its separately quantized checkpoint. The v0.1.1 loader reads
their bytes as F32 without inspecting dtype. A 16-element BF16 A_log therefore
becomes eight unrelated F32 values in an allocation that the kernels expect to
hold 16. The 128-element norm becomes 64. Do not obtain performance numbers from
that execution.

The source baseline is 3363255a5851a8092a9ec25bce563c6d42d47cf9 (v0.1.1).
The compatibility behavior comes from the fork's existing upstream commit
d4c24e867b4ea0c9bc3ff5c0d04f16c2dcd06580. This backport adds its typed scalar
reader and routes the existing unsharded F32 upload through it; it does not take
the other model, tensor-parallel, tokenizer or shape/API changes in that commit.
BF16 widening to F32 preserves each stored value exactly. F32 stays unchanged;
other dtypes and non-vector shapes fail. Unaligned F32 payloads use a decoded
owned buffer. Focused tests cover these boundaries and the nonzero BF16 case.

Keep the resulting revision distinct from the unmodified stable tag. The user
authorized a fork-only compatibility branch; do not push changes or open a PR
against the upstream repository. The root fork main checkout remains unchanged.

This does not support the supplied compressed-tensors FP8_DYNAMIC checkpoint:
Qwen3.5's matrix loader expects BF16 byte extents and has no corresponding
per-channel weight-scale/dynamic activation path. Dequantizing it and labelling
the run FP8 would not answer the comparison. The next step is to validate the
patched executable through the real Turn public API on the same single GPU,
keeping asset/tokenizer/prompt identity and reporting the stable frontend's
context/cache/allocation differences separately.
