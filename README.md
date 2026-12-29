# Kriyadhya course template

A starting point for an instructor's repository on Kriyadhya. Make one private copy per course, named `<course>-instructor`. Your notebooks here hold solutions and rubrics, so **keep your copy private**.

```text
<course>-instructor/
├── environment.yml   the course environment: add the course's packages here
├── docs/             the Kriyadhya instructor tutorial
├── examples/         templates to copy: a lab, a quiz, practice and a project brief
└── src/
    ├── labs/         your labs
    ├── quizzes/      your quizzes
    ├── practice/     ungraded practice
    └── projects/     project briefs
```

## Make your copy

**With Kriyadhya's GitHub app** (the usual way): in the Kriyadhya console, open *Course → Configure → GitHub*, fill in your course's organisation and a name prefix, and press **Create the instructor repository**. Kriyadhya makes `<prefix>-instructor` from this template, private, and gives your staff access through two teams it keeps in step with the course. **Create the starter repository** on the same page makes the students' starter from its sister template, [aita-starter-template](https://github.com/amrutur/aita-starter-template).

**By hand** (if your Kriyadhya service has no GitHub app):
1. Click **Use this template → Create a new repository**.
2. Owner: your course's GitHub organisation. Name: `<course>-instructor`. Choose **Private**.
3. Give your staff access in *Settings → Collaborators and teams*: co-instructors as *Admin*, TAs as *Write* (or *Read*, if they shouldn't change assignments).
4. Check that the organisation's *base permission* is *No permission*, so students can't see it.

Everyone on the staff clones this one repository and pushes to it. Use branches for drafts. To start next year's course from this one, make a copy (tick *Template repository* in its settings and give it to Kriyadhya under *Or make it from another template* in *Course → Configure → GitHub*), not a clone: a clone pushes back here.

## Set up your machine

The course has one environment, defined in `environment.yml` here. You and your TAs build from it; Kriyadhya copies it to the course's starter and to every student's repository, so students work in exactly what you have. **Install the tools (once).** You need **Git** and **Miniforge** (which provides `conda`; Anaconda and Miniconda often fail to build this environment):
- **Windows:** download `Miniforge3-Windows-x86_64.exe` from https://conda-forge.org/download/ and run it. Use **Miniforge Prompt** from the Start menu for every command below. Install Git from https://git-scm.com.
- **macOS:** run `xcode-select --install` in Terminal (this provides Git). Download the Miniforge installer from https://conda-forge.org/download/ (**arm64** for Apple silicon, M1 and later; **x86_64** for Intel), run it with `bash Miniforge3-*.sh`, and reopen Terminal.
- **Linux:** install Git with your package manager, then download and run `Miniforge3-Linux-x86_64.sh` with `bash`, and reopen the terminal.

**Check that you are using Miniforge.** Open a new terminal (Miniforge Prompt on Windows) and run `conda info`. *base environment* should be a `miniforge3` folder, and on an Apple-silicon Mac *platform* should be `osx-arm64`. If you already have Anaconda or Miniconda, Miniforge can sit beside it: just make sure `conda info` shows Miniforge's. Run the course's commands with no environment active (`conda deactivate` until no `(name)` shows at the start of the prompt).

Then clone this repository and, in Miniforge Prompt on Windows or Terminal elsewhere:

```bash
cd <prefix>-instructor
conda env create -f environment.yml
conda activate mycourse
python -m ipykernel install --user --name mycourse --display-name "My course"
jupyter lab
```

To add a package: add it to `environment.yml`, run `conda env update -f environment.yml --prune`, check your notebooks still run, then commit and push. Kriyadhya copies the file to the starter and the students' repositories (*Course → Configure → GitHub → 5. Course environment* shows when, and **Send environment.yml now** does it by hand); tell students in an announcement to `git pull` and run the same `conda env update`. Keep the file to packages from conda-forge and PyPI: the starter installs the students' own package itself.

The Kriyadhya panel appears on the right in JupyterLab. Released notebooks ask for the kernel named in *Course → Configure → Python environment*; Kriyadhya put the same name in this README and in `environment.yml` when it made the repository. If you made it by hand, use the kernel name from the console in place of the placeholder above, in both.

**If `conda env create` fails:**
- `Found conflicts! Looking for incompatible packages` or `UnsatisfiableError`: the `conda` you are running is not Miniforge's, usually an older Anaconda or Miniconda. Run `conda info` and check two lines: *base environment* should be a `miniforge3` folder, and *platform* should be `osx-arm64` on an Apple-silicon Mac (M1 and later; `osx-64` there means an Intel conda running under Rosetta). If either is wrong, install Miniforge (see above), open a new terminal, and create the environment again. Your other conda can stay; the new terminal uses Miniforge.
- `CondaValueError: prefix already exists`: the `mycourse` environment is already there, perhaps from an earlier attempt that stopped halfway. Bring it up to date instead: `conda env update -f environment.yml --prune`. To start from scratch, remove it first: `conda env remove -n mycourse`.

## Write an assignment

1. Copy a template from `examples/` into `src/labs/` (or `quizzes/`, `practice/`). The file name becomes the assignment id, so name it for good: `lab01_imu.ipynb`.
2. Edit it. Questions start with `**Q1 (10 marks)**`; answers start with `##Ans`; the rubric is `##40% …`, `##60% …`; a cell with just `##End` ends an answer early; `##Hint1 …`, `##Hint2 …` in the answer give the tutor hints to offer, gentlest first. The templates show each part.
3. In the Kriyadhya panel: **Check**, **Preview as student**, then **Upload…**. *Review the lab* in the panel's assistant gives feedback on the whole notebook.
   - **JupyterLab:** the panel is on the right.
   - **VS Code:** install the **Kriyadhya** extension from the Extensions view (publisher *kriyadhya*) and choose the Kriyadhya owl in the activity bar. Or run `import aita; aita.panel()` in a cell of the notebook.
   - **Colab:** `%pip install -U aita-client`, then `import aita; aita.panel()` in a cell.
4. Commit and push, so your staff have the source.

Projects have no notebook: copy `examples/project_template.md` into `src/projects/` and enter the brief and parts in the console.

The full guide is the Kriyadhya instructor tutorial, in [`docs/instructor_tutorial.md`](docs/instructor_tutorial.md) (the [latest version](https://github.com/amrutur/aita-course-template/blob/main/docs/instructor_tutorial.md) is in the template). The examples are updated as Kriyadhya changes; compare yours with the template's `examples/` when a new format feature appears.
