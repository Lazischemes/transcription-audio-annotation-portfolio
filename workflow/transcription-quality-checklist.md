# Transcription Quality Assurance Checklist
Score each dimension from 1 (poor) to 5 (excellent). A score must be supported by observable evidence.
| Dimension | What to check |
|---|---|
| Word accuracy | Words match the audio; no omissions, additions or unsupported guesses. |
| Completeness | All audible speech and required events are represented. |
| Timestamp alignment | Segment boundaries match the audio and use the required precision. |
| Speaker consistency | Each speaker keeps one stable neutral label; overlaps are handled correctly. |
| Language and spelling | Correct orthography, grammar and locale conventions without changing meaning. |
| Punctuation and readability | Punctuation supports natural sentence structure while preserving the requested style. |
| Tag accuracy | Only valid, evidence-based speech and non-speech tags are used. |
## Suggested scoring
Total possible: 35. 31–35: strong; 25–30: revise minor issues; 18–24: substantial revision; below 18: rework before submission. A critical error (fabricated content, major omission, wrong speaker attribution or materially inaccurate timestamps) requires revision regardless of total.
## Final checks
- [ ] Every audible segment is accounted for.
- [ ] No words have been invented to fill gaps.
- [ ] All timestamps are grounded in the audio.
- [ ] Speaker labels remain stable.
- [ ] Uncertainty and non-speech markers follow the task specification.
- [ ] Language conventions are consistent.
- [ ] Sensitive information is handled according to authorization and policy.
## Reviewer note
These criteria are a demonstration framework. Client rubrics take priority when supplied.
