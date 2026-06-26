# Lab: Building Reliable Operations with Git and Documentation

**Module 3 · Version Control, Documentation, and Cloud Reliability**
**Estimated Time:** 60–90 minutes
**Format:** Individual or pair work

---

## Scenario

You are a Site Reliability Engineer (SRE) supporting a small company's web infrastructure. A recent Apache configuration change was deployed without version control or documentation. Your task is to establish reliable engineering practices by building out a proper Git repository, documenting the change, and using AI assistance — with human review.

---

## Learning Objectives

By the end of this lab you will be able to:

- Initialize a Git repository and follow a feature branch workflow
- Write clear, descriptive commit messages
- Use AI to draft a pull request summary and evaluate its accuracy
- Author a professional `README.md` and `runbook.md`
- Identify human verification steps for AI-generated content

---

## Prerequisites

- Git installed (`git --version`)
- A terminal / shell (Linux, macOS, or WSL on Windows)
- Access to an AI assistant (Claude, ChatGPT, Copilot, or equivalent)
- A text editor

---

## Part 1 — Initialize the Repository

### 1.1 Create the project directory

```bash
mkdir sre-lab
cd sre-lab
git init
```

**Expected output:**

```
Initialized empty Git repository in /path/to/sre-lab/.git/
```

### 1.2 Create the initial files

Create three files — leave them empty for now. You will add content in later steps.

```bash
touch README.md
touch runbook.md
touch apache.conf
```

### 1.3 Add initial Apache configuration

Open `apache.conf` and add the following content:

```apache
# Apache HTTPD Configuration
ServerName localhost
Timeout 30
MaxKeepAliveRequests 100
KeepAliveTimeout 5
```

### 1.4 Stage and commit

```bash
git add .
git commit -m "Initial repository setup"
```

**Expected output:**

```
[main (root-commit) abc1234] Initial repository setup
 3 files changed, 4 insertions(+)
```

> **Checkpoint:** Run `git log --oneline`. You should see one commit.

---

## Part 2 — Feature Branch Workflow

### 2.1 Create a feature branch

Never commit changes directly to `main`. Create a dedicated branch for this configuration change.

```bash
git checkout -b feature/apache-timeout
```

**Expected output:**

```
Switched to a new branch 'feature/apache-timeout'
```

### 2.2 Modify the Apache configuration

Open `apache.conf` and change the `Timeout` value from `30` to `60`:

```apache
# Apache HTTPD Configuration
ServerName localhost
Timeout 60
MaxKeepAliveRequests 100
KeepAliveTimeout 5
```

**Why this change?** The upstream API this server depends on has been experiencing latency spikes of 45–55 seconds. The 30-second timeout is causing premature connection failures.

### 2.3 Commit with a descriptive message

```bash
git add apache.conf
git commit -m "Increase Apache timeout from 30s to 60s for upstream API latency"
```

> **Self-check:** Is your commit message descriptive enough that a teammate could understand it without reading the diff?

### 2.4 View your branch history

```bash
git log --oneline --all --graph
```

You should see your feature branch alongside `main`.

---

## Part 3 — AI-Assisted Pull Request Summary

### 3.1 Prompt the AI

Use your AI assistant of choice. Submit the following prompt:

> *"I'm opening a pull request for an Apache configuration change. The change increases the Timeout value from 30 seconds to 60 seconds. The reason is that our upstream API is experiencing latency spikes of 45–55 seconds, causing premature connection failures. Please generate a short pull request summary suitable for a code reviewer."*

### 3.2 Evaluate the AI output

Read the AI-generated summary carefully. Answer the following questions in writing (notes or a comment in your files):

| Question | Your Assessment |
|---|---|
| Is the summary factually accurate? | |
| Does it correctly state the old and new values? | |
| Does it explain the *reason* for the change? | |
| Is anything important missing? | |
| Does it mention any risk or testing steps? | |
| Would you approve a PR based on this summary alone? | |

### 3.3 Revise if needed

If the AI summary is missing the reason for the change, or omits the before/after values, rewrite it yourself. A good PR summary should include:

- What changed
- Why it was changed
- Any risks or rollback considerations

---

## Part 4 — Author the README

Open `README.md` and write documentation for this repository. Use the following structure as your guide — but write the content in your own words based on the scenario.

```markdown
# sre-lab

## Purpose

<!-- What is this repository for? What problem does it solve? -->

## Files

<!-- List and briefly describe each file in the repository -->

| File | Description |
|---|---|
| `apache.conf` | ... |
| `runbook.md` | ... |

## How to Deploy

<!-- Step-by-step: how does someone apply this configuration to a server? -->

## Troubleshooting

<!-- What common issues might someone encounter, and how do they resolve them? -->
```

> **Quality bar:** Could a new team member — who knows nothing about this project — use your README to understand the repository and deploy a change? If not, add more detail.

---

## Part 5 — Author the Runbook

Open `runbook.md` and write a runbook for restarting the Apache web server and verifying it is healthy. Use the following structure:

```markdown
# Runbook: Restart Apache HTTPD

## Purpose

<!-- What problem does this runbook address? When should an engineer use it? -->

## Prerequisites

<!-- What access or tools does the engineer need? -->

## Steps

### 1. Check current service status

```bash
systemctl status httpd
```

<!-- What does a healthy status look like? What does a problem look like? -->

### 2. Restart the service

```bash
sudo systemctl restart httpd
```

<!-- What should you see after a successful restart? -->

### 3. Verify the service is responding

```bash
curl -I localhost
```

<!-- What HTTP status code indicates success? -->

### 4. Check for errors in the logs

```bash
sudo tail -50 /var/log/httpd/error_log
```

<!-- What should you look for? What error patterns are concerning? -->

## Escalation

<!-- When should this engineer stop and escalate? Who do they contact? -->

## Related Resources

<!-- Links to architecture docs, related runbooks, or monitoring dashboards -->
```

---

## Part 6 — Final Commit

Once your `README.md` and `runbook.md` are complete, commit them.

```bash
git add README.md runbook.md
git commit -m "Add README and Apache restart runbook"
```

Then view the full log of your work:

```bash
git log --oneline
```

You should see at least two commits on your feature branch.

---

## Deliverables

Submit the following directory structure:

```
sre-lab/
├── README.md
├── runbook.md
└── apache.conf
```

Your submission will be evaluated on:

- [ ] Git history shows at least 2 commits with meaningful messages
- [ ] Feature branch was used (not direct commits to `main`)
- [ ] AI PR summary was evaluated and corrected if needed
- [ ] `README.md` covers all five sections
- [ ] `runbook.md` is accurate, complete, and followable by a new engineer
- [ ] All commands in the runbook are tested and correct

---

## Reflection Questions

Answer these individually or discuss as a group:

1. What would have happened if this Apache timeout change had been deployed without any of the practices you just used?
2. Where in the AI-generated PR summary did you find inaccuracies or gaps? What does that tell you about relying on AI for operational documentation?
3. If this server was in production and restarting it caused a 5-second outage, what does that tell you about the architecture?

---

*Instructor reference: See `lab_module3_example.md` for completed examples of all deliverables.*
