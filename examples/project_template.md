# Project template

A project has no notebook. You create it in the console (*Course → Assignments → New project*) and paste in the pieces below. Each heading here matches a field of the form. Replace the example text with your own.

---

## Assignment id

```
project
```

Letters, digits, `_`, `.` and `-`. It can't be the same as a notebook assignment's id.

## Title

```
Final project: dead reckoning with a phone
```

## Brief

Paste this into *Brief*. It is markdown, and students see it at the top of the project page. The tutor reads it too, so say what is in scope.

```markdown
Estimate the path of a phone carried around a closed loop (for example a corridor or a courtyard), using only its accelerometer and gyroscope.

**What to do**
1. Record at least three walks round the same loop, starting and ending at the same marked spot. Note the loop's real length.
2. Estimate the step count and heading from the IMU, and dead-reckon the path.
3. Measure the closing error (the distance between the start and the estimated end) and explain where it comes from.
4. Improve one part of your pipeline (step detection, heading or bias handling) and show the effect on the closing error.

**What to hand in**
- A GitHub repository with your code, a `README.md` that says how to reproduce your results, and an `outputs/` folder with the figures and numbers in your write-up.
- A write-up as a PDF of at most 6 pages: method, results with figures, and a discussion of what works and what does not.

Hand in both on the project's page in Kriyadhya. The commit your branch points to when you submit is what gets marked; you can submit again until the due date.

**Using the tutor.** Ask about methods, errors, and how to judge your results. It will not write your code or your write-up.
```

## Parts it is marked on

The points are out of the project's total. *What you look for* is shown to students, and the AI review draft is written against it.

| Part | Points | What you look for |
|---|---|---|
| Data and method | 30 | At least three recordings of the same loop with the real length noted; a clear pipeline from raw IMU to path; choices (filters, thresholds) justified. |
| Code and results | 30 | The code runs from the README and produces the figures and numbers in `outputs/`; the closing error is measured for every walk. |
| Improvement | 20 | One change to the pipeline, motivated by the error analysis, with before and after closing errors on the same recordings. |
| Write-up | 20 | Method, results with figures, and an honest discussion of error sources and what does not work. At most 6 pages. |

## After the project opens

- **Dates and late work:** the project's *Settings* tab, as for labs.
- **Private repositories:** the server can read them only if the platform has a GitHub token for your course's organisation. Ask the platform administrator before telling students to use private repositories.
- **Marking:** *Draft AI reviews* writes draft comments per part for staff. Students never see the drafts, and the AI never gives marks. You enter the marks per part, then release them.
