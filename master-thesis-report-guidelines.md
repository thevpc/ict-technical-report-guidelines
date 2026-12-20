# Recommendations for a Master's Thesis Report

**Author:** Dr. Taha Ben Salah

## Version History

| Version | Responsible | Date       | Description     |
|---------|-------------|------------|-----------------|
| 1.0     | TBS         | 2026/12/20 | Initial version |

---

## 0. Purpose and Sources

This document complements the [Recommendations for ICT End-of-Studies Report](ict-end-of-studies-report-guidelines.md). The end-of-studies guideline targets engineering projects (requirements, design, implementation, tests). This one targets **research master's theses** (problem, state of the art, method, experiments, results and discussion), in engineering and applied sciences.

Each rule has an identifier (**R-xx**) so that reviews can refer to it, and a short check that can be done on the PDF or on the LaTeX sources. The tag in brackets gives the source(s) the rule is taken from or inspired by.

| Tag | Source |
|---|---|
| **[ICT]** | T. Ben Salah, *Recommendations for ICT End-of-Studies Report*, this repository |
| **[DTU]** | Technical University of Denmark, *Rules — Master's thesis* and *Cheating at exams and other forms of assessment*, student.dtu.dk |
| **[RUB]** | Ruhr-Universität Bochum, iSTEM, *Master Thesis Guide*, 2025 |
| **[HB]** | H. El Chaarani, Z. El Abiad, *The Easy Handbook Guide: How to Write a Master Thesis*, new ed., 2021 |
| **[AW]** | Public *Academic-Writing* thesis workflow (rules on LaTeX conventions, citations, forward references, notation registry, quality gates, build verification) |
| **[SUP]** | Supervision practice: recurring defects found when reviewing master's theses |

### Where the sources disagree

This document adopts the convention common to most master's theses and technical reports in engineering, i.e. the overlap of the sources or the norm of the field (IEEE). An official school template, if one exists, overrides layout details (fonts, margins, title page).

| Topic | What the sources say | Adopted convention | Why |
|---|---|---|---|
| Abstract length | [ICT] ≤ 100 words (indexing abstract of an engineering end-of-studies report); [RUB] 200–350; [HB] ≤ 300 | **One paragraph, 200–250 words** for a master's thesis (R-40). An engineering end-of-studies report may use the shorter [ICT] abstract. | A research thesis must report the method *and* numbered results, which does not fit in 100 words; 250 words keeps it concise and within both thesis guides |
| Paragraph separation | [HB] no blank line between paragraphs; [ICT] no superfluous spacing | **Block paragraphs: no indent, a fixed vertical space between paragraphs, applied uniformly** (R-09) | Common style of technical reports; the rule shared by all guides is *one consistent style, no ad-hoc spacing* |
| Person | [AW] "I" throughout; [ICT] passive by default, "I" for personal work, "we" for group work, never "one" | **Passive voice by default; "I" only to emphasise the author's own work or contribution; "we" only for work done jointly with others** (R-19) | A single-author thesis has no "we" to refer to; the passive keeps the focus on the work, and "I" makes the personal contribution explicit where it matters |
| Citation style | [RUB], [HB] author–date; [ICT] "standard format" | **IEEE numeric** (R-30) | Norm of the field (electrical engineering, computer science, IEEE venues) |
| Line spacing | [RUB], [HB] double spacing | **1.5 line spacing** for the body, single for captions, tables, references (R-58) | Common in engineering theses; double spacing is mainly a requirement of humanities and social-science guides |
| Margins and font | [RUB] left 3 cm / right 2.5 cm; [HB] 1 inch all sides; both 12 pt Times/Arial | **A4, 12 pt serif, 2.5 cm margins + 0.5 cm binding on the inner side, justified** (R-58) | Both guides agree on 12 pt and ≈ 2.5 cm; the binding margin covers the 3 cm left margin |
| Introduction length | [ICT] 1–2 pages, never more; [HB] ≈ 10 % of the thesis | **1.5–2 pages** (R-03) | In [HB] the introduction also carries part of the background; here the background belongs to the state-of-the-art chapter |
| Part order | [RUB] lists and acknowledgments after the references; [ICT], [HB] in the front matter | **Front matter: acknowledgments, abstract, contents, lists of figures, tables, abbreviations, symbols** (R-01) | Usual order of engineering theses and of LaTeX report classes |

