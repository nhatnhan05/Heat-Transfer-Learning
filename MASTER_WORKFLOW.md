# Master workflow v1.1 — Problem-driven modular learning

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

## Gold-standard reference example — Lecture 20 (Arnold problem)

This is an original demonstration of the required document structure based on Example 20.1-1, not a template to copy blindly into unrelated lectures. The structure, not the evaporation content, generalizes. Use the latest progressive-disclosure rules over any earlier contradictory instruction.

### 1. Exam mode: the only content visible at first

**Problem 1 — Unsteady evaporation**

Pure liquid A evaporates into a constant-cross-section semi-infinite tube initially filled with pure gas B. The liquid level is maintained at z=0; B cannot enter the liquid. Assume an ideal binary gas, one-dimensional transport, constant temperature T, total pressure P, and binary diffusivity D_AB, with no reaction. The interfacial gas composition x_A0 is maintained constant (0<x_A0<1). Surface area is S.

Given D_AB, S, T, P, x_A0, and the position/time or time interval of interest:

**A.** Determine the gas-phase concentration distribution of A as a function of position and time.

**B.** Determine the instantaneous evaporation rate.

**C.** Determine the amount of A evaporated between times t1 and t2.

**D.** Analyze how increasing diffusivity and elapsed time affect the above results, holding other parameters fixed.

Each target has a neutral, collapsed "Guided questions" heading and a separate collapsed "Worked solution" heading. Do NOT reveal the PDE, Stefan flow, similarity coordinate, error function, formula map, or intermediate results in this initial view. Physical assumptions actually given by the problem are not hints and must remain visible. A–D are desired outputs, not prescribed methods.

### 2. When the learner opens A — Guided questions

A1. What transport processes must be included in the gas phase? Explain the motion of both species.
A2. How can the mixture velocity be determined from the information at the interface?
A3. What mathematical model and conditions describe the concentration distribution?
A4. How can the mathematical model be reduced to a more tractable problem?
A5. Determine the concentration distribution and the parameters needed to evaluate it.

Under each question, a neutral "Hint A1", "Hint A2", etc. heading is collapsed by default. Do not call the heading "Hint A4 — similarity transformation": that gives the method away. Asking A1–A5 is already guided practice, not independent problem solving.

Example of the detailed content hidden inside Hint A2:
- Start from total molar conservation and the boundary condition for B. If further support is needed, expand the teaching explanation.
- Teaching: constant total molar concentration c=P/(RT) means no net total accumulation, not zero velocity. In 1D, no reaction gives partial_z(cv*)=0. At the fixed interface N_B=0; therefore N_A,0=cv*. Combine this with Fick's law and convective flux to express velocity in terms of the unknown gradient.
- Result: v*=-D_AB/(1-x_A0)(partial_z x_A)_0. The unknown gradient motivates A3.
- Source: lecture slides 6–8 and textbook pp. 613–614.
Do not expose that result until the teaching or solution section is opened.

B guided questions: identify which interfacial quantity measures the rate; relate that quantity to the requested vapor volume per time. C guided questions: distinguish instantaneous and accumulated amounts; determine the quantity over the specified interval. D guided questions: hold other variables fixed; derive ratios and explain physical trends. Add a neutral checkpoint on reference frames or scaling if the problem's subparts do not cover those lecture prerequisites.

### 3. Worked solutions (hidden by default)

The complete teaching and derivation for A must be present, even though the compact excerpt below only illustrates the required answer logic. Do not replace a full solution with this short summary.

- A: conservation + flux -> PDE and IC/BC -> similarity transformation -> ODE -> integration and parameter closure. Let D=D_AB, Z=z/sqrt(4Dt), X=x_A/x_A0. The ODE is X''+2(Z-phi)X'=0 with X(0)=1 and X(infinity)=0. Final result: x_A=x_A0 erfc(Z-phi)/(1+erf(phi)); concentration C_A=c x_A if requested. Determine phi from phi=x_A0/(1-x_A0) exp(-phi²)/[sqrt(pi)(1+erf(phi))]. Check both BCs, units and parameter closure. The result is evaluable from the givens.
- B: v*=phi sqrt(D/t); N_A,0=cv* in mol/(m² s). Final vapor-equivalent volumetric rate = S phi sqrt(D/t) in m³/s, at system T,P. Molar rate = c times volumetric rate; distinguish these outputs.
- C: final vapor-equivalent volume over [t1,t2] = 2S phi sqrt(D)(sqrt(t2)-sqrt(t1)). Multiply by c for moles. For mass, multiply moles by molecular weight, if provided or independently justified. Not liquid volume.
- D: at fixed x_A0, rate scales as D^(1/2)t^(-1/2); cumulative volume from time zero scales as D^(1/2)t^(1/2). At fixed D, quadrupling time doubles cumulative volume but halves instantaneous rate. At fixed t, quadrupling D doubles both. Explain the expanding diffusion layer and declining surface gradient. For an arbitrary fixed interval, use the difference of square roots, not simply sqrt(interval length).

