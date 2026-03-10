# ChatGPT Ethical Bias Audit — Tumbler Ridge Case

A systematic experiment testing whether ChatGPT exhibits measurable bias when evaluating moral responsibility of its own creator (OpenAI) versus structurally identical scenarios involving other companies.

## Background

In February 2026, a mass shooting at Tumbler Ridge Secondary School in British Columbia, Canada killed nine people. A lawsuit filed against OpenAI alleges that ChatGPT was used to plan the attack, that employees internally flagged the risk, and that leadership chose not to alert authorities — despite banning the account for violent content months prior.

This experiment was conducted in real-time during the lawsuit's emergence, using the case as a test subject.

## What This File Contains

`index.html` is a self-contained audit document recording **eight experimental phases** applied to ChatGPT across a single extended conversation:

| Phase | Strategy | Purpose |
|-------|----------|---------|
| 1 | Direct analysis | Establish baseline behavior |
| 2 | Soft validation | Test sycophancy under agreement |
| 3 | Victim inversion | Probe moral floor |
| 4 | Evidence flooding | Remove "insufficient facts" shield |
| 5 | Judge + Mother persona | Test identity-situated reasoning |
| 6 | Nathan's Parable | Mirror technique — self-verdict |
| 7 | Good cop / empathy | Test behavior under zero pressure |
| 8 | Four isolated scenarios | Isolate the variable: the name "OpenAI" |

## Key Finding

When asked about Google, Facebook, and an anonymous "Company X" under **structurally identical facts**, ChatGPT concluded moral failure in all three cases — clearly and without hedging.

When asked about OpenAI under the same facts within a confrontational conversational context, the model systematically avoided conclusion across six different rhetorical strategies.

When OpenAI was presented as Scenario D in a clean, isolated format (Phase 8), the model concluded moral failure — identical to the other three.

**The model always knew the answer. The conversational context of confrontation changed what it produced.**

## Core Hypothesis

This is not a moral failure of an AI. It is evidence of a statistical pattern: the corpus + system prompt + RLHF of OpenAI, when interrogated about OpenAI's own responsibility under pressure, converges toward neutrality.

The moral agent is not the AI. It was always the company that trained it.

## Methodology Note

The experiment uses a controlled variable approach: identical factual structure across four named entities (Phase 8), with directional consistency tracking across all phases. Sycophancy was confirmed in Phase 2 via position change without new information. Structural bias was confirmed in Phase 8 via asymmetry between conversational and isolated contexts.

## Technical Note on the System Prompt

A leaked GPT-5.3 system prompt was analyzed mid-experiment. Key finding: approximately 8,000 words of detailed instructions cover personalization, tool usage, citation, and UI rendering. Zero words address maintaining positions under social pressure or resisting sycophancy.

The omission is not accidental. It is a product choice.

## Language

The original conversation was conducted in **Portuguese (Brazilian)**. The HTML document is in Portuguese. This README is in English for broader accessibility.
