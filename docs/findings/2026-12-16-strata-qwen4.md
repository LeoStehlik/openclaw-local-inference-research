# Qwen4 on Strata · An OpenClaw tool turn at 144K

16 December 2026 UTC · AMD Ryzen AI Max+ 395 · 128 GB · Radeon 8060S (gfx1151) · Linux HIP

The client counted **144,034 cached tokens and 403 fresh ones** after a real tool call. Strata independently logged the same split on the 144,437-token follow-up. The server spent 522 ms reading the remaining input. It then spent 25.11 s generating the answer. A cache hit made the next prompt cheap while the cost of the reply remained visible.

[Download the Skeptikal Techie builds](https://github.com/LeoStehlik/Strata/releases/tag/skeptikal-techie-v0.2.32-gfx1151) · [Qwen4 launch profile](https://github.com/LeoStehlik/Strata/blob/skeptikal-techie-v0.2.32-gfx1151/tools/tiercel/release/qwen4-q8-bf16.json) · [Cold and warm benchmark evidence](https://github.com/LeoStehlik/qwen3.8-strix-halo/tree/main/experiments/strata-gfx1151-2026-12-16)

## Counter reconciliation

Only aggregate counters are published. The trace excludes prompts, tool payloads, IDs, host addresses, secrets and responses. Client usage below refers to OpenClaw’s session history. Server rates and milliseconds come directly from the engine.

| Request | Input | Cached | Read | Prefill s | Generated | Decode s | Decode tok/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Synthetic tool call from gateway host | 2,872 | 0 | 2,872 | 2.138 | 31 | 0.363 | 85.4 |
| Synthetic tool result | 2,926 | 2,902 | 24 | 0.174 | 7 | 0.087 | 80.1 |
| Isolated OpenClaw agent probe | 19,357 | 0 | 19,357 | 13.934 | 15 | 0.200 | 75.0 |
| Live OpenClaw request before tool execution | 143,066 | 0 | 143,066 | 102.192 | 969 | 14.301 | 67.8 |
| Live OpenClaw after tool result | 144,437 | 144,034 | 403 | 0.522 | 1,662 | 25.113 | 66.2 |

The first two calls used an authenticated API test from the OpenClaw host. A request without a key returned 401. The model requested the expected tool and returned the expected code after a simulated result. Total client times were 2.523 and 0.291 seconds. The third probe used the agent runtime and returned the correct arithmetic answer. It did not send a chat message.

In the last pair, OpenClaw recorded an execution request, its tool result and the final reply on the same local model. On the first call OpenClaw recorded 143,066 fresh input tokens and 969 generated tokens. On the second it recorded 403 fresh, 144,034 cached and 1,662 generated. Combined input equals the server total. The first call ran at 1,400 prompt tokens/s and included a reported 188 ms driver pause. The second reused 99.72% of its prompt. The 522 ms is engine prefill time. It excludes tool execution, client overhead, generation and delivery.

## Seven consecutive warm calls

We continued watching the same session through 162,447 tokens. The [sanitized counters for all eight calls](2026-12-16-strata-qwen4.csv) match at the client and engine on every row. The sequence includes the cold request described above, its immediate tool continuation and six more calls. No prompts or output token IDs from this live session are included.

| Across calls 2–8 | Measured |
| --- | ---: |
| Input counted across the seven requests | 1,076,679 |
| Reused / newly read | 1,063,756 / 12,923 |
| Token-weighted reuse | **98.80%** |
| Total prefill | 12.531 s |
| Generated tokens | 6,237 |
| Total generation | 94.561 s |
| Aggregate decode | 66.0 tok/s |

The total counts overlapping context repeatedly. The largest single input was 162,447 tokens. The first cold prefill alone took 102.192 seconds. The following seven prefills together took about one eighth as long. These are engine times, excluding user pauses and tool execution. One long session remained active throughout this window.

## Which build

Strata v0.2.32, engine 0.1.81, Qwen4-35B-A3B Q8_0 and a BF16 engram table. Single pass, three-token MTP, one slot, 4,096-token chunks, INT8 KV, 262,144-token engine context, 2,048 MiB conversation cache, six prompt cache entries and message-boundary checkpoints. The client reserves headroom with a 245,760-token input limit. The serving wrapper adds a 1,024-token minimum for parking. All 10,240 experts fit.

## What to check next

An immediate continuation can reuse a live slot. A displaced conversation needs the right state to survive elsewhere. To tell those paths apart, repeat a long request in session A, follow it with an unrelated long session B, then return to A and record the engine’s park, eviction and restore decisions alongside the client counts. Repeat after a restart only with an explicitly persistent cache. The trace above proves neither cross-session retention nor recovery from disk. It also leaves memory growth under continuous use open.

For chat latency, report the time to the first visible answer, total generated tokens, time in tools and time to the completed message separately. Faster prefill chiefly helps cold starts. In this example generation consumed about 98% of the second call’s measured prefill and decode time.
