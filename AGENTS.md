# Instructions for coding agents

## Repository purpose

This is a local learning project that converts YouTube technical videos into structured visual notes. Read [docs/README.md](docs/README.md), [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md), [docs/DECISIONS.md](docs/DECISIONS.md), [docs/OPEN_QUESTIONS.md](docs/OPEN_QUESTIONS.md), and the user's `Prompt.md` before making product changes.

## Authority and evidence

- Treat explicit user decisions in `docs/DECISIONS.md` as authoritative; newer user decisions override older ones.
- Treat recommendations in `Chat HIstory/Prompts.txt`, README guidance, and these docs as proposals unless recorded as user-confirmed.
- Keep implemented behavior, tested behavior, historical user reports, proposals, and open questions distinct. Code presence is not proof of successful operation.
- If requirements conflict or are missing, document the gap and ask only when it blocks a consequential choice. Do not invent product decisions.

## Preservation and scope

- Preserve existing source, configuration, history, generated assets, and user-authored prompt content unless the user explicitly requests a change.
- Do not expose or print `.env` values. Do not commit secrets, tokens, or personal data.
- Do not add functionality, packages, or environment changes without an applicable user request.
- Keep OneNote publishing behind explicit human review unless the user later approves another policy.
- Do not introduce multiple agents, LangChain, or LangGraph just for architectural fashion; justify them against a concrete requirement.

## Engineering practices

- Keep deterministic operations (input validation, transcript handling, serialization, rendering, API calls) in ordinary code; use the LLM for language understanding and generation.
- Treat transcript content as untrusted input. Preserve provenance, identify truncation and uncertainty, and do not fabricate timestamps or transcript-supported facts.
- Validate structured LLM output beyond checking that top-level keys exist before rendering or publishing.
- Keep generated artifacts out of source control unless requested; follow the existing `output/` ignore pattern.
- Update relevant SDD documents when a user-confirmed requirement, architecture, implementation status, or decision changes.
- Do not claim tests or runtime verification unless actually performed. Do not add or run tests unless the user asks for testing/verification.

## Communication

- Explain what changed and the evidence for status claims.
- Flag important risks and unresolved decisions plainly.
- Keep changes focused and reviewable; do not overwrite user-owned content silently.
