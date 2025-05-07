# 1. **Commit Message Template**

**Format:**
```
<JIRA-ISSUE-ID>: <short description>
```

- Always start with the Jira ticket key (`TQS-123`)  
- Short but clear description  
- Use present tense (like "Fix", "Add", "Update", not "Fixed", "Added")

**Example:**
```
TQS-123: Add login page UI
TQS-123: Fix API timeout bug
TQS-123: Update user profile picture logic
```

---

# 2. **Branch Naming Convention**

**Format:**
```
<type>/<JIRA-ISSUE-ID>-<short-description>
```

Where `<type>` can be:
- `feature/` -> New feature
- `bugfix/` -> Fixing a bug
- `hotfix/` -> Critical fix directly to main
- `chore/` -> Small task like updating configs, docs

- Always use lowercase and hyphens for readability.

**Example branches:**
```
feature/PROJ-123-login-page
bugfix/PROJ-124-api-timeout
chore/PROJ-126-update-dependencies
```
