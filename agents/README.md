# GitHub Copilot Multi-Agent Setup: EKS + Istio Pipeline

## Overview

A parent-child agent architecture for GitHub Copilot that automates EKS cluster
provisioning, Istio deployment, and validation testing. Works with any Git host
(Bitbucket, GitHub, GitLab) — agents run locally in VS Code.

## Architecture

```
Infra Orchestrator (parent)
│   Checks prerequisites, gates each phase
│
├── Step 1: EKS Cluster Creator
│   AWS login → cd pre-pave/ → edit main.tf version
│   → create stack.auto.tfvars → tfl configure → tfl init → tfl apply
│   → fix errors & retry
│
├── Step 2: Istio Deployer
│   Cluster info from Step 1 → install Istio → configure NLB
│   → enable mTLS → set up gateway
│
└── Step 3: Feature Tester
│   All info from Steps 1+2 → cluster health → Istio checks
│   → connectivity tests → report PASS/FAIL
│   → hand back to fix if failures found
```

## Setup

### 1. Copy to your repo

```bash
cp -r .github/ <your-bitbucket-repo>/.github/
```

### 2. Fill in the placeholders

Edit `.github/copilot-instructions.md` and replace:

| Placeholder | Replace With |
|---|---|
| `<REPLACE_WITH_YOUR_AWS_LOGIN_COMMAND>` | Your actual AWS login command |
| `<REPLACE_WITH_AWS_REGION>` | e.g., `ap-south-1` |
| `<REPLACE_WITH_ACCOUNT_ID>` | Your AWS account ID |
| `<REPLACE_WITH_TF_VERSION>` | e.g., `>= 1.5.0` |

### 3. Open in VS Code

1. Open your repo in VS Code
2. Open Copilot Chat (`Ctrl+Alt+I`)
3. Select **Infra Orchestrator** from the agents dropdown
4. Follow the guided workflow

## File Structure

```
.github/
├── copilot-instructions.md              # Shared context — AWS creds, tfl config, repo layout
└── agents/
    ├── infra-orchestrator.agent.md      # Parent — coordinates the 3 phases
    ├── eks-cluster-creator.agent.md     # Step 1 — EKS via tfl in pre-pave/
    ├── istio-deployer.agent.md          # Step 2 — Istio mesh deployment
    └── feature-tester.agent.md          # Step 3 — Validation tests
```

## Alternative: Keep agents local (don't commit to Bitbucket)

If you don't want agents in your repo, place them in your VS Code user profile
or use the `chat.agentFilesLocations` setting to point to a local folder.
