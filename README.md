# Constraint Guided Decoding for Agentic Code Generation

## Overview

We're building a mobile app using AI, which serves as a way to test our main product: an agentic harness that can handle generic user requests involving code creation.

## Our Edge

The harness will work with SOTA models.

### Key Facts

1. Having an agentic harness where the LLM can output incorrect code which it then uses tools on to fix iteratively does not produce better results than producing N samples and picking the best one.
2. Producing 10 examples with 1 LLM chat completion iteration to fix produces better results than producing 2 examples with 10 iterations to fix.
3. However producing N=10 samples is costly.

## Our Hypothesis

An LLM operating within an agentic harness is free to decide to use tools it can overcome issues that are identified by an LSP but inefficiently and at the cost of:
- Polluting the context window
- Additional token in/out cost
- Increased wall time to action the task
- Increased risk of exhausting the context window before the task is complete

## Proposed Method

We propose a novel method that combines two separate well-researched areas:
- **Constraint Guided Decoding (CGD)**
- **Instruction Based Following (IBF)**

Using a prevention technique where the LLM is tasked with reproducing the code output with the correction from the first identified non-transient LSP violation within a secondary context window.

### Transient vs Non-Transient LSP Violations

Our method efficiently determines if the LSP violation is transient or non-transient:

- **Transient violations**: The LLM is refactoring the underlying code that has caused the LSP violation and hence it is expected to cause a violation and it will be fixed in subsequent steps.
- **Non-transient violations**: Incorrect solutions, likely hallucinations, that require the LLM to fix immediately before continuing further.

## Benefits of Our Approach

Using this preventative technique we:
- Avoid polluting the context window
- Produce N=10 full samples and apply M<2 fixes that the LLM's context window can see
- Avoid the N=2 full samples and applying up to M=10 fixes that the LLM's context can see

X et al showed N=10 produces measurably better results whilst N=2 produces substantially poorer results. When stopping the LLM and fixing the issue in a secondary context window before continuing in the main context window, we demonstrate the ability to produce superior results without the negatives of the N=10 and N=2 techniques whilst still maintaining the performance gain from N=10 by using a CGD-like process adapter for streaming made applicable to the IBF-like process.

## Background on CGD

CGD is well explored at a token-by-token level using logit bias and controlling the vocabulary but is only applicable when you either:
- Have access to the underlying model, or
- There is an instruct-based model provided via an API that also provides access to logit bias and the vocabulary set

However, an unexplored area of research is the application of CGD in the IBF context where the LLM input is not a Fill In the Middle (FIM) task but is instead a chat completion style request with a broader goal akin to those seen in SWE-bench.

## SWE-bench Context

Within SWE-bench the LLM is tasked with solving coding issues in well-established open source code repositories hosted on GitHub, where said issue is visible within GitHub's Issue tracker which is linked to the exact human-made change to resolve the issue and the human provides tests that can be re-executed to check if the issue remains fixed and doesn't break in future.

SWE-bench establishes a workspace where the agent has access to:
- The issue
- Final tests
- Code base in the state before the human fix

The agent must then resolve the issue without modifying the project configuration file or the tests. The agent is considered to pass if it produces a fix that results in the tests passing.

## Core Thesis

Constraint guided decoding and identifying the first mistake within the code in the LLM's streamed output and then fixing and re-streaming from that location as a prevention mechanism will outperform the current SOTA agentic approach of produce code, allow agent to decide.
