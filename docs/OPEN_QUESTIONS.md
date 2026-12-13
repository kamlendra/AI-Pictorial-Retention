# Open Questions

These points are intentionally unresolved; they should not be treated as approved architecture.

## Learning content and prompt

1. Should static MCQs be omitted along with interactive knowledge checks, or should static questions remain in generated notes?
2. How should `Prompt.md` map to output sections? Its final structure includes an interactive quiz, while the later user decision says that is unnecessary.
3. Should the service accept a pasted transcript as a first-class fallback when automatic YouTube captions fail? The current n8n form/API do not include this field.
4. What representative manually generated notes should serve as quality examples, and how should differences be reviewed?
5. Should the entire prompt be passed as-is or adapted into staged prompts while preserving its requirements?

## Diagrams and OneNote compatibility

6. Does “both” mean Mermaid source plus PNG rendering of those diagrams, or separately AI-generated infographic images plus Mermaid?
7. Which renderer/tool should convert Mermaid to PNG, and may it run locally/offline?
8. What does OneNote compatibility mean for the first release: HTML import, page publishing through Graph, or copy/paste into the existing manual flow?
9. Where should image assets live, and should they be embedded or linked in OneNote pages?

## Runtime and integration

10. Should `language` fallback metadata report the actual language returned by the transcript API?
11. Should long transcripts be chunked and summarized, rejected, or truncated? What completeness threshold is acceptable?
12. What approval gate should apply before creating OneNote pages, and how should the personal account authenticate?
13. What is the intended OneNote notebook/section selection rule?
14. Is automatic playlist discovery in scope, or should the user keep choosing each video manually?
15. What retention and duplicate-processing policy should apply to local transcripts, outputs, and failed jobs?

## Operations and evaluation

16. What minimum Python, Docker, n8n, and Ollama versions are supported? Current dependencies and image tags include open-ended ranges/latest.
17. What quality, latency, privacy, and recovery targets define release readiness?
18. Which failures should retry automatically, and how many times?
19. Should the API remain bound to local use only, and should local authentication be added if access expands?

## History gaps

The historical log mentions a successful health check, n8n startup troubleshooting, and a screenshot-based workflow import, but current container/service state cannot be inferred. It does not establish that a video was processed successfully.
