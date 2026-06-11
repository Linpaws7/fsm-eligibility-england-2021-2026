# Upload instructions

Recommended repository name:

```text
FSM-Eligibility-Analysis
```

## GitHub website method

1. Go to GitHub and click **New repository**.
2. Repository name: `FSM-Eligibility-Analysis`.
3. Visibility: Public.
4. Do **not** tick "Add a README" because this folder already includes one.
5. Create repository.
6. Click **uploading an existing file**.
7. Drag all files and folders from this unzipped package into GitHub.
8. Commit message: `Initial release: FSM eligibility analysis`.
9. Click **Commit changes**.

## Git command-line method

Run these commands inside the unzipped folder:

```bash
git init
git add .
git commit -m "Initial release: FSM eligibility analysis"
git branch -M main
git remote add origin https://github.com/Linpaws7/FSM-Eligibility-Analysis.git
git push -u origin main
```
