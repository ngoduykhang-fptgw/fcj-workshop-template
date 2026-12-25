---
title: "Week 8 Worklog"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Weekly Focus
Studying the intent-extraction component, refining prompts, and reviewing structured output through local testing.

## Activities
- Analyzed the `fabric-intent-extractor` repository and its Java 21 / Maven project structure.
- Studied the proposed Llama 3.2 Instruct 3B Q4_K_M local workflow and communication with llama.cpp.
- Reviewed the use of Jackson and JSON Schema concepts for processing and validating structured output.
- Refined the prompt list and output-field definitions based on the project's fabric-recommendation requirements.
- Executed a local compile/run flow and observed an HTTP 200 response from the chat-completion endpoint.
- Tested a Vietnamese fabric-related request involving fabric type, season, material, and a price condition.
- Identified an interpretation issue: the phrase “trên 200000” was represented as a target price instead of a lower-bound condition.

## Learning and Progress
- Gained practical exposure to Java/Maven execution and local API testing.
- Improved understanding of prompt refinement and Vietnamese intent extraction.
- Recognized the need to align prompt instructions, JSON output fields, and numerical conditions.
- Learned that a successful HTTP response does not necessarily mean the extracted meaning is correct.

## Reflection
The local test provided a concrete case for further prompt refinement and output validation. It did not establish that the complete AI workflow was finished.
