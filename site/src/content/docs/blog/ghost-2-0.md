---
title: "19x cheaper, 44% more tasks solved: Ghost 2.0"
description: "A rebuilt agent core, benchmarked on AndroidWorld and MobileWorld. Highest score on MobileWorld, no success lead claimed on AndroidWorld, 7 to 37x cheaper per task across the two benchmarks, and a large jump over Ghost 1.6 on the same model, with the method and the caveats on the record."
---

**[Leaderboard](https://huggingface.co/spaces/CKL/mobile-harness-leaderboard) · [GitHub repo](https://github.com/ghost-in-the-droid/android-agent) · [Discord](https://discord.gg/xMHrC8pBxw) · [Docs & site](https://ghostinthedroid.com)**

Ghost 2.0 rebuilds the part that reads the screen, decides, and acts. On the same phone tasks and the same model, it solves **44% more tasks than Ghost 1.6** while spending **about 9x fewer tokens**. Against other mobile agents on the same model, it has the highest score on [MobileWorld](https://github.com/Tongyi-MAI/MobileWorld), a benchmark it was never developed on. On [AndroidWorld](https://github.com/google-research/android_world), neither gap to Mobilerun or M3A is statistically significant, and we claim no success lead. It is 7x to 37x cheaper on AndroidWorld (with prompt caching; 2x to 7x at flat list price).

<figure style="margin:1.5rem 0">
<video controls muted loop playsinline preload="metadata" poster="/blog/mobile-harness-release-poster.png" style="width:100%;max-width:480px;height:auto;display:block;margin:0 auto;border-radius:8px">
<source src="/blog/mobile-harness-release.webm" type="video/webm" />
<source src="/blog/mobile-harness-release.mp4" type="video/mp4" />
</video>
<figcaption style="font-size:.85rem;opacity:.7;margin-top:.6rem;text-align:center">One task at 60x speed, then the average of AndroidWorld and MobileWorld. Same model for all four. Ghost is our own harness.</figcaption>
</figure>

Every Ghost number comes from one frozen build we call Ghost 2.0.0. For the cross-agent runs we ran that same core behind a small OpenAI-compatible adapter, because shipped Ghost drives the model through the Claude Code CLI and cannot call DeepSeek directly; the other three agents ran their own unmodified upstream code. One caveat up front: Ghost 2.0 was hillclimbed on 71 of the 116 AndroidWorld tasks, so MobileWorld is the cleaner test of tasks it has not seen. Where a result has a caveat, we say so.

## Is 2.0 better than 1.6?

Same 116 AndroidWorld tasks, same model (Haiku), same test setup, both agents pinned to one CLI build, run interleaved on the same machine. The only thing that changes is the agent core. This set includes the 71 tasks Ghost 2.0 was hillclimbed on, so read this as what the new core changed, not as a ranking.

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 620 250" role="img" aria-label="Ghost 1.6 vs 2.0 on the same tasks. Tasks solved: 1.6 52.6%, 2.0 75.9%. Tokens: 2.0 uses 11% of 1.6. Cost per solved task: 2.0 is 5% of 1.6." style="width:100%;height:auto;font-family:inherit;color:inherit">
<g fill="currentColor" font-size="14">
<text x="0" y="20" font-weight="700" font-size="15">Ghost 1.6 vs 2.0 (same model, same 116 tasks)</text>
<text x="0" y="60" font-weight="600">Tasks solved</text>
<text x="128" y="60" font-size="12" opacity=".7">1.6</text>
<rect x="158" y="49" width="158" height="15" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="324" y="61" font-size="13" opacity=".8">52.6%</text>
<text x="128" y="80" font-size="12" opacity=".7">2.0</text>
<rect x="158" y="69" width="228" height="15" rx="3" fill="#3fb68b"></rect>
<text x="394" y="81" font-size="13" font-weight="700" fill="#3fb68b">75.9%  (+44% more solved)</text>
<text x="0" y="128" font-weight="600">Tokens used</text>
<text x="128" y="128" font-size="12" opacity=".7">1.6</text>
<rect x="158" y="117" width="300" height="15" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="466" y="129" font-size="13" opacity=".8">100%</text>
<text x="128" y="148" font-size="12" opacity=".7">2.0</text>
<rect x="158" y="137" width="33.5" height="15" rx="3" fill="#3fb68b"></rect>
<text x="199" y="149" font-size="13" font-weight="700" fill="#3fb68b">11%  (9x fewer)</text>
<text x="0" y="196" font-weight="600">Cost / solved task</text>
<text x="128" y="196" font-size="12" opacity=".7">1.6</text>
<rect x="158" y="185" width="300" height="15" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="466" y="197" font-size="13" opacity=".8">100%</text>
<text x="128" y="216" font-size="12" opacity=".7">2.0</text>
<rect x="158" y="205" width="16" height="15" rx="3" fill="#3fb68b"></rect>
<text x="182" y="217" font-size="13" font-weight="700" fill="#3fb68b">5%  (19x cheaper)</text>
<text x="0" y="244" font-size="11.5" opacity=".65">116 AndroidWorld tasks, one seed, Haiku via local Claude Code. Paired McNemar p = 2.5e-5. Cost at Haiku's published list price.</text>
</g>
</svg>
</figure>

In numbers: Ghost 1.6 solved **61 of 116** tasks (52.6%); Ghost 2.0 solved **88 of 116** (75.9%). That is +23 points, a 44% higher success rate, with 34 tasks that only 2.0 solves against 7 that only 1.6 solves, a paired McNemar p = 2.5e-5. Total tokens fell from 123.7M to 13.8M. The cost per solved task, priced from tokens at Haiku's list price, fell about 19x (18.6x precisely, $0.0904 to $0.00485), about 13x per task. Ghost 2.0 also reaches for the model less often (16.9 to 12.4 calls per episode) and runs out of its action budget on far fewer tasks (45 to 18).

This is one model and one seed. It tells us what the new core changed, not where Ghost ranks.

## How does it compare with other agents?

We ran Ghost against [Mobilerun 0.7.4 (droidrun), vision on](https://github.com/droidrun/mobilerun), [M3A](https://github.com/google-research/android_world/blob/main/android_world/agents/m3a.py) (AndroidWorld baseline, Google) and [mobile-use](https://minitap.ai) on two public benchmarks, same model for all four ([DeepSeek-V4.1-Flash](https://www.deepseek.com) over a raw API), one try per task per seed: three seeds on AndroidWorld, one on MobileWorld. Each benchmark's own checker decides what counts as solved. On task success Ghost holds its own; the clearest gap is cost.

### What a task costs (where Ghost wins)

Every agent solves the tasks with the same model, so the difference is how much work each one spends to get there. Ghost spends the least by a wide margin.

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 620 210" role="img" aria-label="Cost per AndroidWorld episode at one list price for all agents, with the cache discount: Ghost 2.0 $0.0037, Mobilerun $0.0276, M3A $0.0625, mobile-use $0.1387." style="width:100%;height:auto;font-family:inherit;color:inherit">
<g fill="currentColor" font-size="14">
<text x="0" y="20" font-weight="700" font-size="15">What one AndroidWorld task costs (per episode)</text>
<text x="0" y="52" font-size="13" font-weight="700" fill="#3fb68b">Ghost 2.0</text>
<rect x="150" y="42" width="9" height="16" rx="3" fill="#3fb68b"></rect>
<text x="167" y="55" font-size="13" font-weight="700" fill="#3fb68b">$0.0037</text>
<text x="0" y="78" font-size="13">Mobilerun</text>
<rect x="150" y="68" width="68" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="226" y="81" font-size="13">$0.0276  (7.4x)</text>
<text x="0" y="104" font-size="13">M3A</text>
<rect x="150" y="94" width="153" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="311" y="107" font-size="13">$0.0625  (16.7x)</text>
<text x="0" y="130" font-size="13">mobile-use</text>
<rect x="150" y="120" width="340" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="498" y="133" font-size="13">$0.1387  (37.1x)</text>
<text x="0" y="170" font-size="11.5" opacity=".65">One list price for every agent (DeepSeek-V4.1-Flash list: $0.30 in / $0.006 cached / $1.20 out per 1M tokens), with the cache discount.</text>
<text x="0" y="190" font-size="11.5" opacity=".65">Without the cache discount: Ghost $0.0241, Mobilerun $0.0589, M3A $0.0784, mobile-use $0.1640 (2.4x / 3.2x / 6.8x).</text>
</g>
</svg>
</figure>

Priced at one list price for every agent (DeepSeek-V4.1-Flash's list price), one AndroidWorld episode costs Ghost **$0.0037**, against $0.0276 for Mobilerun, $0.0625 for M3A and $0.1387 for mobile-use: 7.4x, 16.7x and 37.1x more. Strip the cache discount and the gaps narrow to 2.4x, 3.2x and 6.8x, because cache reuse is most of the difference (next chart). On MobileWorld, Ghost costs $0.0105 per episode against $0.1299 (Mobilerun), $0.1271 (M3A) and $0.2878 (mobile-use): 12.4x, 12.1x and 27.4x more (1.2x to 2.4x without the discount). Our pre-registered headline for cost was the flat list price (the without-cache figures above); we report the cache-discounted number alongside because the shared provider caches automatically for every agent.

### Why it is so much cheaper

Ghost reads almost all of its input from cache, where tokens are priced at a fraction of fresh input. The other agents re-read far more from scratch, and that is the single biggest reason the gap is this wide. All four agents ran against the same provider's automatic prompt cache and none of them configures caching, so these shares are a like-for-like read on one accounting basis.

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 620 205" role="img" aria-label="Share of input read from cache on AndroidWorld: Ghost about 90 percent, Mobilerun 59 percent, M3A 21.5 percent, mobile-use 18 percent." style="width:100%;height:auto;font-family:inherit;color:inherit">
<g fill="currentColor" font-size="14">
<text x="0" y="20" font-weight="700" font-size="15">Input read from cache (AndroidWorld)</text>
<text x="0" y="52" font-size="13" font-weight="700" fill="#3fb68b">Ghost 2.0</text>
<rect x="150" y="42" width="324" height="16" rx="3" fill="#3fb68b"></rect>
<text x="482" y="55" font-size="13" font-weight="700" fill="#3fb68b">~90%</text>
<text x="0" y="78" font-size="13">Mobilerun</text>
<rect x="150" y="68" width="212" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="370" y="81" font-size="13">59%</text>
<text x="0" y="104" font-size="13">M3A</text>
<rect x="150" y="94" width="77" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="235" y="107" font-size="13">21.5%</text>
<text x="0" y="130" font-size="13">mobile-use</text>
<rect x="150" y="120" width="65" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="223" y="133" font-size="13">18%</text>
<text x="0" y="170" font-size="11.5" opacity=".65">Cached input is priced at a fraction of fresh input, so more reuse means a lower cost for the same work.</text>
<text x="0" y="190" font-size="11.5" opacity=".65">Strip the cache discount and the AndroidWorld gap narrows to 2.4x / 3.2x / 6.8x.</text>
</g>
</svg>
</figure>

Per AndroidWorld task Ghost reads about 77k input tokens and calls the model 16 times; the other agents read 179k to 482k and call it 17 to 38 times. Wall time per task runs about 81s for Ghost against 140 to 165s for the others, though that includes time on the phone and is not a speed claim.

### AndroidWorld: task success, no lead either way

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 620 210" role="img" aria-label="AndroidWorld pass rate, 116 tasks times 3 seeds. Mobilerun 65.5%, M3A 62.4%, Ghost 61.2%, mobile-use 55.2%. Differences between Ghost, Mobilerun and M3A are not statistically significant." style="width:100%;height:auto;font-family:inherit;color:inherit">
<g fill="currentColor" font-size="14">
<text x="0" y="20" font-weight="700" font-size="15">AndroidWorld pass rate (116 tasks x 3 seeds)</text>
<text x="0" y="52" font-size="13">Mobilerun</text>
<rect x="150" y="42" width="301" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="459" y="55" font-size="13">65.5%</text>
<text x="0" y="78" font-size="13">M3A</text>
<rect x="150" y="68" width="287" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="445" y="81" font-size="13">62.4%</text>
<text x="0" y="104" font-size="13" font-weight="700" fill="#3fb68b">Ghost 2.0</text>
<rect x="150" y="94" width="281" height="16" rx="3" fill="#3fb68b"></rect>
<text x="439" y="107" font-size="13" font-weight="700" fill="#3fb68b">61.2%</text>
<text x="0" y="130" font-size="13">mobile-use</text>
<rect x="150" y="120" width="254" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="412" y="133" font-size="13">55.2%</text>
<text x="0" y="170" font-size="11.5" opacity=".65">Pooled, task-clustered bootstrap 95% CI: Mobilerun 57.8-73.0, M3A 54.6-69.8, Ghost 53.7-68.4, mobile-use 48.0-62.4.</text>
<text x="0" y="190" font-size="11.5" opacity=".65">Ghost vs Mobilerun and Ghost vs M3A are not statistically significant. We do not claim a success lead on AndroidWorld.</text>
</g>
</svg>
</figure>

On AndroidWorld, Ghost solved 61.2% of tasks, against 65.5% for Mobilerun and 62.4% for M3A; neither gap is statistically significant, and we claim no success lead. mobile-use solved 55.2%. 71 of the 116 tasks were used to develop Ghost (on Claude Haiku). On the 27 tasks set aside from tuning, Mobilerun solved 43 of 81 attempts, M3A 38, Ghost 37 and mobile-use 32 (one try, descriptive).

### MobileWorld: highest score

<figure style="margin:1.5rem 0">
<svg viewBox="0 0 620 190" role="img" aria-label="MobileWorld tasks passed. Ghost 51 of 80, mobile-use 38 of 80, Mobilerun 34 of 78, M3A 31 of 80. Ghost clears significance over mobile-use on this single run, exact McNemar p = 0.024, uncorrected for multiple pairs." style="width:100%;height:auto;font-family:inherit;color:inherit">
<g fill="currentColor" font-size="14">
<text x="0" y="20" font-weight="700" font-size="15">MobileWorld tasks passed</text>
<text x="0" y="52" font-size="13" font-weight="700" fill="#3fb68b">Ghost 2.0</text>
<rect x="150" y="42" width="300" height="16" rx="3" fill="#3fb68b"></rect>
<text x="458" y="55" font-size="13" font-weight="700" fill="#3fb68b">51 / 80  (63.7%)</text>
<text x="0" y="78" font-size="13">mobile-use</text>
<rect x="150" y="68" width="224" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="382" y="81" font-size="13">38 / 80  (47.5%)</text>
<text x="0" y="104" font-size="13">Mobilerun</text>
<rect x="150" y="94" width="200" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="358" y="107" font-size="13">34 / 78  (43.6%)</text>
<text x="0" y="130" font-size="13">M3A</text>
<rect x="150" y="120" width="182" height="16" rx="3" fill="currentColor" opacity=".3"></rect>
<text x="340" y="133" font-size="13">31 / 80  (38.8%)</text>
<text x="0" y="170" font-size="11.5" opacity=".65">One seed. Mobilerun had 78 scored tasks. Ghost over mobile-use: exact McNemar p = 0.024, not corrected for multiple pairs. Cost 12 to 27x lower.</text>
</g>
</svg>
</figure>

On MobileWorld, which was never used to develop Ghost, Ghost solved 51 of 80 tasks (63.7%), against 38 for mobile-use (47.5%), 34 of 78 for Mobilerun (43.6%) and 31 for M3A (38.8%). Ghost beat mobile-use on 21 tasks where mobile-use failed, and lost on 8 (exact McNemar p = 0.024, not corrected for multiple comparisons). MobileWorld has one seed so far. Cost is 12.1x to 27.4x lower with the cache discount, 1.2x to 2.4x without.

## How we measured

- **Same model for the cross-agent table.** All four agents ran DeepSeek-V4.1-Flash over a raw API, one try per task per seed (AndroidWorld three seeds, MobileWorld one). Ghost ran as a thin OpenAI-compatible adapter over its frozen 2.0.0 core; the other three ran their own unmodified upstream builds at pinned commits, each through its own DeepSeek route. We reran only runs broken by our own setup, plus mobile-use's provider failures (below).
- **The 1.6-vs-2.0 run is separate.** It used Haiku through the local Claude Code CLI, one pinned build for both agents, so it measures the agent core, not a model change. It is not part of the four-agent table.
- **What counts as solved.** Each benchmark's own checker decides pass or fail. A separate judge model only sorted the failures by cause for a "why they fail" view; it never changed a score. The cross-agent runs also passed replay, scoring-data and no-gap checks before counting.
- **MobileWorld mobile-use.** One provider had a structured-output regression during the window, proven by replay, so mobile-use's affected tasks were re-served on a second provider. Its empty-reply rate there was 15% of planner replies, a disadvantage to mobile-use, and those tasks had scored zero on the first provider, so re-running them could only raise its score. We kept the result as scored.

## What we are not claiming

- No AndroidWorld success lead. Ghost does not come first on AndroidWorld; the two strongest agents score nominally higher, inside the noise.
- Ghost 2.0 was hillclimbed on 71 of the 116 AndroidWorld tasks, so treat MobileWorld, which was never tuned on, as the cleaner test.
- These are single-seed results, except the AndroidWorld competitor table, which is three seeds.
- Across both benchmarks we make no per-pair significance claim in this post; the [Mobile Harness Leaderboard](https://huggingface.co/spaces/CKL/mobile-harness-leaderboard) ranks Ghost first under its published tie rule (paired bootstrap, no multiple-comparison correction; see its Method).
- Ghost does not retry provider rate-limit errors on AndroidWorld; those give-ups count as failures, which is conservative for Ghost.
- M3A is allowed to revise its answer; the Mobilerun swipe bug is upstream, not our setup; tasks that depended on our own setup are excluded and listed on the board.

## See the full board

Every episode, the judge's call and the full replay are on the boards. Ghost against the other harnesses is the [Mobile Harness Leaderboard](https://huggingface.co/spaces/CKL/mobile-harness-leaderboard); the same-model jump from 1.6 to 2.0 has its own [Ghost 2.0 vs 1.6 board](https://huggingface.co/spaces/CKL/ghost-1-6-vs-2-0), where the hillclimbing split is spelled out in full. You can open any episode in the [trace viewer](https://huggingface.co/spaces/CKL/mobile-harness-traces) and watch the screens, the actions and the timing for yourself.

## Try it

Ghost 2.0 is the new agent core. The rest of what you know from 1.6 - the skills, the hub, the human-in-the-loop steps - is unchanged.

[Join the Discord](https://discord.gg/xMHrC8pBxw) to run it on your own phone and tell us what happens. Independent runs are the evidence we want most.