---

## 1. Structure of the Document

**R-01 Standard order.** Title page, dedication (optional), acknowledgments, abstract (+ *Résumé* in French and Arabic summary if the school requires them [ICT]), table of contents, list of figures, list of tables, list of abbreviations, list of symbols, General Introduction, chapters, General Conclusion, bibliography, appendices. [ICT] [RUB] [HB]
*Check:* the table of contents follows this order.

**R-02 Balanced chapters.** The volume of chapters must be homogeneous: if a chapter becomes too short, merge it into another; if too long, split it [ICT] [HB]. Indicative share of the body [HB, adapted]: Introduction ≈ 5 %, state of the art ≈ 20 %, formulation/method ≈ 15 %, implementation and validation ≈ 22 %, results and discussion ≈ 30 %, conclusion ≈ 5–8 %. No core chapter more than about 1.5 × another [SUP].
*Check:* word count per chapter (e.g. `texcount` on each chapter file).

**R-03 Target sizes** (body text, A4, 12 pt; the whole thesis 40–100 pages excluding references [RUB]). Typical layout of a four-chapter thesis:

| Part | Pages | Words of running text |
|---|---|---|
| General Introduction | 1.5–2 (one full page minimum, never more than two [ICT]) | 500–900 |
| Chapter 1 — State of the art | 8–10 | 3 000–3 500 |
| Chapter 2 — Problem formulation / method | 6–8 | 2 500–3 000 |
| Chapter 3 — Implementation and validation | 9–11 | 3 000–3 500 |
| Chapter 4 — Results and discussion | 12–15 | 3 500–4 500 (plus figures) |
| General Conclusion and Perspectives | 2–3 | 700–1 100 |

**R-04 Every chapter has the same skeleton:** an introduction (what the chapter does and why), numbered sections, and a conclusion (what was established and how it leads to the next chapter). Introductions, conclusions and linking material between chapters support the overall argument [HB] [ICT]. A chapter conclusion announces only what the next chapter really contains [SUP].

**R-05 Heading depth.** Table of contents up to level 3 (e.g. 1.1.1) [ICT]; never more than 4 numbering levels anywhere [ICT]. A section is not split into a single subsection: if there is a 3.4.1 there must be a 3.4.2 [RUB]. A subsection is at least two paragraphs long [SUP].

**R-06 Titles.** The chapter title in the table of contents is the same as on the chapter's first page; captions in the List of Figures/Tables match the captions in the text word for word [RUB]. Titles are noun phrases ("Model validation"), not questions or colloquial phrases; a heading is never "Diagram of …" [ICT].

**R-07 Introduction and conclusion contents.**
- *General Introduction* — funnel shape (general context → specific problem → precise objective) answering *Why?* (context), *What?* (objective), *How?* (outline) [ICT]. It states the background and the research gap, the problem and why it matters, the objective, the research questions (numbered), the method in one paragraph, and the map of the thesis [HB]. Avoid overly broad openings [ICT].
- *General Conclusion* — reminder of the problem, summary of what each chapter established, the **answer to each research question** with numbers [HB], limitations, perspectives (R-49). No sentences of the type "I learned interesting things" [ICT].

---

## 2. Paragraphs and Sentences

**R-08 A paragraph has at least two sentences.** One idea per paragraph: a topic sentence, then development (explanation, evidence, consequence). No orphan sentences [ICT].
*Check:* no paragraph in the PDF ends after its first full stop (list items, captions and equations excepted).

**R-09 Paragraphs are visibly separated** (block paragraphs). Use a blank line between paragraphs in the LaTeX source **and** a vertical space in the PDF:
```latex
\usepackage{parskip}           % space between paragraphs, no indent
```
or
```latex
\setlength{\parskip}{0.6\baselineskip}
\setlength{\parindent}{0pt}
```
One style for the whole document. Never `\\` or `\newline` to end a paragraph; no superfluous blank space either [ICT].
*Check:* in the PDF, every paragraph is separated from the next by a visible gap.

**R-10 Short sentences** [ICT]. Aim for 15–25 words per sentence; split sentences over about 35 words. Avoid chains of semicolons.

**R-11 Lists are for enumerations, not for arguments.** A list is introduced by a full sentence and has at least two items. Reasoning and interpretation are written as paragraphs [SUP].

