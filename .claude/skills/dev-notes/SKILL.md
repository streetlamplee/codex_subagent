---
name: dev-notes
description: Record project work as Obsidian notes in docs/. Use whenever you test, write or change code, review code, investigate hardware/docs, or find an issue in this project. Create or update the matching topic note (in Korean), the daily log and the index while doing the work, not only at the end.
---

# Project notes in docs/ (Obsidian vault)

`docs/` is an Obsidian vault and the project's memory for the user. Every test, code change, review,
investigation and finding is written there, filed by topic, in Korean.

## When to write

| Work | Note (folder) | Template |
|---|---|---|
| Board/API test (with the `mx-test` skill) | `tests/YYYY-MM-DD <주제>.md` + update `tests/테스트 현황.md` | `templates/템플릿 - 테스트 기록.md` |
| Writing or changing code / scripts | `code/<주제>.md` (one note per feature or module, updated over time) | `templates/템플릿 - 코드 작성.md` |
| Code review | `reviews/YYYY-MM-DD <대상>.md` | `templates/템플릿 - 리뷰.md` |
| Hardware facts, settings | `hardware/<장치>.md` | — |
| Environment / tooling | `setup/<주제>.md` | — |
| Manual / datasheet reading | `manual/<문서> 요약.md` | — |
| Problem, open question, decision needed | a section in `issues/열린 이슈.md`; move it to `issues/해결된 이슈.md` when closed | — |
| Any session with work | `log/YYYY-MM-DD.md` (one per day, a bullet per item, linking the notes) | `templates/템플릿 - 작업 로그.md` |

## Workflow

1. **Before starting**: open `docs/Home.md`, find the note for this topic. If one exists, update it.
   Only create a new one if none fits. For tests, check `tests/테스트 현황.md` too.
2. **While working**: write the note as you go: purpose and conditions first, results when you have them.
   For a test, the note says which `mx_check/` script and arguments were run.
3. **After finishing**, in the same turn:
   - fill in results, observations, anything unexpected (with numbers);
   - update the status notes it affects (`테스트 현황` rows, `MotionX 보드` values, `열린 이슈`);
   - add a bullet to today's `log/YYYY-MM-DD.md` (create it if missing);
   - add new notes to `Home.md`.
4. Tell the user which notes were created or updated (relative paths as links).

## Format rules (Obsidian)

- Frontmatter on every note: `title`, `tags` (list), and `date` or `updated` (YYYY-MM-DD, absolute dates only).
  Test notes also have `script` and `result`. Review notes have `target` and `verdict`.
- File names are the note titles: Korean is fine, spaces allowed, and no `[]#^|:` characters. Dated notes start with `YYYY-MM-DD `.
- Link with wikilinks by title, `[[MotionX 보드]]`, `[[열린 이슈#0축 모터 스펙]]`, never with relative markdown paths.
  Titles must be unique across the vault so links resolve without folders.
- Every note ends with a `## 관련` section linking its parent/status notes and the day's log.
- Use callouts for safety and important notes: `> [!warning]`, `> [!note]`, `> [!todo]`.
- Status marks: ✅ 확인, 🔶 일부, ❌ 미확인, ⛔ 일부러 안 함, ➖ 해당 없음. Issues: 🟡 open, 🟢 resolved.
- Record facts and measured results, not intentions. When something was only partly verified
  (e.g. open-loop motion that only the user can see), say so explicitly.
- Keep notes concise: tables for results, short bullets. Don't paste whole script output. Put the summary line and the
  failing/unusual rows only.
- Don't edit files in `templates/` except to improve the template itself.

## Relation to other skills

- `mx-test`: how to test the board (scripts in `mx_check/`). This skill: how to record it. Use both for a test.
- Code reviews (`/code-review` or a manual review): record the findings and what was done about them in `reviews/`.
