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

1. Click **Use this template → Create a new repository**.
2. Owner: your course's GitHub organisation (or your own account). Name: `<course>-instructor`. Choose **Private**.
3. Give your staff access in *Settings → Collaborators and teams*: co-instructors as *Admin*, TAs as *Write* (or *Read*, if they shouldn't change assignments). If your organisation has a staff team, add the team instead of each person.
4. If the repository is in an organisation that students belong to, check that the organisation's *base permission* is *No permission*, so students can't see it.

Everyone on the staff works in this one repository. Use branches for drafts.

## Set up your machine

Install Miniforge and Git, clone your copy, then (Miniforge Prompt on Windows, Terminal elsewhere):

```bash
conda env create -f environment.yml
conda activate mycourse
python -m ipykernel install --user --name mycourse --display-name "Python (mycourse)"
jupyter lab
```

The AI-TA panel appears on the right in JupyterLab. Put the same `environment.yml` in the console under *Course → Settings → Python environment*, so released notebooks use the course kernel.

## Write an assignment

1. Copy a template from `examples/` into `src/labs/` (or `quizzes/`, `practice/`). The file name becomes the assignment id, so name it for good: `lab01_imu.ipynb`.
2. Edit it. Questions start with `**Q1 (10 marks)**`; answers start with `##Ans`; the rubric is `##40% …`, `##60% …`; a cell with just `##End` ends an answer early. The templates show each part.
3. In the AI-TA panel: **Check**, **Preview as student**, then **Upload**.
4. Commit and push, so your staff have the source.

Projects have no notebook: copy `examples/project_template.md` into `src/projects/` and enter the brief and parts in the console.

The full guide is the AI-TA instructor tutorial. The examples are updated as AI-TA changes; compare yours with the template's `examples/` when a new format feature appears.
