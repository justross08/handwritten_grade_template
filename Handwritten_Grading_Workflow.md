# In-Class Handwritten Work: Grading Workflow and Templates

## Purpose

This packet supports a repeatable workflow for collecting handwritten work, scanning multi-page submissions into one batch PDF, and using Codex to prepare rubric-based grading. Codex can help transcribe, calculate, apply a rubric, and organize feedback. The instructor remains responsible for confirming identity and page order, resolving uncertain handwriting, checking consequential calculations, and approving grades.

## Recommended file set for each assignment

Create one folder with:

- `00_assignment_questions.pdf` — the exact questions students received, with version noted.
- `01_rubric.md` — points, criteria, acceptable alternatives, partial-credit rules, and answer key/worked calculations.
- `02_roster.csv` — one row per enrolled student, using a stable student ID.
- `03_scans_raw.pdf` — unmodified batch scan, retained as the source record.
- `04_page_layout.csv` — the instructor-provided mapping from answer-book page position to question numbers; the layout is the same for every student.
- `04b_scan_exceptions.csv` — only if needed: missing, extra, out-of-order, or uncertain pages, with raw PDF page numbers.
- `05_grading_output.csv` — one row per student-question or per student, according to the assignment.
- `06_review_log.csv` — instructor checks, corrections, and final disposition.

Use an assignment code and version in all filenames and on the student answer sheet, e.g. `ECO-MID2-vA`. Keep the raw scan unchanged; make corrected, rotated, split, or enhanced copies separately.

## Before class: prepare the assessment

1. **Make the question packet and answer book agree.** Number every question and subpart consistently (e.g. 2a, 2b). State whether students may use extra pages and whether they must show calculations.
2. **Write a grading-ready rubric.** For each item, list points, the evidence that earns them, partial credit, acceptable equivalent reasoning, units/rounding tolerance, and common errors. Include the correct answer and enough derivation to verify it. Flag any judgment calls.
3. **Assign a stable student ID.** Use the institution's approved identifier or an instructor-issued code. Avoid putting sensitive personal data in prompts or filenames. The roster template below needs only an ID and the name you use to match submissions.
4. **Print the answer book.** The included DOCX is a starter layout, not a fixed format. It has multiple question areas per page, each with a thin bounding-box border and blank interior, and repeats identity/page fields; it has no student-filled question map. The blank space accommodates equations, prose, tables, and diagrams. For longer assignments, add pages with the same header and page numbering. Each page should have student ID, assignment/version, and page number / total pages. Use the same page layout for every student. If you provide an extra response page, require its question label and list its expected position in the instructor page layout.
5. **Choose the scan settings.** Prefer grayscale or color, 300 dpi or higher, single-sided, upright, and one page per image/page in the PDF. Avoid aggressive cleanup that erases faint pencil. Test a small batch and check that writing, symbols, negative signs, decimal points, and page edges are legible.

## In class: collect in a way that preserves page grouping

- Ask students to put pages in order and write the same student ID and assignment code on every page.
- Have students fill in the page number and expected total. Students do not fill out a question map; the instructor supplies a fixed page layout to the grader.
- Collect each student's pages as one contiguous packet. Do not mix packets during collection. Use a divider sheet or a clearly visible blank separator between students if the scanner workflow supports it; never rely on blank pages alone to identify a boundary.
- Before scanning, count packets/pages and reconcile the count to the attendance/roster. Note absent students and any missing or extra pages.

## Scan and prepare the batch

1. Scan into a single PDF in collection order. Save a read-only source copy as `03_scans_raw.pdf`.
2. Inspect every page for orientation, legibility, clipping, and page order. Re-scan poor pages where feasible. Do not silently omit a page.
3. Use the instructor-provided `04_page_layout.csv` to map each answer-book page position to question labels. This replaces a question map filled out by each student. A starter layout row has `student_page,assignment_version,question_labels,layout_notes`; for example page 1 contains Q1 and Q2, page 2 contains Q3 and Q4.
4. Verify packet boundaries using student ID, assignment/version, page numbering, and collection order. Record deviations in `04b_scan_exceptions.csv` with `pdf_page`, `student_id_if_known`, `issue`, and `action`. Mark uncertain ownership or sequence `CHECK`; do not guess.
5. If splitting the PDF into student files will help, preserve original PDF page numbers in filenames or a manifest. Keep a mapping from each split page to the raw PDF page. Never let filename order become the only source of identity.
6. Resolve duplicate IDs, missing pages, extra pages, and version mismatches before grading. Because the page layout is fixed, an unexpected page count or page number is an exception to resolve, not a cue to shift all later question labels.

## Rubric file template

Copy and complete this structure in `01_rubric.md`:

```markdown
# [Course] — [Assignment] — version [X]
Total points: [ ]   Due/in-class date: [ ]

## Matching and handling rules
- Student identity key: student_id
- Question packet version(s): [ ]
- Instructor page layout: 04_page_layout.csv
- Uncertain handwriting: quote the unclear fragment and flag for instructor; do not infer it.
- Missing/extra/misordered pages: flag and do not penalize until instructor resolves.
- Rounding / units rules: [ ]

## Q1 ([points])
**Expected answer / worked solution:**
[Include exact result, method, units, and alternate valid paths.]

**Scoring:**
- [ ] points — [observable criterion]
- [ ] points — [observable criterion]
- [ ] points — [observable criterion]

**Partial credit and acceptable alternatives:** [ ]
**Common errors and deductions:** [ ]
**Written-response criteria, if any:** [ ]

[Repeat for each question/subpart.]

## Overall rules
- Apply the listed criteria consistently; do not invent criteria.
- If a response is outside the rubric or the rubric is ambiguous, flag it for instructor review.
- Do not penalize the same error twice unless the rubric explicitly says so.
```

