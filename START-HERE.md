# Git in Practice | Batch 4 starter

This ZIP contains the two starter files for the Parcel Status lab. It has no
Git history, remote, or ignore rules. Extract the ZIP first. Use Git Bash on
Windows, or Terminal on macOS/Linux. Open a terminal in the extracted folder
that contains this guide.

## 1. Make your first commit

```sh
git --version
cd parcel-status-lab
git init -b main
git config user.name "Your Name"
git config user.email "learner@example.invalid"
git status --short
git add README.md service.conf
git diff --staged
git commit -m "Add parcel service baseline"
git log --oneline
git status --short
```

Use your own name. For a public hosted practice repo, use your host's no-reply
address if you want to keep your email private. After the first status check,
expect two untracked files. The final status check should print nothing.

## 2. Follow the handbook

- **Handbook pages 2–3:** The practice folder and two starter files are already
  present, so skip the steps that create them. Initialize Git and make the
  first commit yourself.
- **Pages 4–5 / Assignment 01:** Explain the project goal and local setup in
  README.md, then create a .gitignore rule for *.log. Keep the two changes in
  separate commits as shown. This gives you three focused commits total.
- **Pages 6–8 / Assignment 02:** Edit the same release-check line on main and
  on your feature branch to practise resolving a real merge conflict.
- **Pages 11–12 / Assignment 03:** Run the capstone commands from this ZIP's
  extracted parent folder, outside parcel-status-lab. The included
  git-capstone folder is intentionally empty so you build its entire history
  yourself. Do not reuse the week lab for this exercise.

Use the submission checklist on handbook page 13 and follow Classroom for
the official deadlines and grading. This is a local simulation; no cloud
account or live service is required.

DevOps with Suresh | Learn. Practice. Build. Automate.
