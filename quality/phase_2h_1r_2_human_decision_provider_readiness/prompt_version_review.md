# Prompt Version Traceability Review

- **Reviewed at**: `2026-12-03T12:08:04Z`
- **Prompt source**: `src/decision_pentest/semantic/prompts.py`
- **Prompt source SHA256**: `64e877ace4cee7a763dfef8e6a8ff40f1f05a2fc8d5e36553739c0b96211819e`
- **SYSTEM_PROMPT SHA256**: `e13d2569c139d4dcd67a575e989c3ff470f2a32b1df54e57dd905ea9c99ab062`
- **Prompt content modified**: **NO**
- **Status**: **PENDING**

## Finding

A repository-wide search found no declared `PROMPT_VERSION` or stable semantic Prompt version in source, tests, or contracts. The prior preflight correctly records:

```json
"prompt_version": "NOT_EXPLICITLY_DECLARED"
```

The current SHA256 values provide strong content identity, but they do not provide a human-readable stable version suitable for configuration review, compatibility discussion, and run-to-run release references.

## Proposal — NOT APPROVED

Proposed external/version metadata:

```json
{
  "prompt_version": "semantic_analyzer_prompt_v2",
  "system_prompt_sha256": "e13d2569c139d4dcd67a575e989c3ff470f2a32b1df54e57dd905ea9c99ab062",
  "prompt_source_sha256": "64e877ace4cee7a763dfef8e6a8ff40f1f05a2fc8d5e36553739c0b96211819e",
  "proposal_status": "NOT_APPROVED",
  "application_status": "NOT_APPLIED"
}
```

The proposal does not change SYSTEM_PROMPT text. It is recorded only in `provider_preflight_proposed.json` and requires Decision ID `HD-2H1R2-PROMPT-VERSION`.

## Required implementation after approval

1. Record the approved version alongside the content SHA256 in preflight and run metadata.
2. If a source constant is introduced, treat the resulting `prompts.py` source-hash change as a reviewed implementation change while separately proving SYSTEM_PROMPT bytes remain unchanged.
3. Do not reuse the same version for different Prompt content.
4. Keep Provider request, Raw Response, Analyzer Output, and Benchmark run metadata bound to that version and content hash.

Until then, **Prompt Version Traceability remains PENDING**, and no explicit version is claimed for the frozen Prompt.
