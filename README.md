# Endings and Joins QA Skill

A free agent skill for checking the places AI narration most often breaks: chunk joins, paragraph pauses, changed numbers, repeated phrases, clipped openings, and the final sentence.

## What it checks

- Every narration splice and generated-chunk boundary
- Added, missing, repeated, or changed words against the approved script
- Numbers, units, percentages, and names by transcript and listening
- Paragraph and section pauses that feel rushed
- Clean first and last sentences, with no stray final word
- Repairs re-audited after the fix

## Use it

Install it with the skills CLI:

```bash
npx skills add assems/endings-joins-qa-skill
```

Or copy `SKILL.md` into your agent's skills folder, or paste it into a chat before supplying the final audio transcript and approved script. See `example.md` for a worked failure and `tests.md` for pass/fail checks.

This free skill covers one of the five checks. It does not verify your script against the source book, proof Arabic captions and RTL rendering, audit the finished video before delivery, or test your Shorts hook — those are the other four skills in the full pack below.

You can also download this free sample on Gumroad: https://assembra6.gumroad.com/l/uljruj

## Full pack

This skill is one of five checks in the Book-to-Shorts QA Pack, which adds source-checked scripts, Arabic one-line captions with RTL proof frames, video delivery QA, and Shorts hook testing: https://assembra6.gumroad.com/l/kfntwn
