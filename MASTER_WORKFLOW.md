# Master workflow v1.0 — Problem-driven modular learning

## Operating principles
- Use Vietnamese explanations with English engineering terminology. Start with a concrete central problem and keep Given, Find, known results, missing quantity and next step visible. If no honest single problem fits, use several connected subproblems. Label supplemental examples.
- Choose module boundaries by concept dependency and difficulty, not fixed page counts. Keep each module small enough for source and mathematical checks. Never sacrifice correctness for length.
- The canonical source of truth is checked Markdown modules; the Word file is an export, not a separate independently generated version.
- At the beginning of every session read this file, progress.json, the relevant status and roadmap; fetch only the module(s) needed. Resume from next_action. Do not restart already checked work unless requested or a source changes.
- Before any write, check existing file and SHA. Preserve existing approved content. Commit meaningful checkpoints and verify writes. Do not use unrelated repos. No background work implied.

## Stages and acceptance gates

| Stage | Output | Gate |
|---|---|---|
| 0 Source inventory | sources.md | Identify exact slide title/pages, textbook chapter/pages, exercise availability. Tell learner what is missing; never invent source coverage. |
| 1 Problem map | roadmap.md | Central problem, Given/Find, conceptual prerequisites, module sequence, slide coverage matrix and dependencies. |
| 2 Teach in modules | modules/NN_topic.md | One coherent concept/subproblem at a time; physical meaning, model assumptions, units, derivation, local example and checkpoint. |
| 3 Consolidate | teaching.md or module index | Reuse verified modules; reconcile notation and remove redundancy without removing essential steps. |
| 4 Retrieval | recall.md, quiz.md | Compact knowledge note distinct from recall quiz; answer key separate; scan textbook exercises when accessible, identify gaps, label original exercises. |
| 5 QA | validation.md | Cross-check slide coverage, math/signs/units/BCs, source vs inference, solved examples, unanswered questions. Record limitations and corrections explicitly. |
| 6 Export | Master Lecture Note (.docx) | Only after content gates; actual Word outline headings for collapsible detail; visible central problem, roadmap and compact recall; math editable, inspect rendered pages. |

Stages may span turns. In interactive teaching, ask one neutral question at a time without revealing formula/answer. After a misunderstanding is explained, next quiz turn includes one repeat/modified question and one new question. Offer hints after request or struggle. Do not confuse assisted understanding with independent retrieval. For export, separate content verification from layout; no claims of checking unavailable sources. If a stage cannot be completed, persist the remaining task and disclose it.

## Module template
1. Module ID, title, source pages, dependencies, content status.
2. Subproblem and why it matters to central problem.
3. Core knowledge: physical intuition; assumptions; definitions, units and signs; derivation from first principles where necessary.
4. Result obtained, remaining unknown, connection to next module.
5. One neutral recall checkpoint and one independent transfer task where useful; separate answer.
6. Source discrepancies, supplementary knowledge, unresolved issues, QA status.

## State conventions
- content_status: not_started | drafted | source_checked | verified | revision_required.
- learner_status (private records only): not_started | explained | assisted | independent | transfer_verified | needs_review. Evidence required; unknown if not tested. Keep timestamp and question evidence only when appropriate.
- status.json includes lecture_id, current_stage, module statuses, blockers, next_action, sources, last_updated, export_status. Progress index points to each status. Update after a meaningful module/session or on request. Never mark verified just because an explanation exists.
- If repo is public, do not record individualized assessment or copy instructor/textbook materials. Only original generic study notes and workflow metadata. For private records verify visibility before writing.

## Export design
Use Word Heading 1/2/3 levels deliberately: main problem and compact roadmap visible, module detail and answer key collapsible (Word desktop). Use normal paragraphs for always-visible content; test heading scope. One file per lecture, clear course/lecture/title filename. Avoid repeating all derivations in recall; recall is compact knowledge, not just questions. Quiz is separate within the document. No fixed page cap; minimize duplication. Do not claim Word web supports collapsing.

## Central-problem coverage gate (exam fast-track)
- Do not impose one central problem per lecture or a fixed problem count. Identify the minimum sufficient set of central problems after inspecting the entire source, including independent physical mechanisms, geometries, boundary/initial conditions, and intended engineering outputs.
- Map each substantive lecture concept and source page to at least one central problem, a distinct variant, or an explicit conceptual checkpoint. Split problems when their governing models or solution strategies differ materially; combine variants when the same model and method suffice. Prioritize actual lecture/textbook examples, and label original problems as supplemental.
- For every central problem, state physical system, Given, Find, assumptions, solution roadmap, intermediate results and explicit final answers (with units and parameter closure where applicable). Distinguish intermediate tools from final engineering outputs. Keep each problem statement visible and detailed teaching/derivation collapsible in Word.
- At QA, audit the concept-to-problem coverage map. If any important content is unassigned, add a problem, variant or checkpoint before export. Prefer the smallest sufficient set, without omitting distinct learning objectives or multiplying redundant exercises. State any remaining gaps.
- Exam fast-track: batch related modules and checks in one active turn when feasible, reuse verified content, minimize administrative checkpoints, and prioritize usable study notes without skipping source/math checks.

## Multipart central problems
- Structure each central problem as an integrated exam-style problem with lettered subparts (a, b, c, ...), as many as necessary to cover the relevant concepts. Include conceptual reasoning, assumptions/model selection, derivation, quantitative calculation, sensitivity or limiting cases where appropriate; do not force every category into every problem.
- Keep the complete problem statement, Given/Find and lettered requirements visible. Place the relevant Teaching Content and worked Solution under separate collapsible headings for each subpart; keep solutions hidden from initial recall where feasible. Link subparts to source pages and concepts. Prefer a coherent progression, but avoid unnecessary dependence on earlier numerical answers (provide carry-forward values in independent assessment when useful).
- Provide explicit final answers by subpart, including units and conditions, and audit coverage across all central problems. Use separate problems only where a new system or materially different model warrants it. Do not turn an untested explanation into a claim of learner mastery.

## Progressive disclosure — avoid leaking solution strategy
- This section supersedes earlier instructions to expose all guided subparts or a detailed roadmap at the start. Default visible problem statement contains physical setup, necessary givens/conditions, and high-level engineering targets A, B, C, ... only. Ask for outputs or phenomena, not the method (e.g. determine the concentration distribution, not "use similarity transformation"). Do not reveal governing equations, dimensionless groups, intermediate variables, or algorithm choice unless given by the source or required for an intentionally guided task.
- Under each high-level target use nested, initially collapsed Word headings: (1) guided subquestions A1, A2, ... ordered by dependencies; (2) further hints/teaching content for individual subquestions; (3) full worked solution and final answers, hidden until needed. Keep hints as neutral as possible at first, increasing specificity only on demand. Avoid leaking answers through heading titles. Separate an optional roadmap and quick recall from the exam-facing problem statement, and keep them collapsed by default when practicing independently.
- Use explicit Word outline levels so the parent hint group can collapse all nested content while high-level targets remain visible. If a source problem itself specifies a method, preserve it and label that version guided; optionally provide a clearly labeled original unguided version. Check that visible prompts contain enough physical information to be solvable, and that optional hints cover lecture concepts without forcing an artificial solution path.
- During QA, inspect the default visible problem view for inadvertent method or answer leakage. Distinguish independent attempts from attempts using guided subquestions, teaching hints, or solutions.
