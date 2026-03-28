# Shared Context for All Agents

## AWS Account Access

- **AWS Login Command**:
  ```bash
  <REPLACE_WITH_YOUR_AWS_LOGIN_COMMAND>
  ```
  > Example: `aws sso login --profile my-org-dev` or `saml2aws login --role arn:aws:iam::...`
- **AWS Region**: `<REPLACE_WITH_AWS_REGION>`
- **Account ID**: `<REPLACE_WITH_ACCOUNT_ID>`
- Always verify login was successful before proceeding:
  ```bash
  aws sts get-caller-identity
  ```

## Terraform (tfl) CLI

- **tfl** is a custom CLI wrapper around Terraform. Always use `tfl` commands, never raw `terraform`.
- **Required Terraform Version** (to set in `main.tf`): `<REPLACE_WITH_TF_VERSION>`
- `tfl configure` is interactive — it will prompt for workspace/environment details.
  When running `tfl configure`, respond to the prompts based on the environment being provisioned.
- `tfl init` — initializes the Terraform workspace
- `tfl apply` — applies the plan (will prompt for confirmation)

## Repository Structure

```
repo-root/
├── pre-pave/            # EKS cluster + infrastructure Terraform files
│   ├── main.tf          # Main config — update version block here
│   ├── stack.auto.tfvars # Created by agent — region + account_id
│   └── ...
├── .github/
│   ├── copilot-instructions.md
│   └── agents/
│       ├── infra-orchestrator.agent.md
│       ├── eks-cluster-creator.agent.md
│       ├── istio-deployer.agent.md
│       └── feature-tester.agent.md
└── ...
```

## General Rules

- Never skip the AWS login step — always authenticate first
- If any command errors out, read the error, attempt to fix, and retry
- Never hardcode secrets — they come from AWS Secrets Manager or SSM Parameter Store
- Always use `tfl` commands, never raw `terraform`
- When creating or editing files, show the diff to the user before proceeding
