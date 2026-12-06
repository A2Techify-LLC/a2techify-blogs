# Qwen4-35B-A3B in Ollama: 3B Active Parameters Still Need a 37 GB Download

LinkedIn newsletter draft for A2Techify Field Notes.

Source post: https://blogs.a2techify.com/ai/engineering/2026/12/06/qwen4-35b-a3b-local-ollama.html
LinkedIn URL: TODO after publishing

## Newsletter Title

Qwen4-35B-A3B in Ollama: 3B Active Parameters Still Need a 37 GB Download

## Intro

Qwen4-35B-A3B brings a sparse 35B vision-language model with adjustable reasoning and native 1M context to Ollama, but local teams still need to budget for a roughly 37 GB quantized model and growing context memory.

## Takeaways

- Ollama 0.40.21 makes qwen4 directly available through its model library. The published model supports vision, tool use, and thinking controls.
- Sparse activation can improve generation speed because only part of the expert network runs for each token.
- We would watch for smaller Qwen4 checkpoints and additional quantizations that make the architecture practical on 16–32 GiB machines.

## CTA

Read the full note: https://blogs.a2techify.com/ai/engineering/2026/12/06/qwen4-35b-a3b-local-ollama.html

## Publishing Notes

- Publish manually from the A2Techify LinkedIn Page newsletter editor.
- After publishing, add the LinkedIn newsletter URL to the source post front matter as `linkedin_url`.
- Keep the blog post as the canonical article.

Topics: local-ai, ollama, agents
