# Effects of Prompting Strategy and Human–LLM Refinement on Agile Requirements Engineering Artifacts: A Controlled Experiment

Master's thesis in Software Engineering, Blekinge Institute of Technology (BTH), December 2026.

**Authors:** Benyam Neamen and Sajid Saleem Begum  
**Supervisor:** Professor Krzysztof Wnuk

## Overview

This study investigates how Structured and Unstructured prompting and participant-directed Human–LLM refinement affect the semantic traceability of user stories and acceptance criteria and the time required for refinement.

## Repository Contents

| File | Description |
| --- | --- |
| [b-logs.csv](b-logs.csv) | Experimental workflow and timing logs. |
| [gold_standard.json](gold_standard.json) | Scenario-specific gold standards for artifact evaluation. |
| [materials.json](materials.json) | Experimental materials. |
| [pilotexp.json](pilotexp.json) | Pilot experiment-related materials or data. |

## Experiment

- 26 participants using GPT-4.1.
- Two scenarios: Order Picking and Outbound Shipping.
- Two prompting conditions: Structured and Unstructured.
- 52 initial artifacts, 52 participant-final artifacts and 47 completed automated controls.

## Evaluation

- **Semantic Traceability Jaccard (STJ):** TP / (TP + FP + FN) × 100.
- **Human Refinement Time (HRT):** T3 − T2, representing elapsed time from review start to final submission, not active human effort.

Refer to the thesis for the detailed methodology, scoring procedures, results and limitations. Research data should be handled in accordance with applicable ethical and data-protection requirements.
