---
layout: post
title: "Qwen4-35B-A3B in Ollama: 3B Active Parameters Still Need a 37 GB Download"
date: 2026-12-06 15:23:00 -0600
categories: [ai, engineering]
tags: [local-ai, ollama, agents]
description: "Qwen4-35B-A3B brings a sparse 35B vision-language model with adjustable reasoning and native 1M context to Ollama, but local teams still need to budget for a roughly 37 GB quantized model and growing context memory."
image: "/assets/images/posts/qwen4-35b-a3b-local-ollama.png"
---

Ollama 0.40.21 adds Qwen4-35B-A3B, Alibaba's new open-weight vision-language model for coding, agents, and long-running knowledge work. The model activates about 3 billion language-model parameters per token, but that does **not** make it a 3B model to download or hold in memory.

Ollama's default Q4_K_M package is about 37 GB. The BF16 variants are about 114 GB. That distinction is the first thing a local-AI team should understand before treating the release as a drop-in upgrade for a laptop or small GPU.

The interesting part is the architecture: Qwen combines linear attention, sparse attention, mixture-of-experts routing, and n-gram embeddings to target long-context work without paying dense-model compute on every token. The practical question is whether that efficiency survives the team's real prompts, tools, images, and hardware.

<!--more-->

## What Changed

Ollama 0.40.21 makes `qwen4` directly available through its model library. The published model supports vision, tool use, and thinking controls.

Qwen describes Qwen4-35B-A3B as:

- a causal language model with a vision encoder;
- 35B language-model parameters with 3B activated per token;
- 256 routed experts, with eight routed experts and one shared expert active;
- a hybrid of linear attention and sparse attention;
- a native context length of 1,048,576 tokens; and
- four reasoning-effort levels: `xhigh`, `high`, `low`, and `off`.

There are additional parameter groups beyond the 35B language-model figure: Qwen lists a 20B n-gram embedding and 2B multi-token-prediction component. That helps explain why the package size is much larger than the "A3B" label might suggest.

The model weights are published under Apache 2.0. Ollama's release page and model library provide the convenient local route; the Qwen model card remains the primary source for architecture, serving guidance, and sampling recommendations.

## Why We're Paying Attention

Sparse activation can improve generation speed because only part of the expert network runs for each token. It does not remove the need to store the experts that might be selected later. Storage and memory planning therefore follow the packaged model size, not just the active-parameter count.

That trade is still useful. A model can expose more total capacity while keeping per-token expert compute closer to a much smaller model. Qwen also says the hybrid attention design reduces cache pressure on long sequences. Both claims need hardware-specific measurement, especially once CPU offload enters the path.

The adjustable reasoning control is useful for agent systems. A low-effort call may be appropriate for routing or extraction, while a difficult code change can use `high` or `xhigh`. Qwen explicitly warns that lower reasoning effort does not always finish an agent task faster: weak analysis can create retries and extra tool calls. Measure complete task time, not just time to first token.

## A Small Local Test

Upgrade to Ollama 0.40.21 or newer, confirm the version, and check free disk space before pulling the model:

```bash
ollama --version
df -h .
ollama pull qwen4:35b-a3b-q4_K_M
```

The pull is roughly 37 GB according to Ollama's model page. Leave additional room for temporary downloads, other models, and application data.

After the pull, inspect what Ollama actually registered:

```bash
ollama show qwen4:35b-a3b-q4_K_M
ollama ps
```

Ollama's `/api/show` response exposes the thinking values supported by a model. `jq` keeps the check focused:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:11434/api/show \
  --data '{"model":"qwen4:35b-a3b-q4_K_M"}' \
  | jq '{details, capabilities, thinking}'
```

Then run one fixed prompt at two effort levels. Keep the prompt, context, temperature, and hardware unchanged:

```bash
for effort in off high; do
  curl --fail --silent --show-error \
    http://127.0.0.1:11434/api/chat \
    --data "{
      \"model\": \"qwen4:35b-a3b-q4_K_M\",
      \"messages\": [{
        \"role\": \"user\",
        \"content\": \"Review this design: a job worker acknowledges a queue message before committing its database transaction. Identify the failure mode and propose a safer sequence.\"
      }],
      \"think\": \"${effort}\",
      \"stream\": false,
      \"options\": {\"seed\": 42}
    }" | jq --arg effort "$effort" '{
      effort: $effort,
      answer: .message.content,
      load_ms: (.load_duration / 1000000),
      prompt_tokens: .prompt_eval_count,
      output_tokens: .eval_count,
      generation_tps: (if .eval_duration > 0 then
        (.eval_count * 1000000000 / .eval_duration)
      else null end)
    }'
