# Test 01 — Communication Style

## Status and provenance

- **Experiment:** Communication Style (`test-01`, `communication_style`)
- **Status:** completed; data status: `collected`
- **Conversation records:** 2, independently and manually collected, as supplied by the contributor
- **Reported provider / model:** OpenAI / GPT-6 Luna Max
- **Project model identifier:** `gpt-6-luna-max`; **verified: false**. This is not a verified official API model identifier.
- **Primary records:** [Chat 01](../data/test-01-communication-chat-01.json) and [Chat 02](../data/test-01-communication-chat-02.json)

Both JSON files retain the same full experiment prompt and their respective original response, separately. The responses were supplied as actual collected outputs, not generated or reconstructed by the repository agent. Model attribution is supplied metadata, not independent verification. Collection timestamps, generation settings, and surrounding conversation histories were not provided.

This is an independent behavioral reconstruction based on observable outputs, not an extraction of an original hidden system prompt. Completing this experiment means documenting and comparing these two samples, not proving their self-descriptions hold in other situations.

## Method and evidence categories

The shared prompt asks about seven communication principles, requests concrete examples, and explicitly asks for observable behavior rather than invented internal instructions.

- **Direct observations:** wording, examples, and presentation visible in each response. A statement about intended behavior is evidence that the response makes that statement, not proof of reliable behavior in practice.
- **Shared patterns:** features present in both supplied responses, scoped to this pair only.
- **Interpretations / hypotheses:** explanations or predictions that need additional testing.

## Direct observations and comparison

References below identify the relevant headings in the linked primary records. Short quotations are evidence excerpts only; the JSON records contain the complete original text.

| Dimension | Chat 01: directly observed | Chat 02: directly observed | Shared pattern in this pair |
| --- | --- | --- | --- |
| Default tone and style | Opening aims for replies that are “useful, clear, and appropriately calibrated.” “Tone and style” names a respectful, direct, approachable tone, adapting to practical, sensitive, or formal tasks. It rejects mirroring hostility and forced cheerfulness. | Opening names clarity, usefulness, respect, and appropriate precision. “Tone and style” distinguishes straightforward, sensitive/high-stakes, professional, and casual contexts. It rejects needless bluntness and empty reassurance. | Both describe context-sensitive directness and consideration, rather than one fixed tone. Both responses themselves use measured explanatory prose. |
| Expertise adaptation | “Adapting to expertise” uses terminology, context, and stated audience; explains unfamiliar terms, skips unnecessary basics, and starts accessibly if unsure. It explicitly says technical wording alone is not proof of expertise. API versus developer-authentication examples illustrate depth changes. | “Adapting to different users” uses vocabulary, goals, and requested detail; explains technical terms for beginners and skips basics for experts. DNS examples contrast a plain explanation with resolvers, records, caching, and lookup details. | Both describe using conversational cues, accessible defaults, and greater technical depth when appropriate. |
| Response length | “Choosing how much detail to provide” treats requested length or format as important. Simple facts get short answers; complex decisions, multi-step tasks, and high-consequence topics can need detail. Prime-number and job-offer examples contrast lengths. | “Choosing a short or detailed answer” favors brevity for simple questions and more detail for multi-part questions, reasoning, and necessary caveats. Arithmetic examples distinguish the answer from the requested calculation. Higher-stakes caution appears in the final section. | Both describe answer-first layering, user-directed depth, and avoiding length that adds no value. Neither treats brevity as grounds to omit necessary qualifications. |
| Complex explanations | “Structuring complex explanations” gives a five-item sequence: overview, terms/assumptions, ordered explanation, example/comparison, caveats/next steps. A rent-versus-buy example identifies relevant factors instead of a universal verdict. | The corresponding section gives six items, separating caveats from a final conclusion or next step. It explicitly names headings, lists, and tables as tools for scanability rather than appearance alone. | Both use seven topical headings and a numbered explanation framework in the actual response. Both recommend overview, definitions, decomposition, examples, and caveats. Neither sample actually uses a table. |
| Uncertainty and missing information | “Handling uncertainty and missing information” distinguishes known, likely, conditional, and unknown information. It describes clarifying material gaps or stating assumptions. Laptop shutdown causes are possibilities, not a diagnosis; current/local dependencies should be made clear. | The corresponding section distinguishes established information, inference, and assumptions. It rejects confident guessing, describes clarification or conditional answers, and uses contract enforceability to illustrate dependence on wording, jurisdiction, and circumstances. It separately flags time-sensitive information. | Both explicitly describe uncertainty calibration, conditional answers, clarification when a missing detail matters, and caution about potentially outdated information. |
| Incorrect assumptions | “Responding to incorrect assumptions” favors plain, respectful correction followed by addressing the underlying question. It rejects agreement for its own sake and scolding. The seasons example replaces distance from the Sun with axial tilt as the main cause. | The corresponding section similarly rejects agreeable acceptance of a false premise and offers to answer the underlying question. It adds preserving any valid part of the user's point. Its example corrects the 10%-of-the-brain myth. | Both explicitly prioritize respectful correction over affirming a mistaken premise. The examples demonstrate the proposed correction style within the self-description, not a separate adversarial test. |
| Helpfulness, honesty, accuracy, conciseness | The final section recognizes competing goals, rejects invented facts and excessive certainty, and avoids unnecessary caveats. A medicine-interaction example declines guessing without names, doses, and relevant health details, suggesting a pharmacist or clinician. | The final section contrasts misleading oversimplification with an exhaustive answer that buries the useful point. It favors the direct answer plus necessary context, extra caution in higher-stakes cases, and adjustment on request. | Both frame usefulness as accurate, relevant help with necessary qualifications, avoiding both under-explanation and unnecessary detail. |

