# City Planning: lessons from the best cities, turned into a skill

Starting with Cincinnati's 1925 Official City Plan, then comparing other cities on the same criteria.

## Layout
```
sources/      primary documents + OCR text (large PDFs stay out of git)
cases/        one note per city or plan (context → proposal → outcome → principle)
principles/   cross-city principles; promoted only when 2+ cases support them
comparisons/  the same criteria applied to every city
skill/        SKILL.md + references (written last)
```

## Rules
- Every claim cites a source and page. Anything not from a source is marked "to verify".
- A principle needs evidence from at least two cases.
- Cincinnati is a case study, including its failures, not a benchmark.

## Roadmap
1. [x] OCR 1925 plan
2. [~] Cincinnati 1925 case note (first pass: 4 of ~18 chapters)
3. [x] Skill's first job: **evaluate a place or plan for walkability and access** (distance AND ability)
   - [x] Cincinnati 1925 walkability & access note (`cases/cincinnati-1925-walkability-access.md`)
4. [~] Exemplar cities: Denmark and Singapore (guidebook + BCA 2025 code) read from primary documents; **Vienna still unread** (server errors); Singapore's street-footpath numbers (LTA) still to read (see `comparisons/copenhagen-vienna-singapore-access.md`)
   - [x] 8 principles promoted, 4 candidates (`principles/walkability-access.md`); US ADA and PROWAG added as a case (`cases/us-ada-prowag-access.md`)
5. [ ] Write cases and promote principles
6. [~] Skill: **draft written** (`skill/SKILL.md` + `skill/references/`), **not yet tested**; test prompts in `skill/evals/test-prompts.md`
   - [x] Ran the 6 test prompts with and without the skill (`skill/evals/results-2026-12-01.md`); 4 fixes applied; rerun pending
   - [x] US thresholds filled from the Access Board's ADA and PROWAG text (`cases/us-ada-prowag-access.md`); sections not yet read are listed there
   - [x] Re-ran all 6 tests against the new US values: 6 of 6 pass; 4 fixes then re-tested and confirmed; 2 further tiny rule tweaks not re-tested (`skill/evals/results-2026-12-01.md`)
   - [ ] Read Vienna and LTA documents
