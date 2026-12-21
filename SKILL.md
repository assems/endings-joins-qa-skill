---
name: endings-and-joins-qa
description: Verify narration joins and endings by transcription and waveform checks so no word is clipped, doubled, invented, or left hanging.
---

# Endings and Joins QA

## Purpose
Prove that the final audio says the approved script once, completely, and cleanly—especially where separately generated narration chunks were joined.

## Required inputs
- Final mixed audio or video.
- Approved script with paragraph and chunk boundaries marked.
- Source narration takes, if available.
- Expected pauses between paragraphs and sections.

## Workflow
1. **Map the joins.** List every splice, generated chunk boundary, music dip, and end-card transition with timecodes.
2. **Transcribe the final mix.** Compare the transcript with the approved script. Investigate added words, missing words, repeated phrases, changed numbers, and names that changed pronunciation or spelling.
3. **Listen around each join.** Play several seconds before and after. Mark clipped consonants, doubled syllables, abrupt room-tone changes, speed jumps, pitch jumps, and breaths cut in half.
4. **Measure pauses.** Confirm paragraph pauses are perceptible and section pauses are longer. A technically silent gap that feels rushed is still a defect.
5. **Check the last sentence separately.** The final meaningful word must finish before music, logo animation, or end-card audio covers it. Confirm no stray name, conjunction, or half-word follows.
6. **Check the first sentence separately.** No clipped opening consonant, duplicated hook, or caption that starts before speech.
7. **Verify numbers by ear and transcript.** Digits are high-risk: confirm value, unit, denominator, and whether it is a percentage, ratio, or count.
8. **Repair from clean material.** Prefer re-cutting from the original take or regenerating the smallest affected chunk. Use short fades to remove clicks; do not use fades to hide missing speech.
9. **Re-run the audit after repair.** A fixed join can create a new timing or caption defect.

## Report
```markdown
| Time | Boundary | Transcript result | Listening result | Verdict | Fix |
|---|---|---|---|---|---|

Final word checked: yes/no
Added words: count and list
Missing words: count and list
Repeated phrases: count and list
```

## Pass criteria
- Every join checked, not sampled, when the piece is under two minutes.
- No added or missing meaningful word remains unexplained.
- Final sentence and closing question are complete.
- Captions still match the repaired audio.
- Any uncertain word is reported as uncertain rather than declared clean.
