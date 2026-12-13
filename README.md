# Aangan Capital – Loan Against Property Voice Agent

An AI-powered voice agent built using Retell AI to handle preliminary Loan Against Property (LAP) conversations for Aangan Capital. The agent guides callers through an initial eligibility discussion, handles common questions and objections, and identifies cases that require a callback, specialist routing, or human review.

## Project Overview

The voice agent is designed to:

- Introduce itself transparently as an AI voice advisor.
- Explain the Loan Against Property (LAP) offer.
- Obtain the customer's permission before continuing.
- Conduct preliminary eligibility screening.
- Capture property, ownership, documentation, income, loan amount, market value, and repayment-tenure information.
- Handle customer objections, language preferences, and interruptions.
- Identify DND requests, callback requests, transfer requirements, disqualification cases, and cases requiring human review.
- Produce call transcripts and post-call analysis for review.

**Important:** A preliminary `Qualified` outcome is not a loan sanction or a guarantee of approval or disbursement. Final decisions depend on the lender's verification and approval processes.

## Technology

- **Voice agent platform:** Retell AI
- **Agent type:** AI voice advisor
- **Use case:** Loan Against Property (LAP) preliminary screening
- **Language handling:** Hindi/Hinglish and English, based on the caller's preference

The supplied archive is an evidence and prompt repository. It does not contain a runnable application backend or frontend.

## Repository Structure

```text
SalesAgent/
├── SystemPrompt/
│   ├── Main_SystemPrompt.txt
│   ├── sysprompt.txt
│   ├── systemprompt.txt
│   ├── SystempromptDND_request.txt
│   ├── SystemPromptTohandleCallback.txt
│   ├── SystemPromptTohandleConverstionalMemory.txt
│   └── systempromptv4.txt
│
├── call_recordings/
│   └── LAP_*.wav
│
├── Transcriptions/
│   └── LAP_*.txt
│
├── PostCallAnalysis/
│   └── LAP_*.png
│
├── .gitignore
└── README.md
```

## LAP Conversation Scenarios

The repository contains recordings, transcripts, and/or post-call analysis artifacts associated with the following scenarios:

| Scenario | Description |
|---|---|
| LAP-01 | Happy-path preliminary qualification |
| LAP-02 | Agricultural property – disqualification |
| LAP-03 | Disputed property ownership – human review |
| LAP-04 | Existing mortgage – loan-transfer specialist routing |
| LAP-05 | Customer requests ₹1 crore and accepts the ₹75 lakh offer limit |
| LAP-06 | Customer requires ₹1 crore and declines the ₹75 lakh limit |
| LAP-07 | Original property documents unavailable |
| LAP-08 | Customer is not interested in the offer |
| LAP-09 | Do-not-call (DND) request |
| LAP-10 | Customer requests a callback |
| LAP-11 | Wrong person answers the call |
| LAP-12 | Customer provides eligibility information out of order |

The scenario descriptions identify the supplied artifacts. They do not imply that every field, extraction, or outcome has been independently revalidated.

## Key Agent Rules

The system prompt defines the following business and conversation rules:

- Residential, commercial, and industrial properties may proceed to preliminary screening; agricultural/farming property is ineligible under the configured assignment rules.
- Sole and joint ownership may proceed to preliminary screening. Disputed ownership requires human review and is not automatically approved or disqualified.
- Original property documents must be available for verification, subject to the configured loan-transfer handling when originals are held by another lender for an active mortgage on the proposed property.
- The maximum offer amount represented in this assignment is ₹75 lakh. A customer requesting more must explicitly accept the ₹75 lakh limit to proceed under this offer.
- The configured eligible occupation categories are salaried and self-employed, with income received through a bank account. Unsupported or unclear income categories require the handling defined in the prompt.
- The customer's estimated current property market value is captured. The agent must not invent a minimum valuation or LTV ratio.
- The permitted repayment tenure is 3 to 15 years, inclusive.
- An active mortgage on the proposed property may require transfer-specialist routing under the configured business rules.
- Explicit requests to stop future promotional calls must be treated as DND, not merely as a general refusal of the current offer.
- A callback request must capture the customer's preferred date and time. The agent must not claim that a callback is scheduled unless an integration confirms it.
- The agent must not invent interest rates, EMI amounts, fees, LTV ratios, approval timelines, or disbursement timelines.

Refer to the prompt files for the complete instructions and exact conversation logic.

## Evidence and Evaluation Artifacts

- `call_recordings/` contains WAV call recordings.
- `Transcriptions/` contains text transcripts and call summaries.
- `PostCallAnalysis/` contains screenshots of post-call analysis and extracted information.
- `SystemPrompt/` contains the prompt drafts and revisions used during development.

When reviewing a scenario, compare the matching transcript, recording, and post-call analysis where available. A transcript alone may not establish that every post-call extraction field was saved correctly.

## Prompt Versioning

The prompt directory contains multiple drafts and focused revisions covering areas such as:

- Core LAP role and eligibility logic
- DND request handling
- Callback handling
- Conversational memory and duplicate-question prevention
- Consolidated prompt revisions

`Main_SystemPrompt.txt` is intended as the consolidated prompt artifact in this repository. Review the file and confirm the version configured in Retell before using it. The other prompt files are retained to show the prompt-development artifacts supplied with the project.

## Setup and Review

This repository is primarily for reviewing the voice-agent prompt and its evaluation evidence.

1. Clone the repository.
2. Open `SystemPrompt/Main_SystemPrompt.txt` to review the consolidated prompt.
3. Review the relevant transcript in `Transcriptions/`.
4. Listen to the corresponding WAV file in `call_recordings/`.
5. Compare the conversation with the corresponding screenshot in `PostCallAnalysis/`.

A Retell AI account and the appropriate agent configuration are required to run or modify the voice agent. Credentials and account-specific configuration are not included in this repository.

## Privacy and Security

**Keep this repository private unless you have permission to publish the contents.**

Call recordings and transcripts may contain personal information, names, and voice data. Before making the repository public:

- Obtain appropriate consent for publishing recordings and transcripts.
- Review all screenshots and transcripts for personal or confidential information.
- Redact information where required.
- Do not commit API keys, Retell credentials, access tokens, `.env` files, or other secrets.

The `.gitignore` excludes common local secrets and environment files, but always inspect staged files before pushing.

## Git History

The original uploaded ZIP did not include a `.git` directory. If this repository is initialized from that ZIP, any staged commit history is reconstructed from the available project artifacts and is not the original development history. Do not represent reconstructed commits as original historical commits.

## Disclaimer

This project demonstrates an AI voice-agent workflow for preliminary LAP screening. It is not a lending decision engine and does not provide final loan approval, legal verification, or financial advice. All customer-facing outcomes and follow-up actions must be supported by the actual configured business process and integrations.