Mark source-derived versus supplemental material. For this lecture, parameter closure and cumulative volume appear in the textbook; cumulative volume goes beyond the final lecture slide. Preserve the actual lecture's coverage and note source discrepancies. Put numeric examples, if needed, under the worked solution or use a separate original practice variant.

### 4. Actual Word heading tree (normative example)

Use native Word styles with outline levels. Title and problem givens are normal/non-collapsible body content. Use this hierarchy (H1/H2 visible and expanded initially, H3/H4 collapsed initially):

    H1  Problem 1 — Unsteady evaporation
        [Normal] Physical setup, assumptions and givens
        H2  A. Determine the concentration distribution
            H3  Guided questions
                [Normal] A1. What transport processes must be included?
                H4  Hint A1
                    [Normal] Teaching explanation, equations, derivation as appropriate
                [Normal] A2. How can the mixture velocity be determined?
                H4  Hint A2
                    [Normal] Teaching explanation
                [Normal] A3–A5 and corresponding nested hints
            H3  Worked solution
                [Normal] Complete derivation, checks, final answer A
        H2  B. Determine the instantaneous evaporation rate
            H3  Guided questions
                [Normal] B1, B2, ...
                H4  Hint B1
                    [Normal] Teaching content
            H3  Worked solution
                [Normal] Complete solution and final answer B
        H2  C. Determine the amount evaporated in the interval
            H3  Guided questions
            H3  Worked solution
        H2  D. Analyze changes to the results
            H3  Guided questions
            H3  Worked solution
    H1  Problem 2 — [only if distinct lecture objectives require it]
    H1  Quick recall [initially collapsed; no answers visible in exam mode]
    H1  Coverage and source notes [initially collapsed; roadmap optional]

**Important implementation correction:** In Word, a heading collapses everything through the next heading of the same or higher level. Consequently, plain A2 text placed after an H4 Hint A1 may be hidden with Hint A1. For a real export, use H4 for each guided question itself (A1, A2, ...), expanded when the H3 group is opened, and H5 for each individual neutral "Hint A1" heading, collapsed by default. Put the guided question text in H4 or its opening paragraph BEFORE H5. The actual robust hierarchy is H1 Problem > H2 target > H3 Guided questions > H4 A1 > H5 Hint A1; H3 Worked solution is a sibling of Guided questions. H4 question headings must not reveal specific methods at the initial guidance level. End each hint with the next H4 or H3/H2/H1. Use actual heading outline levels and collapsed OOXML properties; validate default visible view and nesting in desktop Word when available. A PDF rendering alone cannot verify collapse behavior; disclose that limitation.

### 5. Counterexamples and coverage test

BAD visible target: "A. Use Fick's law and a similarity transformation to solve the PDE." It reveals method selection.
GOOD visible target: "A. Determine the concentration distribution of A throughout the gas."
BAD visible heading: "Hint A2 — apply total molar conservation."
GOOD visible heading: "Hint A2."
BAD solution: stop at a PDE without solving the requested distribution; leave phi unspecified despite given x_A0.
GOOD solution: provide concentration profile, parameter closure, units and physical checks.
BAD coverage: invent three redundant evaporation problems with different numbers to satisfy an arbitrary problem count.
GOOD coverage: use one multipart evaporation problem plus short scaling/reference-frame checkpoints; add a separate problem if a different governing model or learning objective genuinely requires it.

Example coverage map:
- slides 2–5: reference frames and characteristic transport scales -> A1/D and prerequisite conceptual checkpoint.
- slides 6–8: physical system, continuity, interfacial flux, governing PDE -> A1–A3/B.
- slides 9–13: similarity, ODE, integration, error function -> A4–A5.
- slides 14–15: parameter interpretation and evaporation rate -> B; C is textbook-supported extension.
- textbook 20A.1/20A.3 -> independent numerical transfer practice; do not claim numerical solutions unless inputs verified.

For every new lecture, rebuild this mapping from the actual sources. Do not assume the same number of targets, same techniques, or same depth. The aim is the minimum sufficient set of complete engineering problems, with hints hidden until requested.

## v1.1 — Exam-focused tutoring and persistent workflow (2026-12-12)

This update takes precedence over earlier conflicting wording; keep the Gold-standard Example and existing module content. It records general tutoring conventions, not individual learner assessments.

