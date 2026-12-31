# Working in this course's instructor repository

For AI coding agents (Claude Code, GitHub Copilot, Codex and others) helping the course staff here, and for the staff who want to know what their agent has been told. The full guide for people is [`docs/instructor_tutorial.md`](docs/instructor_tutorial.md).

This is the **instructor repository** of a course that runs on Kriyadhya, an AI teaching assistant. It is private to the course staff. It holds the source of the course's assignments: notebooks with model answers, rubrics and hints for the tutor. Students never see this repository. They see the notebooks Kriyadhya builds from it, with the answers, rubrics and hints removed, and the files the staff give out from `handouts/`.

## Rules

- **Solutions stay here.** Model answers, rubrics, hints and marking notes belong in the answer regions of notebooks (below) or in files outside `handouts/`. Never put them in a question cell, in a `##Note` cell, or anywhere under `handouts/`: everything under `handouts/` goes to every student's repository.
- **Upload and publish only when the staff ask.** `aita author upload` changes what the course has; with `--publish`, students see it. `check` and `preview` change nothing; run them freely.
- **Ask before changing `environment.yml`.** Kriyadhya copies it into every student's repository when it is pushed, and students then rebuild their environment.
- **Don't read or handle student data.** Submissions, grades and tutor conversations stay on the Kriyadhya platform. Nothing in this repository should contain them, and you shouldn't ask for them.
- **Don't commit secrets** (tokens, keys, `.env` files).

## Layout

```text
environment.yml   the course environment; Kriyadhya copies it to the starter and every student
docs/             the instructor tutorial
examples/         templates: a lab, a quiz, practice, a project brief
src/labs/         labs (one notebook each; the file name becomes the assignment id)
src/quizzes/      quizzes
src/practice/     ungraded practice
src/projects/     project briefs (entered in the console, not uploaded)
handouts/         files for students, laid out as in their repositories (released from the console)
```

## The notebook format

Assignments are Jupyter notebooks. Kriyadhya also reads nbgrader and Otter-Grader notebooks; new ones should use its own format. `examples/lab_template.ipynb` shows every part. In short:

**A question** is a markdown cell whose first line is the number and marks in bold, marks inside the bold, with the question on the following lines:

```markdown
**Q3 (5)**
Explain why the bias estimate gets better with longer recordings, and when it stops getting better.
```

Number questions 1, 2, 3… once each, in whole numbers. Setup cells a question needs (loading data, a plot) go after its heading and before its answer.

**The answer region** is hidden from students. It starts with a cell whose first line is `##Ans` and runs to the next question heading:
- written answer: a markdown cell starting `##Ans`, then the rubric;
- code answer: a code cell whose first line is `## Ans`, then the solution; the rubric in the next markdown cell. To give students starter code, wrap only the solution lines in `### BEGIN SOLUTION` / `### END SOLUTION`; students get the rest of the cell.

**The rubric** is parts whose percentages add up to exactly 100:

```markdown
##Ans
##40% Names the three translations and three rotations.
##60% Explains that a rigid body has no internal degrees of freedom. Naming only "position and orientation" earns half of this part.
```

The grader sees only the parts: text before the first part and solution code are ignored, so put the key facts and expected numbers inside the parts. A good part can be judged on its own, says what partial credit looks like, and names common mistakes. The grader sees the student's answer cells and their outputs, not their files or screen. For a rubric with two or more parts, the grader gives marks per part and says where in the answer it found each.

**Showing the breakdown.** To show students how marks divide, number the parts in the question with their share, `1. (20%) …`, `2. (70%) …`, and give the rubric the same parts in the same order. Students then get an answer cell with the same labels.

**Hints for the tutor** (optional), after the rubric in the same cell, gentlest first: `##Hint1 …`, `##Hint2 …`. The tutor gives them one at a time to a stuck student and never goes past the last. Write them for a misconception the staff see every year, the course's own method or notation, or to limit how far help goes. Never put hints where students can see them.

**Text between questions.** Cells after an answer belong to that answer and are hidden. For notes students should see (teaching before the next question, closing remarks), start the first note cell with `##Note` (no space: `## Note` is a markdown heading). Students see it without that line, and the tutor reads it as background for the next question. A cell containing only `##End` ends an answer without a note.

**Project steps.** A `##Milestone M2` line in the answer region marks a question as a step of the course project.

## Checking and uploading

The `aita` command comes with the course environment (`pip install aita-client` otherwise). It signs in through the browser the first time; no AI runs for any of these commands:

```bash
aita author courses                          # the courses the signed-in instructor teaches
aita author check src/labs/lab01_imu.ipynb   # questions, points, rubric parts, warnings
aita author preview src/labs/lab01_imu.ipynb # writes lab01_imu.student-preview.ipynb: what students get
aita author upload src/labs/lab01_imu.ipynb  # only when asked; shows what it will do and needs --yes
```

- Run `check` after editing a notebook and fix what it warns about. Exit status 1 means warnings; `--json` gives them in a form to read.
- Open the preview to make sure no answer, rubric or hint shows. Don't commit preview files.
- `upload` takes `--course`, `--id` (default: from the file name), `--title`, `--kind lab|quiz|practice`, `--open` and `--due` (local time, `2027-01-06 09:00`), `--publish` and `--yes`. Without `--publish` the assignment is a draft that only staff see. Re-uploading replaces the assignment and keeps its submissions.
- Large data files: `aita data upload --server <url> --course <course> FILE...`, then name them in a data list under `handouts/` (tutorial §8.2).

The server's address is in the course's console; pass it once with `--server https://…`.
