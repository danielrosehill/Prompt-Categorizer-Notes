# Prompt Categorizer Notes

In-progress notes for a sub-component of a larger agentic-pipeline project: a small classification model that breaks a raw prompt into its constituent elements so each can be routed and parameterized independently downstream.

## Problem

Real-world inputs to agentic workflows — particularly voice notes captured as raw transcripts — are rarely clean, single-purpose prompts. A single utterance often interleaves an instruction, the surrounding context the model needs to answer well, and workflow-specific directives meant for a non-LLM consumer (e.g. a human host).

To support graph-based agentic pipelines that parameterize each of these elements as a separate track, the input needs to be decomposed reliably and cheaply at the edge.

## Target categories

The classifier separates a prompt into the following constituent elements:

- **Prompt** — questions or instructions directed at the AI. The thing the model is actually being asked to do.
- **Context** — surrounding information intended to improve the quality and accuracy of inference. Not a question; supporting material.
- **Host instructions** — a workflow-specific element (initially scoped to a podcasting use case) providing instructions for human hosts rather than for the AI.

The category set is intentionally small and pipeline-scoped. It is not meant to be a general-purpose taxonomy of utterance types.

## Goals

- Train a **reliable, small** classification model — latency, cost, and local deployability matter more than benchmark scores.
- Operate on **dynamic context extraction** at the input edge of agentic workflows — particularly voice-note capture where a single transcript contains multiple discrete elements.
- Emit cleanly separated tracks (prompt / context / host-instructions) so that **graph-based agentic pipelines** can parameterize each element as an independent input.
- Tolerate transcript-style input: disfluencies, run-on phrasing, missing punctuation, and mis-segmented sentences.

## Non-goals (for now)

- A general-purpose intent or dialogue-act classifier.
- Anything that requires a large model or cloud inference at the categorization step.
- Speaker diarization, summarization, or downstream generation — those are separate stages.

## Status

Notes-stage. This repository is a working scratchpad for the sub-project; design decisions, dataset notes, and model experiments will be added here as the work progresses.
