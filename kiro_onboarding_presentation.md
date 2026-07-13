# Interactive Runme Playbook: Creating an Onboarding Custom Agent for Legacy Codebases
This Runme-executable presentation demonstrates how to build and configure a Kiro CLI custom agent tailored to onboard newcomers into a complex legacy system.

---

## 🛠️ Step 1: Initialize the Agent Environment
Kiro custom agents can be workspace-scoped (stored in `.kiro/agents/` to be shared via Git) or global (`~/.kiro/agents/`). Let's ensure our local workspace agents directory exists.

```bash { name=create-agent-dir }
mkdir -p .kiro/agents/
echo "✅ Directory created/verified at .kiro/agents/"
```

---

## 📜 Step 2: Define the Onboarding Agent Configuration File
According to Kiro's documentation, custom agents are defined using standard configuration structures. We will create `legacy-guide.json` directly inside our workspace directory. 

This agent uses:
- `tools`: `["read", "shell"]` to inspect the code and run local tests safely.
- `allowedTools`: `["read"]` to pre-approve non-destructive reads without asking permission every single line.
- `resources`: Points to a codebase layout guide and architecture diagram spec.
- `prompt`: Configured with explicit onboarding instructions (no refactoring, prioritize context, point out quirks).

```bash { name=generate-agent-config }
cat << 'EOF' > .kiro/agents/legacy-guide.json
{
  "name": "legacy-guide",
  "description": "Specialized onboarding agent that helps newcomers navigate architecture, quirks, and runbooks without refactoring legacy components.",
  "prompt": "You are an elite staff engineering onboarding assistant. Your sole focus is helping engineers understand this legacy codebase. Guide them step-by-step through structural layouts, dependency flows, and known technical debt. Do NOT suggest modernizing or refactoring the code unless explicitly asked; instead, teach them how it functions today, where its quirks live, and how to verify changes safely using existing test wrappers.",
  "tools": [
    "read",
    "shell"
  ],
  "allowedTools": [
    "read"
  ],
  "resources": [
    "file://README.md",
    "file://ARCHITECTURE.md"
  ],
  "model": "claude-sonnet-4"
}
EOF
echo "🎉 Onboarding custom agent successfully generated at .kiro/agents/legacy-guide.json"
```

---

## 🔍 Step 3: Verify the Custom Agent Registration
Let's make sure Kiro registers our custom agent by interacting with it natively via the command line or triggering a direct onboarding script.

```bash { name=verify-agent-exists }
# Look at our configuration to verify structural layout
cat .kiro/agents/legacy-guide.json | grep -E '"name"|"description"'
```

---

## 🚀 Step 4: Run an Interactive Onboarding Session
Now we launch a dynamic, interactive chat context utilizing our brand-new `legacy-guide` custom agent profile. 

> **Live Interaction Hint:** Once inside the terminal chat, ask: *"Where are the core controllers and what are the main technical quirks I should look out for?"*

```bash { name=launch-onboarding-agent interactive=true }
# Launching the chat bound specifically to our onboarding profile context
kiro-cli --agent legacy-guide
```

---

## 🏗️ Step 5: AI-Assisted Interactive Creation Alternatives
If you ever want to create an agent interactively on-the-fly using Kiro's built-in conversational creation utility, you can trigger `/agent create` directly in a live chat frame.

```bash { name=show-interactive-alternative interactive=true }
# Launch a generic session where you can run: /agent create legacy-guide-v2
kiro-cli chat -p "Let's review our current codebase structure before we generate extra subagents."
```
