# OpenClaw local inference research

OpenClaw can build a very capable agent. It can also hand a local model a 150K-token cold prompt before the agent says a word.

This repository is research into keeping the capable agent while removing repeated prompt computation. Emptying `SOUL.md`, hiding tools and throwing memory away would make the benchmark faster. It would also miss the point.

## 16 December 2026 · Qwen4 on Strata at 144K

After a real tool call, OpenClaw reported 144,034 cached tokens and 403 fresh ones. Strata reported the same split. Prompt processing took 522 ms and generation took another 25.11 s. [Read the client and engine trace](docs/findings/2026-12-16-strata-qwen4.md) · [Skeptikal Techie builds for AMD Strix Halo](https://github.com/LeoStehlik/Strata/releases/tag/skeptikal-techie-v0.2.32-gfx1151)

## The observed problem

The first live test used:

- OpenClaw 2026.10.6;
- Qwen3.8-27B Q4 on llama.cpp with DFlash2;
- a Ryzen AI Max+ 395 machine with 128GB unified memory;
- a 245,760-token context;
- Q8 KV, prompt caching and one inference slot.

OpenClaw produced a 152,781-token cold request.

- First response: 9m32s
- Ten cached follow-ups: 47.5s median, 53.6s mean
- Eight of ten cached turns: under one minute
- All ten cached turns: under two minutes
- A second unrelated large session displaced the hot sequence and blocked work behind it

The model server stayed healthy. The same agent became usable once its prefix was warm. The expensive part was repeatedly creating and losing model state for a body that was mostly unchanged.

See [the sanitized live finding](docs/findings/2026-10-30-tiercel-live-trace.md).

## The useful distinction

Three artifacts are easy to conflate:

1. Canonical prompt text
2. Token IDs
3. Computed KV state

Saving text or token IDs avoids parsing and tokenisation. Those are cheap. Saving KV state avoids running every token through every transformer layer again.

The working question is:

> Can OpenClaw compile the durable part of an agent into a versioned KV artifact, then begin each local session by restoring that body and computing only the changing tail?

## Current hypotheses

### A. Long coding sessions are warm sequences

Codex and OpenCode may have access to the same agent and memory files without injecting all available content into every cold request. A long coding session grows incrementally from a smaller prefix and benefits from normal prefix reuse.

This needs a controlled comparison using the same model endpoint, workspace and task. See [OpenCode versus OpenClaw](docs/research/opencode-openclaw-comparison.md).

### B. Persistent slot state removes repeated body prefill

Persistent Qwen3.8 slot state is now proven on Tiercel. The stock runtime reported a successful restore but silently reprocessed the full hybrid prompt because recurrent checkpoints were missing.

Backporting merged llama.cpp PR [#26004](https://github.com/ggml-org/llama.cpp/pull/26004) restored those checkpoints. In a controlled 9,110-token test, the fixed runtime reused 7,062 tokens, processed only the 2,050-token checkpoint tail and reduced wall time from about 21 seconds to 5.1 seconds. The reuse survived a full server restart, output remained identical and DFlash2 accepted both drafted tokens.

The remaining gate is direct 100K-plus measurement of snapshot size, restore latency and checkpoint-tail scaling.

See [the controlled result](docs/research/tiercel-slot-checkpoint-backport-results.md), [the sanitized finding](docs/findings/2026-10-30-slot-checkpoint-backport.md) and [the Tiercel Qwen3.8 + DFlash2 implementation](https://github.com/LeoStehlik/qwen-strix-halo/tree/main/by-model/qwen3.8-27b/).

### C. Cloud hardware could compile the body

A self-controlled cloud GPU could run the exact GGUF and a compatible llama.cpp revision, prefill a stable Agent Body, export the slot state and send it to the local machine. This is plausible as an occasional body-build pipeline. Live WAN transfer per request is probably defeated by multi-gigabyte KV state.

CUDA-to-Vulkan slot portability remains unproven. See [cloud prefill, local decode](docs/research/cloud-prefill-local-decode-hypothesis.md).

### D. OpenClaw needs deterministic body assembly

Cache reuse requires identical leading tokens. Stable rules, identity and tools need deterministic ordering before timestamps, request IDs, retrieved context and current conversation.

The proposed compiler creates ordered segments, hashes their exact token form and rebuilds only from the changed segment onward. See [Agent Body compiler](docs/architecture/agent-body-compiler.md).

## Research order

1. Prove same-process slot save and restore. **Passed at 9K scale.**
2. Prove restore after service restart. **Passed at 9K scale.**
3. Compare cold OpenCode and OpenClaw request composition.
4. Prove deterministic stable-prefix assembly with a disposable fixture.
5. Restore that fixture before one local OpenClaw session.
6. Test cross-process and cross-backend slot portability.
7. Only then design session affinity, eviction protection or a KV lifecycle manager.

The full sequence, promotion gates and stop conditions live in the [research plan](docs/research/research-plan.md).

## What this project will not do

- Empty agent identity or hard rules to win a latency benchmark
- Hide tool capability from the model without measuring the loss
- Claim semantically similar text can share exact KV state
- Change frontier-provider behaviour by default
- Build a router before the cache primitive is proven
- Publish private prompts, memory or infrastructure details

## Repository map

- `docs/findings/`: sanitized observed results
- `docs/architecture/`: candidate architecture, still provisional
- `docs/research/`: hypotheses, briefs and experiment plans
- `docs/decisions/`: invariants that constrain the work

## Status

The [December 16 test](docs/findings/2026-12-16-strata-qwen4.md) verified immediate reuse on the running single-slot OpenClaw route. Recovery after a model restart or another long conversation is a separate measurement.

Persistent Qwen3.8 KV restoration is proven on Tiercel at 9K scale. The next gates are deterministic Agent Body assembly and a 100K-plus restore benchmark.
