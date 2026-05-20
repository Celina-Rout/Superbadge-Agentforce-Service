# Agentforce Service Superbadge — Reference Project

> Salesforce DX project containing the configuration and metadata for the **Agentforce Service Superbadge** (part of the *Agentblazer Innovator* trail on Trailhead).

[![Trailhead](https://img.shields.io/badge/Trailhead-Superbadge-00A1E0?logo=salesforce&logoColor=white)](https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-sbu)
[![Salesforce DX](https://img.shields.io/badge/Salesforce-DX-009EDB?logo=salesforce&logoColor=white)](https://developer.salesforce.com/tools/sfdxcli)

---

## 📖 About

This repository contains my completed SFDX project for the **Agentforce Service Superbadge**, where you customize a Service Agent for **Coral Cloud Resorts** to handle guest inquiries, manage bookings, and gracefully escalate to human agents when needed.

The superbadge validates hands-on skills in:

- Setting up the **Agentforce Data Library** (Einstein Data Library)
- Configuring a **Service Agent**
- Building and testing **custom agent actions**
- Adding and configuring **standard and custom topics / subagents**
- Setting up **routing and escalation flows** to transfer conversations to human agents

🔗 **Superbadge link:** <https://trailhead.salesforce.com/content/learn/superbadges/superbadge-agentforce-service-sbu>

---

## ⚠️ Disclaimer — Please Read Before Using

This repo is shared for **learning and reference purposes only**.

- ✅ Use it to **understand** the configuration, compare your approach, and unblock yourself when stuck.
- ❌ Do **not** blindly copy-deploy it into your Trailhead Playground and submit it as your own work.

Each Trailhead challenge org has unique IDs and validation logic. Even if a copy-paste passes initially, you'll miss the actual learning, which is the entire point of a superbadge. **Earn the badge honestly — your future self (and your interviewers) will thank you.**

---

## 🧰 Prerequisites

Before you start, make sure you have:

1. A **special Developer Edition org** for this superbadge — sign up via the link on the Trailhead superbadge page (a standard playground will **not** work).
2. **Salesforce CLI (`sf`)** installed → [Install guide](https://developer.salesforce.com/tools/sfdxcli)
3. **VS Code** with the **Salesforce Extension Pack**
4. **Git** installed locally
5. Completion of the recommended prerequisite modules listed on the superbadge page (Agentforce basics, Service Cloud essentials, Flow fundamentals).

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Celina-Rout/Superbadge-Agentforce-Service.git
cd <Superbadge-Agentforce-Service>
```

### 2. Authorize your Superbadge Developer Edition org

```bash
sf org login web --alias AgentforceSBOrg --set-default
```

### 3. Deploy the metadata to your org

```bash
sf project deploy start --target-org AgentforceSBOrg
```

### 4. Open the org

```bash
sf org open --target-org AgentforceSBOrg
```

---

## 🗂️ Project Structure

```
.
├── force-app/
│   └── main/
│       └── default/
│           ├── bots/                  # Agentforce Agent configuration
│           ├── genAiPlanners/         # Agent planner / topic definitions
│           ├── genAiFunctions/        # Custom agent actions
│           ├── flows/                 # Escalation & routing flows
│           ├── classes/               # Apex (if any custom actions)
│           ├── objects/               # Custom fields / objects used by the agent
│           └── permissionsets/        # Permissions for the agent user
├── config/
│   └── project-scratch-def.json
├── manifest/
│   └── package.xml
├── sfdx-project.json
└── README.md
```

---

## ✅ Challenges Covered

| # | Challenge | What it builds |
|---|-----------|----------------|
| 1 | **Set Up the Agent & Einstein Data Library** | Configure the Coral Cloud Experience Agent and seed the data library with knowledge content |
| 2 | **Create the Booking Management Topic** | Build a custom topic with instructions and actions for managing guest bookings |
| 3 | **Add Standard Topics** | Add and customize the General FAQ standard topic from the Asset Library |
| 4 | **Deploy Agent & Transfer Conversations** | Activate the agent and configure handoff to a human agent via routing/flows |

> Detailed exercise walkthroughs are available on the official Trailhead page — this repo only contains the resulting metadata.

---

## 💡 Tips That Helped Me

- **Use the exact naming** the challenge requirements specify (case, spacing, punctuation). Most failures come from mismatched names, not bad logic.
- **Don't modify pre-configured components** in the challenge org unless explicitly instructed.
- **Test the agent in the Conversation Preview** at every step — don't wait until the end.
- **Clear the agent session** when retesting after changes; cached responses can mislead you.
- If a challenge keeps failing, **read the validation error message carefully** — it usually tells you exactly which field, topic, or action is off.

---

## 🤝 Contributing

Found a cleaner approach or noticed something that's gone stale as Trailhead updates the challenge? PRs and issues are welcome.

---

## 📬 Connect

If this helped you earn your badge, drop a ⭐ on the repo — it keeps me motivated to share more.

- **Trailhead:** <https://www.salesforce.com/trailblazer/cr99>
- **LinkedIn:** <https://www.linkedin.com/in/celina-rout9999/>

---