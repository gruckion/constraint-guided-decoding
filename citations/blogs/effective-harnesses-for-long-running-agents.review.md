# Review: Effective Harnesses for Long-Running Agents

**Reviewed Article:** [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

**Relevance to CGD Research:** High

---

## Summary

This is an excellent piece from Anthropic's engineering team that directly validates several assumptions underlying our Constraint Guided Decoding (CGD) research. The article addresses how AI agents struggle when working across multiple context windows and presents a two-part solution using specialized initializer and coding agents.

## The Core Problem

Long-running agents must work across multiple context windows, but each new session starts with no memory. The article uses the analogy of engineers working in shifts where each new engineer has no idea what happened before. This is precisely the context pollution problem our CGD approach aims to prevent at a more granular level.

## Two Key Failure Modes Identified

1. **One-shotting**: Claude tries to do too much at once, runs out of context mid-implementation, and leaves features half-done and undocumented. The next session has to guess what happened and wastes time getting things working again.

2. **Premature victory**: After some features are built, later agent instances see progress and declare the job done too early.

## Anthropic's Two-Part Solution

### Initializer Agent
Runs on the first session and sets up:
- An `init.sh` script for environment setup
- A `claude-progress.txt` file as a log of agent activity
- A comprehensive **feature list** in JSON (200+ features for their claude.ai clone example) with all features initially marked `"passes": false`
- An initial git commit

### Coding Agent
Runs on every subsequent session and:
- Reads progress files and git logs to get up to speed
- Runs a basic end-to-end test before doing anything new
- Works on **one feature at a time** (incremental progress was critical)
- Commits progress to git with descriptive messages
- Updates the progress file
- Only marks features as passing after proper testing (they used Puppeteer MCP for browser automation)

## Practical Session Flow

Each coding session starts with:
1. `pwd` to see the working directory
2. Read git logs and progress files
3. Read the feature list and pick the highest-priority incomplete feature
4. Run the dev server and do a basic sanity test
5. Then start implementing

## Open Questions from Anthropic

They note it's still unclear whether a single general-purpose agent beats a multi-agent architecture with specialized testing, QA, and cleanup agents. The demo was also optimized for full-stack web dev specifically.

---

## Relevance to Our CGD Research

### Direct Validation of Our Hypothesis

This article provides strong empirical support for our core hypothesis. Anthropic's findings demonstrate that:

1. **Context window pollution is a real and significant problem** — Their observation that "compaction isn't sufficient" and that agents leave "features half-implemented and undocumented" directly aligns with our concern about polluting the context window with iterative fix attempts.

2. **Post-hoc correction is expensive** — The article states agents "spend substantial time trying to get the basic app working again" when they have to guess at what happened. This validates our claim that allowing the agent to freely decide when to fix issues leads to inefficiency.

3. **Prevention beats correction** — Their solution of structured progress tracking and incremental work is fundamentally a prevention strategy, which parallels our CGD prevention mechanism at the streaming/token level.

### Key Insight: N=10 vs N=2 Connection

Anthropic's approach of breaking work into 200+ discrete features with pass/fail states is conceptually similar to our N=10 sampling strategy. Rather than attempting to one-shot (analogous to N=2 with many fix iterations), they force incremental progress on small units. Our CGD approach achieves this at a finer granularity by:

- Identifying non-transient LSP violations during streaming
- Fixing in a secondary context window before continuing
- Preserving the main context window's coherence

### Where Our Approach Differs

| Anthropic's Approach | Our CGD Approach |
|---------------------|------------------|
| Session-level granularity (across context windows) | Token/streaming-level granularity (within a single generation) |
| Reactive — discovers broken state at session start | Proactive — prevents broken state from entering the context |
| Requires explicit progress files and git commits | Uses LSP as real-time constraint validator |
| Human-inspired workflow patterns | Compiler/LSP-inspired constraint satisfaction |

### Complementary Application

Our CGD method could be used **within** their harness architecture:

1. **Initializer agent** sets up the environment and feature list
2. **Coding agent** uses our CGD streaming adapter to:
   - Generate code with real-time LSP validation
   - Fix non-transient violations in secondary context before they pollute the main context
   - Produce cleaner code that's more likely to pass their end-to-end tests
3. **Result**: Fewer iterations needed per feature, better context utilization, faster wall-clock time

### Testing Insight

Their observation about Puppeteer MCP testing is valuable: "Claude can't see browser-native alert modals through the Puppeteer MCP, and features relying on these modals tended to be buggier as a result."

This highlights that **constraint validation is only as good as the constraint checker**. For our approach, this means:
- LSP coverage and accuracy directly impacts CGD effectiveness
- Transient vs non-transient classification must account for LSP limitations
- Some violations may appear non-transient but are actually LSP false positives

### Multi-Agent Architecture Question

Anthropic's open question about single vs multi-agent architectures is relevant to our design. Our secondary context window for fixing violations could be conceptualized as a specialized "correction agent" that:
- Has a narrow, focused task (fix this specific LSP violation)
- Operates with minimal context (just the violating code and error)
- Returns control to the main agent seamlessly

This is a lightweight form of multi-agent architecture that avoids the coordination overhead of fully separate agents.

---

## Key Takeaways for Our Research

1. **Empirical validation**: Anthropic's struggles with context pollution and iterative fixing support our hypothesis that prevention is better than correction.

2. **Granularity matters**: Their session-level solution works but is coarse. Our token-level CGD approach could provide finer-grained control.

3. **Structured constraints help**: Their JSON feature list with `passes: false` states is a form of constraint specification. Our LSP integration provides similar structure automatically.

4. **Testing remains critical**: Even with our CGD approach, end-to-end validation (like their Puppeteer testing) will still be necessary for issues LSP cannot catch.

5. **Integration opportunity**: Our CGD streaming adapter could be integrated into their Claude Agent SDK harness to improve per-session efficiency.

---

## Citation

Young, J. (2025, November 26). *Effective harnesses for long-running agents*. Anthropic Engineering. https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
