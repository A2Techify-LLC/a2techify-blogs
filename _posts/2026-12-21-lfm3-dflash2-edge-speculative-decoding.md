---
layout: post
title: "DFlash2 Makes Small Local Models Fast—On Very New Hardware"
date: 2026-12-21 17:36:00 -0600
categories: [ai, engineering]
tags: [local-ai, quantization, hugging-face]
description: "Liquid AI's DFlash2 drafters accelerate 4-bit LFM3 models with adaptive speculative-decoding trees. Here is what the headline speedups mean, how to test them, and the hardware catch."
image: "/assets/images/posts/lfm3-dflash2-edge-speculative-decoding.png"
---

Small local models are often limited by how quickly a device can decode one token after another. Buying a larger accelerator is one answer. Getting more useful tokens from each expensive target-model pass is another.

Liquid AI has released DFlash2 draft models for its 1.7-billion-parameter LFM3 text model and 2-billion-parameter LFM3 vision-language model. The drafter proposes a tree of future tokens, then the target model verifies that tree in one pass. Liquid reports 3.4× faster sampled text decoding on an Apple M5 Max and 4.5× on a Samsung Galaxy S26 Ultra, while preserving the target model's output distribution.

Those are useful results, but not a universal upgrade. The public reference engine currently needs an M5-or-newer Mac or an A19-or-newer iPhone. DFlash2 support is not yet available in general-purpose public inference engines.

<!--more-->

## What Changed

The release includes two 338.8-million-parameter draft models:

- `LFM3-1.7B-DFlash2` for the LFM3-1.7B text model;
- `LFM3-VL-2B-DFlash2` for the LFM3-VL-2B vision-language model.

Both were trained to draft 15 tokens at once. Instead of committing to one proposed sequence, DFlash2 keeps several candidates at each position. Liquid's runtime scores complete candidate paths, builds a tree from the best ones, and asks the target model to verify the whole tree in one forward pass.

```text
prompt + accepted tokens
          |
          v
  small DFlash2 drafter
          |
          v
 adaptive tree of candidate continuations
          |
          v
 target LFM3 verifies the tree once
          |
          v
 keep accepted tokens; repeat from first mismatch
```

When the drafter is confident, the tree can be deep and narrow. When it is uncertain, the tree can branch. The target remains the authority: with greedy decoding, accepted tokens are the tokens the target would have chosen; with the documented rejection-sampling method, sampled output follows the target model's distribution.

That distinction matters. DFlash2 is not a smaller substitute making quality decisions for LFM3. It is a prediction sidecar that tries to reduce the number of serial target-model passes.

## Why We Are Paying Attention

Speculative decoding is especially relevant at batch size one, where interactive local applications care about latency and cannot hide work across a large server batch. A useful drafter can turn one target pass into several accepted tokens.

Liquid measured its 4-bit LFM3-1.7B target at 400 tokens per second on an M5 Max without a drafter. With DFlash2 and the recommended sampled settings, it reached 1,353 tokens per second. On the Galaxy S26 Ultra, the reported sampled result rose from about 40 to 178 tokens per second.

The vision model showed the same pattern: 426 to 1,283 tokens per second on the M5 Max and 51 to 195 on the Galaxy S26 Ultra. These are Liquid's measurements with its own runtimes, selected hardware, batch size one, warm devices, and specific benchmark sets. They are not a promise for other chips, prompts, context lengths, or engines.

The more general lesson is valuable: quantization and speculative decoding solve different bottlenecks. A 4-bit target reduces model storage and memory traffic. A well-matched drafter reduces serial decoding steps. Combining them can help, but only when the device has enough spare compute to run the drafter and verify a larger candidate tree efficiently.

## A Small Local Test

Liquid published `lfm3-metal`, a Metal 4 reference engine for the text and vision models. On a compatible Mac it requires Apple silicon with Metal 4 Neural Accelerators—currently M5 or newer—plus Xcode Command Line Tools and `uv`.

```bash
git clone https://github.com/Liquid4All/lfm3-metal.git
cd lfm3-metal
make

# Run with DFlash2.
uv run chat.py

# Run the same target without the drafter.
uv run chat.py --plain
```

The first text run downloads roughly 1.5 GB of model files. The vision path, started with `uv run chat.py --vision`, downloads roughly 2.4 GB. Each response reports prefill speed, decode speed, and accepted tokens per target pass.

For a useful comparison, do not rely on one short greeting. Use the same prompts in both modes, keep the sampling settings and output length fixed, and record:

1. decode tokens per second;
2. accepted tokens per verification pass;
3. time to first token;
4. peak memory and device temperature; and
5. sustained speed after several long replies.