## Roster template

Save as UTF-8 CSV. Include only the minimum necessary data. `student_id` must be unique.

```csv
student_id,student_name,section,assignment_version,notes
1042,Example Student,01,A,
```

## Instructor page layout template

This is a planned layout, not a student-completed map of their answers. Use one row per answer-book page type/position. Keep it identical for every student.

```csv
student_page,assignment_version,question_labels,layout_notes
1,A,"Q1; Q2",Each answer stays within its printed area
2,A,"Q3; Q4",Each answer stays within its printed area
3,A,"Q5",Use only if assignment needs another page
```

Optional scan exception template:

```csv
pdf_page,student_id_if_known,issue,action
14,1042,Page number says 3 but expected 2,Hold for instructor review
```

## Grading output template

Prefer one row per student-question for auditability. Keep raw evidence separate from score so changes can be traced.

```csv
student_id,student_name,question_id,points_earned,points_possible,criterion_scores,transcription_or_evidence,feedback,confidence,review_flag,review_reason,instructor_final_points
```

For a criterion-level export, use one row per criterion and add `criterion_id`; summarize to question and total scores only after review.

## Codex grading procedure

Work from the assignment folder. Upload or open the raw PDF, question packet, roster, instructor page layout, exception list (if any), and rubric together. For a large batch, process small batches (for example, 5–10 students) and keep the same rubric and output schema across batches. Do not ask Codex to assume that adjacent pages belong together unless the page layout and student page identifiers verify it.

Use a prompt like this, replacing bracketed items:

```text
Grade the attached handwritten submissions for [assignment/version] using only the attached question packet, roster, instructor page layout, scan exception list (if any), and rubric.

First verify that the instructor page layout is present and that each scanned page has a confidently identified student, assignment version, and student page number. Apply the supplied page layout to determine which questions appear on each page; do not ask students for or assume they completed a question map. Report gaps, duplicate IDs, unexpected page counts, mismatches, or uncertain packet boundaries before scoring affected submissions. Follow the layout; do not infer packet boundaries from visual proximity alone.

For each student and question:
1. Transcribe the answer faithfully. Preserve mathematical notation and mark unreadable fragments as [unclear]; do not silently repair or guess.
2. Compare the response with the rubric and score each stated criterion. Show the criterion points and question total.
3. For calculations, show the student's apparent setup, the rubric result, and the exact arithmetic or conceptual difference. Give partial credit only where the rubric supports it.
4. For written answers, cite brief evidence from the response and identify the rubric criterion it satisfies or misses. Do not require wording that the rubric does not require.
5. Flag ambiguity, uncertain handwriting, possible alternative valid reasoning, page problems, and any rubric gap for instructor review. Do not finalize a score in those cases; provide a provisional score or blank as specified in the rubric.

Return a CSV with exactly these columns: student_id, student_name, question_id, points_earned, points_possible, criterion_scores, transcription_or_evidence, feedback, confidence, review_flag, review_reason, instructor_final_points.
Then provide a concise review queue sorted by student ID and question, listing only flagged cases. Do not claim a grade is final; instructor_final_points must remain blank.
```

### Iterate safely

- Start with a pilot of 3–5 submissions that includes both math and prose, and at least one multi-page response. Review the transcription and scoring against the originals. Adjust the rubric or prompt before processing the rest.
- Process in batches small enough that you can inspect the pages and output. Keep a batch label in a separate manifest or filename; retain one consolidated output only after schemas are checked.
- Ask Codex to identify what it can and cannot read. For every low-confidence or flagged answer, inspect the original scan at full size. Re-scan where possible; do not have the model fill in missing handwriting.
- For math, independently check all arithmetic where a small error materially changes the score, and a sample of the rest. Check units, signs, percentages, rounding, and whether the method earns partial credit.
- For prose, read the answer and rationale yourself when interpretation affects points. Verify that the feedback describes the student's actual response.
- Review score totals, point ceilings, missing questions, duplicate student IDs, and whether every scanned page was accounted for. Preserve score changes and rationale in `06_review_log.csv`.

## Instructor review log template

```csv
student_id,question_id,model_points,final_points,reviewer,reason_for_change,review_date,source_pdf_pages
```

## Privacy and records

Use only institution-approved tools and storage for identifiable student work. Follow your campus rules for student records and AI use. When possible, use student IDs rather than names in the scan and grading prompt; keep the ID-to-name roster separate and access-limited. Do not include unrelated student information. Retain the raw scan, rubric version, instructor page layout, model output, and instructor corrections according to your normal course-record practices. Do not treat an automated score as an instructor-approved grade.

## First-run checklist

- [ ] Question packet has a version and numbered questions.
- [ ] Rubric has point totals, partial-credit rules, and worked answers.
- [ ] Answer pages have ID, assignment/version, and page number; each question has a designated area that fits on its page.
- [ ] Instructor page layout maps page positions to questions and matches the printed answer book.
- [ ] Roster IDs are unique and match the course record.
- [ ] Raw PDF is legible and unchanged; page sequence and packet boundaries are checked against the fixed layout.
- [ ] Pilot was checked manually before bulk grading.
- [ ] Exceptions and low-confidence answers are reviewed from original scans.
- [ ] Final scores and feedback were approved by the instructor.
```
