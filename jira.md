https://github.com/TQS-2024-2025/Documentation.gitGood question — let’s make it super simple:

---

### 🚦 What is a **Status** in Jira?

A **status** represents **where** a task (issue) is in its journey through the workflow.

✅ It's like the **current state** of your work.  
✅ It answers: "**What’s happening with this ticket right now?**"

---

### 📚 Example:

| Jira Issue | Status | Meaning |
|:---|:---|:---|
| "Fix login bug" | **To Do** | Work hasn’t started yet |
| "Build new dashboard" | **In Progress** | Someone is actively working on it |
| "Update user guide" | **In Review** | Code is done, now waiting for review |
| "Deploy app v2" | **Done** | Finished and deployed |

---

### 🛠️ Common Default Statuses
- **To Do** → Not started yet
- **In Progress** → Actively being worked on
- **In Review** → Under code review
- **Blocked** → Can't move forward (waiting for something)
- **Done** → Work completed

(*Your project admin can customize these, so you might see others too!*)

---

### 🎯 How Status Fits Into The Big Picture:
Every Jira project has a **Workflow**.  
Statuses are the **steps inside the workflow**.

**Workflow example:**

```
To Do → In Progress → In Review → Done
```

When you move a ticket on a Jira board (drag it across columns), you’re really **changing its status**.

---

### ⚡ Quick Tip:
When you **connect GitHub to Jira**, you can **automate status changes** too!
Like:
- Create a branch → Move issue to **In Progress** automatically
- Merge a PR → Move issue to **Done**

It makes things super smooth!

---

Would you like me to show you a little *visual* of a typical Jira workflow with statuses? 🎨  
It’s really easy to understand with a tiny diagram! 🚀