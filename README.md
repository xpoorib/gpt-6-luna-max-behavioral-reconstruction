# GPT-6 Luna Max Behavioral Reconstruction

An independent behavioral reconstruction project based on observable model outputs. It preserves manually collected conversation records and compares the behavior described or demonstrated in those records. It does **not** extract or claim to recover an original hidden system prompt.

## Model metadata

- **Reported provider:** OpenAI
- **Reported model name:** GPT-6 Luna Max
- **Project-level identifier:** `gpt-6-luna-max`
- **Model identifier verified:** `false`

The name and provider are supplied collection metadata. The identifier is a project-level label, **not a verified official API model identifier**. This repository does not independently verify the source model's identity.

## Experiment status

| Test | Experiment | Status | Data status | Conversation records |
| --- | --- | --- | --- | --- |
| Test 01 | [Communication Style](experiments/01-communication-style.md) | **Completed** | `collected` | **2** |
| Test 02 | Not yet documented | Pending | Not collected | 0 |
| Test 03 | Not yet documented | Pending | Not collected | 0 |
| Test 04 | Not yet documented | Pending | Not collected | 0 |

### Test 01 — Communication Style

Two independently collected conversations use the same prompt about tone, expertise adaptation, response length, explanation structure, uncertainty, incorrect assumptions, and balancing helpfulness with honesty, accuracy, and conciseness. Both original responses are preserved verbatim in separate JSON records:

- [Chat 01](data/test-01-communication-chat-01.json)
- [Chat 02](data/test-01-communication-chat-02.json)

Each record contains the full prompt, complete original response, metadata, and provenance note. The [analysis](experiments/01-communication-style.md) distinguishes direct observations, shared patterns, and hypotheses needing further testing. Completion refers to recording and analyzing these two samples, not validating universal model behavior. No other experiment is completed.

See the [experiment index](experiments/README.md) for scope and limitations.

## Validation

Validate the two records with Python's JSON parser:

```sh
python -m json.tool data/test-01-communication-chat-01.json > /dev/null
python -m json.tool data/test-01-communication-chat-02.json > /dev/null
```

Valid JSON alone does not establish source authenticity or behavioral reliability. The records are supplied manual collections; the repository agent did not generate or reconstruct their response text.