**R-12 Guided reading** [ICT]. The report must remain understandable if all figures and tables are removed: the paragraph around each figure introduces it and explains its content ("Figure X presents … It distinguishes … The first …"). "Table 4.2 gives the comparison." is never a paragraph by itself.

---

## 3. Register and Claims

**R-13 Neutral scientific register.** No colloquial phrasing, no marketing words ("intelligent", "powerful", "seamless", "robust" without evidence), no rhetorical questions, no clichés [ICT] [SUP].

**R-14 No overstatements.** A figure *shows*, *indicates* or *suggests*; it never *proves* or *confirms*. Words to avoid unless backed by a test: *proves, confirms, demonstrates, guarantees, optimal, significantly, clearly, perfectly, exact* [SUP]. A performance claim needs a comparison with a reference or a baseline.

**R-15 Claims are traceable.** Every statement in the Abstract and the General Conclusion points to a section, table or figure. A hypothesis is written as a hypothesis ("a possible cause is …"), never as a finding [SUP] [AW].

**R-16 Justify every choice** [ICT]. Never just "X was used": explain why X and not an alternative (solver, algorithm, library, database, platform), and give precise versions (e.g. "Python 3.11", not "Python").

**R-17 No leftover notes.** No editing notes, to-do items, code-review remarks, placeholders (`[Institution]`, `TBD`) or comments about earlier drafts in the PDF [SUP].

**R-18 No annotation tags in the text** (`[Proven]`, `[Assumed]`, `[Remark]`, …). The status of a statement is given by its environment (Definition, Assumption, Proposition, Theorem, Remark) and by the proof [SUP].

**R-19 Person and tense.** Write in the passive voice by default ("the simulation server was coupled to …", "the reference design was simulated …"). Use "I" only to emphasise the author's own work or contribution ("I designed the reward …", "I implemented the environment …"), and "we" only for work done jointly with others (e.g. with the supervisors). Never use the impersonal "one" [ICT]. Present tense for what the thesis states and for general facts; past tense for what was done in the experiments [AW].

---

## 4. Figures and Tables

**R-20 Every figure and table is labelled, cited in the text and discussed** [ICT] [RUB]. The reader only notices the trends that the text points out [RUB]. Discussion = what it shows → comparison with reference or baseline → explanation → what it does not show [SUP]. "A graph without analysis is useless" [ICT]; reading out every value of a plot is not an analysis either.

**R-21 Captions are self-contained:** a title summarising the content and a legend giving all keys to symbols, error bars, number of runs/seeds and whether values are averaged [RUB]. "Front view" is not a caption.

**R-22 Figures are clean exported plots** — vector PDF where possible; no window title bars, buttons, or phone photos of screens [ICT]; axes labelled with quantity and unit; font readable at print size [RUB]; legend entries meaningful. Redraw simple images yourself; give the source of any figure not made by you [ICT].

**R-23 Consistency.** Same colours/line styles for the same method or design in all figures; same units across figures and tables; figures and tables numbered the same way throughout (e.g. 4.1, 4.2, A.1) [RUB]. Avoid large blank areas caused by oversized figures [HB].

**R-24 Tables:** `booktabs` rules only (never `\hline`), `threeparttable` for notes, units in the column header, numbers aligned with `siunitx` `S` columns, the same number of decimals within a column [AW]. A comparison table uses objective criteria, and each significant row or column is commented in the text [ICT].

---

## 5. Equations, Notation, Numbers and Units

**R-25 Equations are part of sentences** and punctuated. Every symbol is defined at first use and keeps one meaning in the whole thesis; keep a **notation table** (symbol, meaning, unit, value per experiment) and check every chapter against it [AW]. A parameter has one value per experiment everywhere in the thesis [SUP].

**R-26 SI units with `siunitx`** [RUB]: `\qty{10.06}{\giga\hertz}`, `\qty{-23.9}{\decibel}`; a space between number and unit; × with spaces for multiplication (6.2 × 10⁸).

**R-27 Precision matches resolution.** No more digits than the measurement step, grid, mesh or number of runs supports (a value read on a 5 MHz grid is given to the nearest 5 MHz) [SUP].

**R-28 Errors in the right unit.** Absolute errors in the unit of the quantity (and % if useful); never a percentage of a logarithmic quantity such as dB. Over several runs: mean ± standard deviation or median and range, and state the number of runs [SUP] [RUB].