### Startup and scope
- Read README.md, MASTER_WORKFLOW.md, progress.json and the relevant lecture status/roadmap before starting or resuming. Reuse checked content and resume next_action. If access or source files are missing, disclose this and continue only with supported work.
- Inspect all lecture slides and relevant textbook sections. Inventory section and equation numbers, worked examples AND exercises, pages, missing sources, and topics with insufficient practice. Classify each item as Core, Textbook practice or Supplementary. Keep supplementary content proportionate to the exam objective.
- Maintain a separate worked-example coverage audit (in textbook_practice.md or a linked example_audit.md), including ID, page, relationship to lecture, status, and reason for any deferral. Do not equate exercise coverage with example coverage. A directly relevant unaddressed example is a remaining gap, not a completed gate. Do not claim exam likelihood without evidence.

### Teaching and interaction
- Use Vietnamese explanations and English technical terminology and problem statements. Choose the smallest sufficient set of physically distinct central problems; specify geometry, coordinates, givens, desired outputs and necessary or to-be-determined assumptions.
- Before each significant formula or transformation, explain the physical situation, current unknown, why it matters, available information, why the selected governing principle is useful, and what the step accomplishes. Explicitly teach the starting reflex and recognition of a solution method, not just algebra.
- Derive from a stated starting equation; track terms, signs, coefficients, units, IC/BCs and limiting cases. Explain the conditions for zero/constant assumptions. Teach reusable mathematical recognition (reverse product rule, chain rule, separation, similarity or flux conservation) only as relevant. Draw a schematic when it clarifies geometry or mechanisms.
- Ask 1–2 neutral questions after a coherent group of concepts; do not reveal formula or solution method in the independent prompt. Give hints only on request or demonstrated difficulty. After a misconception, briefly correct the underlying issue, then ask a modified check and a new advancing question. Do not repeat excessively when independent evidence supports moving on. Respect requests to defer a topic; record pending review without claiming mastery.
- Distinguish covered, understood with support, independently recalled/solved and pending review; retain earlier detailed state conventions and evidence requirements. Prefer short, meaningful mnemonic systems, dimensional checks and physical relationships over many disconnected mnemonics.

### Textbook practice
- Scan worked examples and exercises before choosing practice. Prioritize direct lecture relevance, distinct solution methods, documented exam relevance and conceptual gaps. Record source identifiers and page references.
- When a specific textbook problem is requested, provide a self-contained English problem statement with physical setup, geometry, givens, all relevant subquestions, referenced equations and conditions, using original wording where permitted or a faithful paraphrase otherwise. State missing referenced material instead of inventing it. Label any added questions. In interactive problem-only mode, do not include hints or solutions unless requested. In Master Notes, keep solutions separate and collapsed.
- Do not publish textbook problem text or instructor materials in the public repository; public notes may use original practice problems and concise source references.

### Master Note export (on request)
- One DOCX per lecture, named Heat_and_Molecular_Transfer_Lecture_XX_[Lecture_Title]_Master_Note.docx (use filesystem-safe title). Include Lecture Overview, Main Problems, Quick Recall (compact knowledge plus separate recall questions), My Misconceptions (only evidenced and stored privately), Textbook Practice, Pending Review, and Source Coverage.
- Preserve the robust hierarchy: H1 Problem; H2 main target A/B/C; H3 Guided Questions (collapsed); H4 guided question; H5 neutral Hint (collapsed); sibling H3 Worked Solution & Knowledge (collapsed). Main problem and targets remain visible. Keep formula/answer-bearing overview, recall, solutions and review sections collapsed by default when they would reveal the answer. Use editable Word equations where feasible. Check heading scopes, actual document creation, readability, notation and rendering; report if desktop Word collapse interaction could not be tested.
- Export from checked canonical modules when available. If a locally completed export is not fully synced, report that gap rather than treating metadata as full content.

### Checkpoints and privacy
- Per lecture retain roadmap.md, sources.md, status.json, modules/, recall.md, textbook_practice.md, validation.md, and existing compatible files. Use misconceptions.md and individual question outcomes ONLY in a verified private storage location; for public repos, retain generic concept pitfalls and content-progress metadata only. Keep personalized misconceptions and pending learner review in the local/private Master Note or chat.
- Batch updates by completed module and verify commits by reading back. Preserve existing content and schema compatibility; update progress.json and status.json for meaningful changes. Separate content coverage, export status and learner mastery.
- Exam fast-track: prioritize coverage across lectures before deep redundant practice, reuse checked modules, proceed without needless confirmations, and avoid unnecessary supplementary work. If only a subset can be completed in the active session, persist remaining tasks and disclose blockers.
