---
title: "Week 7 Worklog"
date: 2026-11-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Week 7 Objectives
Study the intent-extraction component, refine the prompt list and output fields, and review local testing observations.

## Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
|---|---|---|---|---|
| Thursday, 26/11/2026 | Analyzed the fabric-intent-extractor repository and its Java 21 and Maven project structure. | 26/11/2026 | 26/11/2026 | fabric-intent-extractor repository |
| Friday, 27/11/2026 | Studied the proposed Llama 3.2 Instruct 3B Q4_K_M local workflow and communication with llama.cpp. | 27/11/2026 | 27/11/2026 | [llama.cpp repository](https://github.com/ggml-org/llama.cpp) |
| Monday, 30/11/2026 | Reviewed the use of Jackson for processing JSON data in Java. | 30/11/2026 | 30/11/2026 | [Jackson documentation](https://github.com/FasterXML/jackson) |
| Tuesday, 01/12/2026 | Studied JSON Schema concepts for describing and validating structured output. | 01/12/2026 | 01/12/2026 | [JSON Schema documentation](https://json-schema.org/learn) |
| Wednesday, 02/12/2026 | Refined the prompt list and output-field definitions based on fabric-recommendation requirements. | 02/12/2026 | 02/12/2026 | Prompt list and output-field notes |
| Thursday, 03/12/2026 | Executed a local compile and run flow and observed an HTTP 200 response from the chat-completion endpoint. | 03/12/2026 | 03/12/2026 | Local test notes and fabric-intent-extractor |
| Friday, 04/12/2026 | Tested a Vietnamese fabric-related request and recorded an issue with the interpretation of the phrase “trên 200000”. | 04/12/2026 | 04/12/2026 | Local test notes |

## Week 7 Achievements
Refined the prompt list and structured output definitions, and gained practical exposure to local Java/Maven execution and API testing. One test showed that “trên 200000” was interpreted as a target price rather than a lower-bound condition. An HTTP 200 response did not establish semantic correctness or completion of the full AI workflow.
