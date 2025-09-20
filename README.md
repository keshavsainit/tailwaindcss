# Git and GitHub Assignment

## Q1. Explain what version control is and its importance in software development
Version control is a system that helps developers track and manage changes to code over time.

**Importance:**
- Keeps history of changes.
- Allows teamwork without overwriting each other’s code.
- Makes it easy to rollback mistakes.
- Supports branching for new features and merging later.

---

## Q2. Explain the Git Workflow, including the staging area, working directory, and repository
Git workflow follows three areas:

1. **Working Directory** – Where you make changes.
2. **Staging Area** – Files are added here using `git add` before committing.
3. **Repository** – Permanent storage of commits (`git commit`).

**Commands Example:**
```bash
git init
git status
git add filename
git commit -m "First commit"
git push origin main
```

---

## Q3. Explain what .gitignore is and why it’s important in version control
`.gitignore` is used to tell Git which files/folders should not be tracked.

**Example of .gitignore file:**
```
node_modules/
.env
*.log
```

**Why important?**
- Prevents unnecessary large files.
- Keeps sensitive info safe.

---

## Q4. Briefly explain what GitHub is and how it facilitates collaboration and version control. Also name some alternatives to GitHub.
- **GitHub** is a cloud service for hosting Git repositories.
- Provides collaboration tools like pull requests, issues, project boards.
- Enables CI/CD pipelines.

**Alternatives:** GitLab, Bitbucket, SourceForge, AWS CodeCommit.

---

## Q5. Describe the process of contributing to any open-source project on GitHub in a step-by-step manner.
**Steps with commands:**
1. Fork the repository – Copy project on your account.
2. Clone it locally:
   ```bash
   git clone https://github.com/your-username/project.git
   cd project
   ```
3. Create a new branch:
   ```bash
   git checkout -b feature-branch
   ```
4. Make changes and test.
5. Stage & commit changes:
   ```bash
   git add .
   git commit -m "Added new feature"
   ```
6. Push branch:
   ```bash
   git push origin feature-branch
   ```
7. Open Pull Request on GitHub.

---

## Q6. Deploy Tailwind projects named Youtube, Slack, and Gmail clones on GitHub pages and share the deployed link of those three.
**Steps to deploy:**
1. Create a new GitHub repo (`youtube-clone`).
2. Upload project files (`index.html`, `tailwind.css`).
3. Push code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/username/youtube-clone.git
   git push -u origin main
   ```
4. Enable GitHub Pages:
   - Go to **Settings → Pages**
   - Select branch `main` and `/root`
   - Save → GitHub generates live link

**Expected Output URLs (example):**
- YouTube Clone: `https://username.github.io/youtube-clone/`
- Slack Clone: `https://username.github.io/slack-clone/`
- Gmail Clone: `https://username.github.io/gmail-clone/`
