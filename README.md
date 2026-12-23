# Loom · #553 and #555

Release comparison of `8c2a6c9` and `7f1f04f` on Apple M4, macOS 27.3 (26C62), Swift 6.4.4, 2×.
Each scene ran five times for 240 frames at 120 Hz per backend.
The JSON files are the unmodified output from LoomLayoutBench. Each revision ran with its own GPUI bundle, built with runtime Metal shaders.
Results are local. Only the Arena reference run can award points.

| Backend | Scene | M instructions/frame | Change | Instructions p95 (M) | Frame ms | Frame p95 ms | mJ/frame | Peak MB | Drops |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| gpui | modal-over-list | 10.669 → 10.573 | -0.90% | 10.683 → 10.615 | 0.654 → 0.953 | 1.823 → 2.553 | 3.731 → 2.869 | 262.095 → 253.579 | 0 → 1 |
| gpui | player-morph-glass | 8.738 → 8.659 | -0.90% | 8.767 → 8.687 | 0.836 → 0.81 | 2.169 → 2.248 | 2.588 → 3.339 | 231.423 → 231.782 | 0 → 0 |
| ca | modal-over-list | 3.536 → 3.523 | -0.37% | 3.542 → 3.538 | 0.476 → 0.981 | 1.586 → 3.179 | 1.048 → 0.594 | 75.517 → 76.689 | 0 → 1 |
| ca | player-morph-glass | 2.884 → 2.838 | -1.60% | 2.892 → 2.855 | 0.566 → 0.875 | 2.091 → 3.678 | 0.875 → 0.578 | 74.517 → 74.642 | 0 → 0 |

Instructions use the median and nearest-rank p95 of five perRun means. Time and peak memory use the median of the five per-run readings. Frame p95 uses the median of the five frameP95Ms readings.

## Snapshots

- gpui / modal-over-list — 8/8 identical, at most 0 pixels different
- gpui / player-morph-glass — 8/8 identical, at most 0 pixels different
- ca / modal-over-list — 6/8 identical, at most 183 pixels different
- ca / player-morph-glass — 5/8 identical, at most 347 pixels different

## Reproduction

```sh
bash Devkit/gpui/build.sh --locked --features gpui_renderer_metal/runtime_shaders
LOOM_BENCH=1 swift build --disable-sandbox --build-system native --scratch-path .build/bench -c release --product LoomLayoutBench -j 6
for backend in gpui ca
do
  .build/bench/release/LoomLayoutBench --backend "$backend" --scenario modal-over-list,player-morph-glass --json "$backend.json" --snapshots "$backend"
done
```

The two revisions used separate worktrees. On the candidate, pass --compare with the corresponding baseline JSON. LOOM_GPUI_BUNDLE points to the appropriate bundle.

## Reverse-order check on gpui

The candidate ran first, then the baseline, without snapshot capture. Each ran 3 times. Both the initial result and this check are included.

| Scene | M instructions/frame | Change | Instructions p95 (M) | Frame ms | Frame p95 ms | mJ/frame | Peak MB | Drops |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| modal-over-list | 10.583 → 10.592 | +0.09% | 10.587 → 10.606 | 0.832 → 0.753 | 2.103 → 1.946 | 3.007 → 3.167 | 236.892 → 237.642 | 0 → 0 |
| player-morph-glass | 8.745 → 8.674 | -0.81% | 8.777 → 8.683 | 0.754 → 1.264 | 1.765 → 3.155 | 3.681 → 1.663 | 224.11 → 227.47 | 0 → 0 |

## Reverse-order check on ca

The candidate ran first, then the baseline, with snapshot capture. Each ran 2 times. Both the initial result and this check are included.

| Scene | M instructions/frame | Change | Instructions p95 (M) | Frame ms | Frame p95 ms | mJ/frame | Peak MB | Drops |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| modal-over-list | 3.521 → 3.5185 | -0.07% | 3.522 → 3.521 | 0.9645 → 0.8155 | 3.4765 → 2.953 | 0.5625 → 0.7975 | 75.7355 → 75.978 | 2 → 0 |
| player-morph-glass | 2.8175 → 2.824 | +0.23% | 2.819 → 2.831 | 1.0145 → 0.9795 | 3.917 → 3.7675 | 0.2555 → 0.327 | 73.048 → 73.7745 | 0 → 0 |

## Additional unpaced GPUI run

One unpaced run per scene checks execution only. The animation pacing and frame submissions differ from the main measurements.

- before — 34 of 35 completed. chat-albums-loading failed with status 11

- after — 34 of 35 completed. everything-window failed with status 11

In a separate isolated attempt the base reproduced the chat-albums-loading crash with repeated GPUIMirror.markClean calls.

## Repeated Core Animation captures

- base against itself — 11/16 identical, up to 350 of 707,200 pixels changed
- candidate against itself — 12/16 identical, up to 350 of 707,200 pixels changed
- second cross-revision pair — 12/16 identical, up to 554 of 707,200 pixels changed

## Isolated unpaced retries

- before — 1/2 completed. chat-albums-loading
- after — 1/2 completed. chat-albums-loading

The first sweep crashed in chat-albums-loading on the base and everything-window on the candidate. A two-scene retry completed chat-albums-loading on both revisions and hit status 11 in everything-window on both. Both crash logs showed repeated GPUIMirror.markClean calls. No change to that method is included.