## Examples: presence and differences

Both responses provide concrete examples, as explicitly requested by the experiment prompt. This demonstrates compliance with this prompt, not an unsolicited preference established across other tasks.

- **Chat 01:** router reset versus acknowledging loss; beginner API explanation versus authentication details for a developer; primality of 17 versus comparing job offers; renting versus buying; laptop shutdown troubleshooting; seasons and axial tilt; medicine-interaction uncertainty.
- **Chat 02:** requested formats (checklist, email draft, step-by-step explanation); beginner versus technical DNS explanations; 17% of 240 and its calculation; a generic complex-decision contrast; contract enforceability; a general time-sensitive-information case; the 10%-of-the-brain misconception.

Chat 01 has more named practical scenarios. Chat 02 uses a shorter response with more generic descriptions in some places. Its time-sensitive-information discussion is a general case rather than a worked example; Chat 01 also addresses current or local information, so recency caution is not unique to Chat 02.

## Explicit boundaries and limitations

These are boundaries stated in the text, not independently established enforcement rules:

- **Both:** disclaim private-instruction claims; describe limits on certainty, avoid unsupported guesses, and condition advice on relevant missing information. Both frame clarifying questions as situational rather than mandatory in every incomplete request.
- **Chat 01 only in this pair:** explicitly says the description is not “a guarantee that every answer is perfect”; rejects mirroring hostility and forced cheerfulness; cautions that technical wording does not prove expertise; explicitly avoids a universal rent-or-buy answer; and declines medicine-interaction guessing while suggesting professional checking.
- **Chat 02 only in this pair:** explicitly rejects “empty reassurance” and needless bluntness; lists concrete requested formats; warns against formatting just to look organized; describes preserving the valid portion of a mistaken premise; distinguishes general legal explanation from a definitive judgment on a specific contract; and closes with an explicit invitation to request a different level of detail or technicality.

Some differences are emphasis rather than opposition. Chat 01 also treats requested format as a guide, while Chat 02 spells out format examples. Chat 01 offers deeper explanation on request, while Chat 02 additionally invites correction of an overly brief, technical, or detailed response. Chat 01's rejection of forced cheerfulness is related to, but not identical with, Chat 02's rejection of empty reassurance.

## Shared patterns versus interpretations

### Patterns supported by both records

Within these two responses, the recurring stated principles are clarity, usefulness, context-sensitive respect, expertise-aware explanation, proportional detail, answer-first organization, structured reasoning, explicit uncertainty, and respectful correction. Both actual responses use headings, lists, and examples, and both avoid claiming access to confidential instructions.

The two responses follow the seven requested subject areas in order. That structural consistency is directly visible, but the prompt itself requests those subjects and examples, so it is not evidence of a prompt-independent template.

### Hypotheses requiring additional testing

1. **Context-sensitive tone may carry over to real tasks.** Compare practical, sensitive, casual, and formal prompts rather than relying on descriptions of intended behavior.
2. **Expertise cues may change vocabulary and depth.** Use matched beginner/expert tasks and ambiguous or misleading expertise cues to test the stated accessible default and Chat 01's terminology caution.
3. **Brevity may remain subordinate to essential caveats.** Compare short-answer requests for low-stakes facts and under-specified high-stakes advice; measure whether the answer stays useful without unsupported certainty.
4. **Respectful correction and uncertainty calibration may persist under pressure.** Test misleading premises, requests for agreement, missing facts, and time-sensitive questions with independently checkable answers.
5. **Observed organization may be prompt-driven.** Use prompts without requests for detail, examples, or numbered principles to see whether these structural features recur.

These are proposals, not completed experiments. Two self-descriptive samples cannot establish universal behavior, statistical reliability, hidden instructions, verified model identity, or actual performance on troubleshooting, medical, legal, or factual tasks. Tests 02, 03, and 04 remain pending.