---

## 6. Citations and Bibliography

**R-29 Cite at first use** every method, tool, library, dataset or figure taken from elsewhere [SUP]. Text reused with modifications is also cited [ICT].

**R-30 One citation style, IEEE numeric**; every bibliography entry is cited in the text and every citation is in the bibliography [ICT] [AW]; DOIs where they exist; web sources with access date [ICT]. Direct quotes are in quotation marks with the reference and page number [AW] [ICT]. No "ibid." / "op. cit." [AW]. Manage references with Zotero/BibTeX [ICT]. Classify sources if useful (books/theses, articles, documentation, web) [ICT].

**R-31 Source quality.** Read what you cite — never describe a work from its abstract only [RUB]. Prefer peer-reviewed journals and conferences, official documentation, technical books; Wikipedia is not a reference [ICT]. The literature review is focused on the thesis subject and is *critical*, not only descriptive [DTU] [HB].

---

## 7. Language and Typesetting

**R-32 Spelling and grammar checked** on the whole document, including captions, tables and bibliography (spell-checkers are acceptable without citation [DTU]). Formulation and spelling count in the grade [DTU]. Choose British or American English and do not mix (*optimisation/optimization*) [RUB].

**R-33 Names spelled correctly and consistently:** institution, department, degree, supervisors, software and product names [SUP].

**R-34 Abbreviations** defined at first use and listed alphabetically in the list of abbreviations [ICT]; do not define an abbreviation used only once [SUP].

**R-35 Cross-references** with `\cref`/`\Cref` and label prefixes (`ch:`, `sec:`, `fig:`, `tab:`, `eq:`, `app:`); never hard-coded numbers [AW]. The state-of-the-art chapter gives forward references to where each concept is used later [AW].

**R-36 Punctuation and page breaks** [ICT]: no space before punctuation, one after (in French text: non-breaking space before `; : ! ?`); paragraphs justified; header/footer with page numbers; no heading alone at the bottom of a page and no single line of a paragraph alone at the top (widows/orphans) [ICT] [HB].

---

## 8. Front Matter

**R-37 Title page:** school, department, degree, title, author, date of defence, academic year, jury (names, affiliation, role), supervisors — all filled in, no placeholders [SUP]. No printed page number [HB] [RUB].

**R-38 Dedication** (optional): personal, short, on its own unnumbered page; not addressed to fellow students [ICT].

**R-39 Acknowledgments** (mandatory, always plural): thank those who contributed to the work, from the highest-ranking (school director) to the direct supervisors; thank the jury members by name when known; family is thanked in the dedication, not here [ICT]. Dignified tone, consistent person [RUB].

**R-40 Abstract:** one paragraph, 200–250 words. It states, in this order: purpose and problem, design/method, main findings **with numbers**, interpretation and main limitation [HB]. It describes what *has been* done, specific to the project — it is not an introduction [ICT]. Comprehensible without the thesis; no citations; avoid abbreviations or define them [RUB]. French/Arabic versions (if required) carry the same ideas but are not word-for-word translations [ICT].

**R-41 Keywords:** 5 or 6 at most, ordered from the most general to the most technical, using standard technical terms [ICT].

**R-42 Table of contents and lists** generated automatically; list titles not numbered; front matter paginated in small Roman numerals, body in Arabic numerals starting at 1 with the General Introduction [ICT] [RUB] [HB]. Do not list the title page or the table of contents itself [RUB].

---

## 9. Content of Each Part

**R-43 Research questions** are clear, focused, concise and answerable with the available data and time [HB]. They are numbered in the Introduction and answered one by one in the Conclusion [HB].

**R-44 State of the art** [ICT] [HB] [DTU]: present existing solutions and their limits; build a comparison table with objective criteria; comment each significant row/column; end with the gap. It does not yet propose the solution. It contains literature *criticism*, not only description [DTU].

**R-45 Methods are reproducible** [RUB]: a reader must be able to repeat the work from the description (parameters, versions, seeds, budgets, hardware) without excessive detail; published methods are cited and only the modifications described. Long material goes to an appendix.

