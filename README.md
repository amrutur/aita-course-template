# AI-TA course template

A starting point for an instructor's repository on AI-TA. Make one private copy per course, named `<course>-instructor`. Your notebooks here hold solutions and rubrics, so **keep your copy private**.

```text
<course>-instructor/
├── environment.yml   the course's Python environment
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

Install Miniforge and Git, clone your copy, then (Miniforge Prompt on Windows, Terminal elsewhere):

```bash
conda env create -f environment.yml
conda activate mycourse
python -m ipykernel install --user --name mycourse --display-name "My course"
jupyter lab
```

The AI-TA panel appears on the right in JupyterLab. Released notebooks ask for the kernel named in *Course → Settings → Python environment*; AI-TA put the same name in this `environment.yml` when it made the repository. If you made it by hand, use the kernel name from the console in place of the placeholder above and in `environment.yml`.

## Write an assignment

1. Copy a template from `examples/` into `src/labs/` (or `quizzes/`, `practice/`). The file name becomes the assignment id, so name it for good: `lab01_imu.ipynb`.
2. Edit it. Questions start with `**Q1 (10 marks)**`; answers start with `##Ans`; the rubric is `##40% …`, `##60% …`; a cell with just `##End` ends an answer early. The templates show each part.
3. In the AI-TA panel: **Check**, **Preview as student**, then **Upload**.
4. Commit and push, so your staff have the source.

Projects have no notebook: copy `examples/project_template.md` into `src/projects/` and enter the brief and parts in the console.

The full guide is the AI-TA instructor tutorial, in [`docs/instructor_tutorial.md`](docs/instructor_tutorial.md) (the [latest version](https://github.com/amrutur/aita-course-template/blob/main/docs/instructor_tutorial.md) is in the template). The examples are updated as AI-TA changes; compare yours with the template's `examples/` when a new format feature appears.
