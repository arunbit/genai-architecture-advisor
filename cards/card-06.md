# Reuse or recompute a prompt prefix?

**Card ID:** CARD-006

## Problem and context

**Illustrative case.** Researchers ask short questions about the same long simulation manual. A request can land on any GPU worker. If the worker has no local copy of the manual's cached state, should it fetch that state from shared storage or process the manual again? The requirements below apply only to this example.

| Assumed requirement | Design consequence |
| --- | --- |
| C-101 · At peak load, 95% of requests must receive a first token within two seconds. | Compare end-to-end time to first token (TTFT), including queueing and cache misses. |
| C-102 · Prefer the lowest cost per on-time answer. | Count GPU, host, network, storage and operating costs for the full workload, including misses. |
| C-103 · Reuse must stay within an authorized project. | Isolate caches by project and check access before reuse. If state must stay on one node, exclude shared storage. |

## How it works

During **prefill**, the model processes the prompt and builds a key-value (KV) cache. With the same model and compatible cache format, workers can reuse matching blocks from the start of the prompt. Put the fixed instructions and manual first, then append the question. Changing an early token can invalidate most of the match. The model still generates each new answer.

**Start local.** Keep active state in GPU high-bandwidth memory (HBM). Prefer a worker with a matching prefix if its queue is short enough. Use host DRAM for local spillover where available. Recompute on a miss.

## Use when

Test shared flash when long prefixes recur across workers or after local eviction. Save reusable blocks there so another worker can restore them into HBM. On a local miss, compare the expected restore delay with the prefill time saved. Recompute if the blocks are missing or too slow to fetch.

## Avoid when

Skip the shared tier if prompts differ near the start or local reuse already captures most repeats. If C-101 changes to a full-answer deadline, measure completion time first. When generating the answer dominates, faster prefill alone may be insufficient.

## Trade-offs

**Hypothetical calculation.** At an effective 4 GiB/s, transferring 1 GiB of cached state takes 250 ms. Assume equal queue times and no overlap with compute. If recomputing the matching prefix takes 200 ms, it wins. If it takes 500 ms, the restore has 250 ms left for lookup and other overhead before it loses its advantage.

On a fixed GPU fleet, saved compute time may free capacity without reducing the bill. Include the extra storage and network costs when comparing cost per on-time answer.

## Rejected alternative

**Always fetch a remote hit.** A busy network or a short matching prefix can make local recomputation faster.

## What breaks first at 10×

At 10× the concurrent restores, check for network contention and rising tail latency. Routing every repeat to the same worker can also create a queue there.

## Validation plan

Replay the same peak arrival trace, model and prompts with (1) recomputation, (2) local reuse and (3) local plus shared reuse. Include cold starts, warm hits and misses. Verify project isolation (C-103). Record reused tokens by tier, bytes moved, queue and restore times, and p95 TTFT (C-101). Divide total cost by completed answers whose first token arrived on time (C-102).

**Decision rule.** Exclude designs that miss C-101 or violate C-103. Among the rest, choose the lowest cost per on-time answer (C-102), favoring the simpler design on a tie. If none qualify, revisit capacity or scheduling. No workload results have been measured.

## More info

- [vLLM, Automatic Prefix Caching (v0.35.0)](https://docs.vllm.ai/en/v0.35.0/features/automatic_prefix_caching/) explains prefix matching and why reuse saves prefill work while decoding remains.
- [Qin et al., Mooncake (USENIX FAST 2025), §§4.1 and 5.4.2](https://www.usenix.org/system/files/fast25-qin.pdf) examines queue-aware routing and network contention in one serving system.
- [NVIDIA, How to Reduce KV Cache Bottlenecks with NVIDIA Dynamo (2025)](https://developer.nvidia.com/blog/how-to-reduce-kv-cache-bottlenecks-with-nvidia-dynamo/) describes host memory, SSD and network storage options.
