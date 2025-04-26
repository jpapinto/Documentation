**Yessss, let's gooo! 🚀🔥**  
I'll give you a **full clean setup** you can just copy-paste for your project.

---

# 📋 1. **Commit Message Template**

**Format:**
```
<JIRA-ISSUE-ID>: <short description>
```

✅ Always start with the Jira ticket key (`PROJ-123`)  
✅ Short but clear description  
✅ Use present tense (like "Fix", "Add", "Update", not "Fixed", "Added")

**Example:**
```
PROJ-123: Add login page UI
PROJ-124: Fix API timeout bug
PROJ-125: Update user profile picture logic
```

---

# 🌿 2. **Branch Naming Convention**

**Format:**
```
<type>/<JIRA-ISSUE-ID>-<short-description>
```

Where `<type>` can be:
- `feature/` → New feature
- `bugfix/` → Fixing a bug
- `hotfix/` → Critical fix directly to main
- `chore/` → Small task like updating configs, docs

✅ Always use lowercase and hyphens for readability.

**Example branches:**
```
feature/PROJ-123-login-page
bugfix/PROJ-124-api-timeout
chore/PROJ-126-update-dependencies
```

---

# 🛠️ 3. **Pull Request (PR) Template**

You can create a PR template that GitHub **automatically adds** when someone opens a pull request.

### How to set it up:
1. In your repo, create a folder: `.github/`
2. Inside it, create a file: `PULL_REQUEST_TEMPLATE.md`
3. Paste this inside:

```markdown
# 🚀 Pull Request

## Jira Issue
- [ ] This PR is linked to a Jira issue: `PROJ-XXX`

## Description
<!-- A short summary of what was done -->

## Changes
- 

## Screenshots (if UI change)
<!-- Insert screenshots or gifs -->

## Checklist
- [ ] Branch name follows convention (`feature/PROJ-XXX-description`)
- [ ] Commit message follows convention (`PROJ-XXX: short description`)
- [ ] Code builds and passes lint
- [ ] Jira ticket moved to correct status

---
```

✅ This will **nudge everyone** to always link their work properly and stay super clean.

---

# ✨ Extra Bonus: **(Optional) Git Hooks**

If you want to be *hardcore*, you can add a pre-commit hook to **force** commit messages to have a Jira ID.  
(If you want, I can show you that too.)

---

# 🎯 Quick Visual Summary

| Thing | Format | Example |
|:---|:---|:---|
| **Commit Message** | `<JIRA-ID>: <description>` | `PROJ-123: Fix login bug` |
| **Branch Name** | `<type>/<JIRA-ID>-<description>` | `feature/PROJ-123-login-page` |
| **Pull Request** | PR template linking Jira | |

---

**✅ With all this setup, your repo will look *super pro*, super clean, and Jira will stay updated automatically!**

---

Would you also want me to give you a **sample Automation Rule** you can set in Jira to auto-move tickets when a PR is merged? (only takes like 1 min) 🚀  
(It's super satisfying when it works lol)