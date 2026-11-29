# ASTRA AI
# Developer Contribution & Git Workflow Rules

**Project:** ASTRA AI  
**Document:** Developer Contribution Guidelines  
**Team Size:** 3 Developers  
**Version:** 1.0

---

## 1. Welcome to ASTRA AI Development Team

Welcome to the ASTRA AI development team!

All developers must follow the same Git workflow to maintain clean, organized, and production-ready code.

### Our Git Branch Structure

```text
main
  |
  └── development
         |
         ├── dev/gobinda
         ├── dev/developer-2
         └── dev/developer-3
```

### Branch Responsibilities

| Branch | Purpose |
|---|---|
| `main` | Production-ready code |
| `development` | Integrated development code |
| `dev/gobinda` | Developer 1 |
| `dev/developer-2` | Developer 2 |
| `dev/developer-3` | Developer 3 |

**IMPORTANT:** Developers must NEVER push code directly into `main` or `development`.

All changes must go through Pull Requests.

---

## 2. Prerequisites

Before starting, install:

- Git
- VS Code
- Node.js (if required by the project)
- GitHub account

Verify Git installation:

```bash
git --version
```

Configure your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@gmail.com"
```

---

## 3. Step 1: Clone the Repository

Every developer must clone the company repository.

```bash
git clone https://github.com/GOBINDA-GAGAN/BankManagementSystem-CORE_JAVA.git

```

Navigate into the project:

```bash
cd astra-ai
```

Check available branches:

```bash
git branch -a
```

---

## 4. Step 2: Create Your Personal Development Branch

First, switch to the development branch:

```bash
git checkout development
```

Get the latest code:

```bash
git pull origin development
```

Create your personal branch.

Developer 1:

```bash
git checkout -b dev/gobinda
```

Developer 2:

```bash
git checkout -b dev/developer-2
```

Developer 3:

```bash
git checkout -b dev/developer-3
```

Push your branch to GitHub:

```bash
git push -u origin YOUR_BRANCH_NAME
```

**Rule:** Every developer must work on their own branch.

Never work directly on `main` or `development`.

---

## 5. Step 3: Daily Development Workflow

Before starting your daily work:

```bash
git checkout development
git pull origin development
```

Switch back to your personal branch:

```bash
git checkout dev/gobinda
```

Integrate the latest development changes into your branch:

```bash
git merge development
```

Resolve any conflicts if necessary.

Now start coding.

---

## 6. Step 4: Save Your Changes

Check modified files:

```bash
git status
```

Review your changes:

```bash
git diff
```

Stage your changes:

```bash
git add .
```

Commit your changes:

```bash
git commit -m "feat: add user authentication"
```

### Commit Message Convention

| Prefix | Purpose | Example |
|---|---|---|
| `feat:` | New feature | `feat: add login API` |
| `fix:` | Bug fix | `fix: resolve login error` |
| `docs:` | Documentation | `docs: update README` |
| `refactor:` | Code improvement | `refactor: improve auth service` |
| `style:` | Formatting changes | `style: update navbar` |
| `test:` | Add or update tests | `test: add auth tests` |
| `chore:` | Maintenance | `chore: update dependencies` |

Keep commit messages short and meaningful.

---

## 7. Step 5: Push Your Code to GitHub

Push only to your personal branch.

```bash
git push origin dev/gobinda
```

For other developers:

```bash
git push origin dev/developer-2
```

```bash
git push origin dev/developer-3
```

**Never use:**

```bash
git push origin main
```

Do not push directly to `development` either.

---

## 8. Step 6: Create a Pull Request (PR)

After pushing your code:

1. Open the ASTRA AI GitHub repository.
2. Click the Pull Requests tab.
3. Click New Pull Request.
4. Select the following branches:

```text
BASE: development

COMPARE: dev/gobinda
```

5. Click Create Pull Request.
6. Add a meaningful title and description.
7. Submit the Pull Request.

### Pull Request Naming Convention

```text
[FEATURE] Add User Authentication

[BUGFIX] Fix Login API Error

[REFACTOR] Improve Backend Architecture

[DOCS] Update API Documentation
```

### Pull Request Description Template

```markdown
## What does this PR do?

Briefly explain your changes.

## Changes Made

- Added new functionality.
- Updated existing code.
- Fixed identified bugs.

## Testing

- [ ] Tested locally
- [ ] No compilation errors
- [ ] Existing functionality works

## Checklist

- [ ] Code follows project conventions.
- [ ] No unnecessary files included.
- [ ] No secrets or API keys committed.
- [ ] Changes are committed to my developer branch.
- [ ] Ready for code review.
```

---

## 9. Step 7: Code Review and Approval

After creating a Pull Request:

1. Notify the team lead.
2. The assigned reviewer checks the code.
3. Reviewer can approve or request changes.
4. Developer fixes requested changes.
5. Developer pushes the updates to the same branch.
6. Reviewer approves the Pull Request.
7. Authorized team member merges it into `development`.

**Minimum requirement:** One approval before merging.

---

## 10. Step 8: Final Production Merge

Once all features are integrated and tested in `development`:

Create another Pull Request:

```text
BASE: main

COMPARE: development
```

The team lead reviews and approves the release.

Only the authorized team lead should merge into `main`.

---

## 11. Important Git Rules

| No. | Rule |
|---|---|
| 1 | Never push directly to `main`. |
| 2 | Never push directly to `development`. |
| 3 | Always work on your personal branch. |
| 4 | Pull the latest development code before starting work. |
| 5 | Write meaningful commit messages. |
| 6 | Create a Pull Request for every completed task. |
| 7 | Never merge your own PR without approval. |
| 8 | Never commit passwords, API keys or secrets. |
| 9 | Resolve merge conflicts carefully. |
| 10 | Test your code before creating a PR. |

---

## 12. Quick Daily Git Command Reference

```bash
# 1. Get latest development code
git checkout development
git pull origin development

# 2. Switch to your branch
git checkout dev/gobinda

# 3. Integrate latest changes
git merge development

# 4. Write code

# 5. Check changes
git status

# 6. Stage changes
git add .

# 7. Commit
git commit -m "feat: add new feature"el\/

# 8. Push to your branch
git push origin dev/gobinda

# 9. Create Pull Request on GitHub
# dev/gobinda -> development
```

---

## 13. Our Development Philosophy

We follow a simple engineering principle:

**Write Clean Code. Review Every Change. Test Before Merging. Protect Production.**

Every developer is responsible for maintaining code quality and following the company's Git workflow.

**ASTRA AI Engineering Team**  
*Build Together. Review Together. Ship Together.*