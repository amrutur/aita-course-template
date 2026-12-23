# AI-TA course template

A starting point for an instructor's repository on AI-TA. Make one private copy per course, named `<course>-instructor`. Your notebooks here hold solutions and rubrics, so **keep your copy private**.

```text
<course>-instructor/
├── docs/             the AI-TA instructor tutorial
├── examples/         templates to copy: a lab, a quiz, practice and a project brief
└── src/
    ├── labs/         your labs
    ├── quizzes/      your quizzes
    ├── practice/     ungraded practice
    └── projects/     project briefs
```

## Make your copy

**With AI-TA's GitHub app** (the usual way): in the AI-TA console, open *Course → Settings → GitHub*, fill in your course's organisation and a name prefix, and press **Create the instructor repository**. AI-TA makes `<prefix>-instructor` from this template, private, and gives your staff access through two teams it keeps in step with the course. **Create the starter repository** on the same page makes the students' starter from its sister template, [aita-starter-template](https://github.com/amrutur/aita-starter-template).

**By hand** (if your AI-TA service has no GitHub app):
1. Click **Use this template → Create a new repository**.
2. Owner: your course's GitHub organisation. Name: `<course>-instructor`. Choose **Private**.
3. Give your staff access in *Settings → Collaborators and teams*: co-instructors as *Admin*, TAs as *Write* (or *Read*, if they shouldn't change assignments).
4. Check that the organisation's *base permission* is *No permission*, so students can't see it.

Everyone on the staff clones this one repository and pushes to it. Use branches for drafts. To start next year's course from this one, make a copy (tick *Template repository* in its settings and give it to AI-TA under *Or make it from another template* in *Course → Settings → GitHub*), not a clone: a clone pushes back here.

## Set up your machine

The course has one environment, defined in the course's **starter** repository (`<prefix>-starter`), which every student copies. Build yours from it too, so you work in exactly what students have. Install Miniforge and Git, clone both repositories side by side, then (Miniforge Prompt on Windows, Terminal elsewhere):

```bash
cd <prefix>-starter
conda env create -f environment.yml
conda activate mycourse
python -m ipykernel install --user --name mycourse --display-name "My course"
cd ../<prefix>-instructor
jupyter lab
```

Add the course's packages to the starter's `environment.yml` and push; then `conda env update -f environment.yml --prune` in the starter brings your environment up to date. The AI-TA panel appears on the right in JupyterLab. Released notebooks ask for the kernel named in *Course → Settings → Python environment*; AI-TA put the same name in this README and in the starter when it made the repositories. If you made them by hand, use the kernel name from the console in place of the placeholder above.

## Write an assignment

1. Copy a template from `examples/` into `src/labs/` (or `quizzes/`, `practice/`). The file name becomes the assignment id, so name it for good: `lab01_imu.ipynb`.
2. Edit it. Questions start with `**Q1 (10 marks)**`; answers start with `##Ans`; the rubric is `##40% …`, `##60% …`; a cell with just `##End` ends an answer early; `##Hint1 …`, `##Hint2 …` in the answer give the tutor hints to offer, gentlest first. The templates show each part.
3. In the AI-TA panel: **Check**, **Preview as student**, then **Upload…**. *Review the lab* in the panel's assistant gives feedback on the whole notebook.
   - **JupyterLab:** the panel is on the right.
   - **VS Code:** install the AI-TA extension (download the `.vsix` from [aita-vscode releases](https://github.com/amrutur/aita-vscode/releases/latest), then *Extensions → … → Install from VSIX…*) and choose the AI-TA owl in the activity bar. Or run `import aita; aita.panel()` in a cell of the notebook.
   - **Colab:** `%pip install -U aita-client`, then `import aita; aita.panel()` in a cell.
4. Commit and push, so your staff have the source.

Projects have no notebook: copy `examples/project_template.md` into `src/projects/` and enter the brief and parts in the console.

The full guide is the AI-TA instructor tutorial, in [`docs/instructor_tutorial.md`](docs/instructor_tutorial.md) (the [latest version](https://github.com/amrutur/aita-course-template/blob/main/docs/instructor_tutorial.md) is in the template). The examples are updated as AI-TA changes; compare yours with the template's `examples/` when a new format feature appears.
