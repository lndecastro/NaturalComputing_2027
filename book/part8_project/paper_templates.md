# Writing the Paper

The final paper follows one of two scientific formats, at the student's choice: the **IEEE conference** format or the **Springer Lecture Notes in Computer Science (LNCS)** format. Both are widely used in natural computing venues (for example, IEEE CEC and the EvoStar conferences, whose proceedings appear in LNCS). LaTeX is recommended; Word templates are acceptable.

## Templates

| Format | LaTeX | Word | Length in this course |
|---|---|---|---|
| IEEE conference | `IEEEtran` class, `conference` option; available on Overleaf as "IEEE Conference Template" | IEEE conference template (US letter) | 6 to 8 pages including references |
| Springer LNCS | `llncs` class; available on Overleaf as "Springer Lecture Notes in Computer Science" | Springer LNCS Word template | 12 to 15 pages including references |

The official templates are distributed by IEEE (Author Center, conference templates) and by Springer (LNCS "Information for Authors of Springer Computer Science Proceedings"). Always download them from those sources or from the Overleaf gallery, and do not alter margins or fonts.

## Structure

The paper follows the usual structure of a research paper. The suggested proportions are for the LNCS length; scale them for IEEE.

1. **Abstract** (150 to 250 words). Context, problem, the proposal in one sentence, how it was tested, the main result stated concretely, and its significance.
2. **Introduction** (1 to 1.5 pages). The field, the gap, the question, the contributions as a short numbered list, what is *not* attempted, and a roadmap paragraph ("This paper is organized as follows...").
3. **Background and related work** (2 to 3 pages). The natural computing approach, the second field, and prior work that merges them, compared critically.
4. **The proposal** (2 to 3 pages). The mapping between the two fields, with a diagram, pseudocode, and the role of each parameter.
5. **Experiments** (3 to 4 pages). Hypothesis, problems, baselines, budget, number of runs, results with variance, and statistical tests (see [Experimental design](experimental_design.md)).
6. **Discussion** (1 page). Why the results came out as they did, scope, and threats to validity.
7. **Conclusions** (0.5 page). What was proposed, what was found (with numbers), limitations, and next steps.
8. **AI use statement** (a short paragraph, before the references). Tools used, for what, and how their output was checked.
9. **References.** At least 15, all verified, in the citation style of the chosen template.

## Figures and tables

Every figure and table is referenced in the text and has a caption that can be read on its own. Plots of stochastic results show a measure of variation (a band, error bars, or box plots). Tables of results mark the best value per row and report the statistical test used. NB08 produces a LaTeX table in the expected style.

## Response to reviewers

The final paper is submitted with a one-page response to the two peer reviews received. For each comment, state what was changed and where, or why no change was made.