Include at least one coding prompt, one prose prompt, and one prompt that produces structured output. Acceptance varies with the workload. A drafter that predicts routine prose well may accept fewer tokens on unusual syntax or specialized vocabulary.

This post does not need another example repository. Liquid's reference engine already contains the runnable implementation, model download path, plain-mode control, and benchmark output. An A2Techify wrapper would add maintenance without making the mechanism clearer.

## Read The Acceptance Number, Not Just Tokens Per Second

The drafter's block contains one verified anchor and 15 proposed tokens, so 16 accepted tokens is the theoretical ceiling for a verification step. Liquid reports a mean of 5.09 accepted tokens per step for sampled text across five benchmark sets on the M5 Max and iPhone 18 Pro. The Galaxy result was 5.37.

That number explains much of the speedup, but it is not sufficient by itself. Running the drafter, constructing the tree, and verifying extra candidates all cost compute and memory. A drafter can accept several tokens and still fail to improve wall-clock speed on hardware where those costs are too high.

This is why Liquid recommends its smaller DSpark drafters for devices with less spare compute, such as M4 Macs. It is also why teams should keep a no-drafter control in every benchmark. Speculative decoding should be treated as a measured hardware-and-workload optimization, not a model setting that is always faster.

## Constraints To Understand Before Shipping

- **The public hardware path is narrow.** `lfm3-metal` requires M5/M6-family Macs or A19/A20-family iPhones. The Android benchmark used Liquid's Snapdragon NPU runtime; the release does not provide an equivalent public Android setup.
- **Engine support is limited.** The DFlash2 model card says public inference-engine support is not available yet. Having GGUF weights does not mean a normal `llama.cpp` command can use this DFlash2 tree-verification method today.
- **The drafter is target-specific.** These checkpoints are paired with LFM3-1.7B and LFM3-VL-2B. They are not general accelerators for arbitrary models.
- **The published result is batch size one.** Server throughput at larger batch sizes is a different problem and may favor other optimizations.
- **Sampling settings affect acceptance.** Liquid validated temperature 0.1, top-k 50, and repetition penalty 1.1. Compare systems with identical settings.
- **Output equivalence needs precise language.** Greedy output is identical apart from possible arithmetic near-ties. Sampled runs preserve the target distribution, not necessarily the exact same text from two independently seeded runs.
- **Thermals matter on phones.** Liquid describes the Galaxy numbers as sustained speeds on a warm phone, but every real application should test its own session length, enclosure, and power policy.

## Cost And Operational Notes

The models and reference code can be downloaded and run locally, so the test does not require a hosted inference API or usage billing. The practical costs are compatible hardware, local storage for both target and drafter, build time, and additional runtime complexity.

Operationally, the drafter becomes another versioned artifact paired with a target model and inference engine. Pin all three when benchmarking or shipping. Record the exact target quantization, drafter revision, engine commit, sampling configuration, tree size, prompt set, and device OS. Otherwise a later model or runtime update can change acceptance and speed without an obvious application change.

Also benchmark the complete user experience. A very high decode rate does not repair slow model loading, prompt prefill, retrieval, tool calls, or UI rendering. For a short response, time to first token may matter more than peak decode throughput.

## What We Would Watch Next

The biggest next step is support outside Liquid's reference runtimes. If DFlash2 tree verification lands in widely used engines, more teams can test the method across Apple, NVIDIA, AMD, and CPU-only systems with a consistent harness.

We would also watch memory use and energy-per-token measurements. Tokens per second is easy to advertise; sustained battery drain and total joules for a completed task determine whether the technique belongs in a phone or always-on edge service.

For now, the release is most useful as a concrete demonstration of hardware-aware speculative decoding. If you own compatible hardware, compare the drafter against `--plain` on your actual prompts. If you do not, the right move is to wait for broader engine support rather than assuming the headline multiplier transfers to your stack.

## References

- [Liquid AI: Up to 4.5× faster LFM3 on laptops and phones with DFlash2 drafters](https://huggingface.co/blog/LiquidAI/lfm3-dflash2)
- [Liquid AI speculative decoding documentation](https://docs.liquid.ai/lfm/key-concepts/speculative-decoding)
- [`Liquid4All/lfm3-metal` reference engine](https://github.com/Liquid4All/lfm3-metal)
- [LFM3-1.7B-DFlash2 model card](https://huggingface.co/LiquidAI/LFM3-1.7B-DFlash2)
- [LFM3 Drafters collection](https://huggingface.co/collections/LiquidAI/lfm3-drafters-6b23ec765c7b18808ac4f99a)