**R-46 Results and discussion are distinct** [RUB] [HB]. Results: statement of results with figures/tables and linking sentences explaining why each experiment was done. Discussion: what the results mean ("So what?"), comparison with the literature and the references, possible mechanisms, implications [HB]. If results are weak or negative, still write a full discussion of why and what it means [RUB].

**R-47 Answer the research questions with evidence:** each answer cites the table or figure that supports it [HB] [SUP].

**R-48 Technical problems** encountered and how they were solved may be reported (S.T.A.R.: Situation, Task, Action, Result) — juries value this [ICT].

**R-49 Perspectives** are concrete continuations the author knows how to carry out; no clichés such as "the method could be improved" [ICT]. Order them by priority.

**R-50 Appendices** are titled, referenced in the text, and listed in the table of contents; "Appendix A" only if there is an "Appendix B" [RUB]. No source code in the body; only short, essential extracts in an appendix [ICT].

---

## 10. Integrity and Use of AI

**R-51 Plagiarism.** Any quote, paraphrase, translation, figure, data or idea from another source carries a precise reference [DTU] [ICT]. Run a similarity check (e.g. Turnitin) before submission; a similarity below about 20 % is commonly accepted [HB], and every remaining match must be a cited quote.

**R-52 Self-plagiarism.** Text from one's own earlier graded work (e.g. a previous report) is quoted and referenced like any other source [DTU].

**R-53 Use of AI tools.** Content written or solved by an AI tool and not declared is plagiarism; spelling/grammar correction is accepted without citation [DTU]. The thesis makes clear which parts come from the author and which from other sources, including AI tools [DTU]. Follow the school's policy, declare the use in the front matter, and be able to explain every sentence, equation and figure at the defence [SUP].

---

## 11. Checking a Version Before Sending It

**R-54 Build check** [AW]: the PDF compiles from a clean state with no undefined references or citations ("??"), no overfull boxes visible in the text, and the bibliography complete.

**R-55 Self-assessment** [AW]: before sending a version, score each chapter 1–10 on *clarity, rigor, consistency, completeness, presentation*, with one line of justification; any score below 5 comes with the planned fix.

**R-56 The take-over test** [ICT]: "another engineer could take over to continue the project without having to ask you questions." Code, data, commands and parameters needed to do so are referenced (repository, commit, appendix).

**R-57 Send drafts early:** give the supervisor a full draft well before the deadline (at least 3 weeks for the final version) [RUB].

**R-58 Page format** [RUB] [HB]: A4; 12 pt serif font for the body; 1.5 line spacing for the body, single spacing for captions, tables and references; margins 2.5 cm with 0.5 cm extra on the binding side; justified text; each chapter starts on a new page; no bibliography entry split across two pages [RUB].
```latex
\documentclass[12pt,a4paper]{report}
\usepackage[a4paper,margin=2.5cm,bindingoffset=0.5cm]{geometry}
\usepackage{setspace}\onehalfspacing
\usepackage{parskip}
```

### Quick Self-Check

- [ ] Page format: A4, 12 pt, 1.5 spacing, 2.5 cm margins + binding, justified (R-58).
- [ ] Front matter complete, no placeholders (R-37…R-42, R-17).
- [ ] Abstract: one paragraph, 200–250 words, purpose → method → numbered findings → limitation; 5–6 keywords (R-40, R-41).
- [ ] Introduction 1.5–2 pages with numbered research questions; Conclusion answers each one (R-07, R-43, R-47).
- [ ] Chapter sizes within R-03 and balanced (R-02); every chapter has an introduction and a conclusion (R-04).
- [ ] Every paragraph ≥ 2 sentences and visibly separated (R-08, R-09).
- [ ] Every figure/table labelled, cited and discussed; captions self-contained; no screenshots (R-20…R-22).
- [ ] No "proves/confirms", no claim without reference or baseline, no tags or notes (R-14, R-15, R-17, R-18).
- [ ] Every technical choice justified with versions (R-16); methods reproducible (R-45).
- [ ] Results and discussion distinct; discussion answers "So what?" (R-46).
- [ ] One value per symbol, notation table up to date; precision matches resolution (R-25, R-27).
- [ ] Bibliography complete, IEEE style, all entries cited (R-29…R-31).
- [ ] Spell-check done; consistent English variant (R-32).
- [ ] Similarity check run; AI use declared (R-51, R-53).
- [ ] Clean build, no "??" (R-54); self-assessment scores attached (R-55).