done
```

Score whether the answer catches the lost-work window, recommends committing before acknowledgement, addresses duplicate delivery with idempotency, and explains recovery. Add a real tool-calling task and a representative image if those are part of the intended workload.

This post does not need an example repository. The API calls and a small evaluation table are enough; a wrapper project would add maintenance without making the model trade-offs clearer.

## The One-Million-Token Claim Needs Context

Native support for 1,048,576 tokens is a model capability, not a promise that a local workstation can serve that window efficiently.

Ollama currently chooses a default context from available VRAM: 4K below 24 GiB, 32K from 24 to 48 GiB, and 256K at 48 GiB or more. Its documentation recommends at least 64K for agents, web search, and coding tools, while also noting that larger contexts consume more memory.

Set context deliberately instead of assuming the model maximum:

```bash
OLLAMA_CONTEXT_LENGTH=64000 ollama serve
```

Then use `ollama ps` to inspect the active context and the `PROCESSOR` split. If the model is partly offloaded to system RAM, latency may be acceptable for an interactive experiment and poor for a multi-step agent. Increase context in stages—64K, 128K, then higher—while measuring prompt ingestion, generation speed, peak memory, and task quality.

Long context also does not replace retrieval. A smaller, well-selected set of source passages is often cheaper to ingest, easier to cite, and less likely to bury the relevant instruction. Treat the larger window as headroom, not a requirement to paste every repository and document into one request.

## Cost And Operational Notes

- **The software and weights are free to download.** Local cost is hardware, electricity, storage, download time, and operator attention.
- **Budget from the package size.** Ollama lists the Q4_K_M model at about 37 GB and BF16 variants at about 114 GB. Runtime memory also includes context, cache, and server overhead.
- **Three active billion is a compute clue, not a capacity guarantee.** Expert routing can reduce per-token work, but the full expert set still has to be available to the runtime.
- **Avoid CPU offload when latency matters.** Check `ollama ps`; a model that fits only by spilling heavily into RAM can turn every agent loop into a long wait.
- **Do not expose the local Ollama port publicly.** Put authentication and request limits in front of any shared service, and restrict which tools an agent can call.
- **Keep reasoning private by default.** Applications should decide whether to store or display `message.thinking`. It can contain user data, intermediate guesses, or operational details that do not belong in logs.
- **Validate tool behavior separately.** A good standalone answer does not prove correct tool selection, argument construction, retry handling, or resistance to prompt injection.
- **Pin the model tag for repeatable tests.** Record the Ollama version, exact tag, digest from local metadata, context setting, and hardware with benchmark results.

## What We'd Watch Next

We would watch for smaller Qwen4 checkpoints and additional quantizations that make the architecture practical on 16–32 GiB machines. The current default package is a workstation or server model, even though only 3B language parameters are active at a time.

We would also watch independent evaluations of long agent tasks. The useful comparison is not a single benchmark score. It is successful tasks per hour at a fixed quality bar, including prompt ingestion, reasoning, tool latency, retries, and memory pressure.

For teams with enough unified memory or GPU capacity, Qwen4-35B-A3B is worth a controlled local test now. Start with 64K context, compare `off` and `high` reasoning on the same tasks, and let measured end-to-end completion—not the A3B label or one-million-token headline—decide whether it belongs in production.

## References

- [Ollama 0.40.21 release notes](https://github.com/ollama/ollama/releases/tag/v0.40.21)
- [Ollama Qwen4 model page](https://ollama.com/library/qwen4)
- [Ollama Qwen4 tags and package sizes](https://ollama.com/library/qwen4/tags)
- [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Ollama thinking documentation](https://docs.ollama.com/capabilities/thinking)
- [Ollama context-length documentation](https://docs.ollama.com/context-length)
