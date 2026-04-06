# Lab 1 — Modular pipeline

> **Languages:** Primary **English**. Czech: [README.cs.md](./README.cs.md).

## Purpose

Split a monolithic `azure-pipelines.yml` into **reusable templates** under `templates/`, use **`extends`** and **parameters** so build/deploy logic can be reused across services or environments.

## Public repository safety

Do not commit secrets, service connections, or internal URLs. Use placeholder names for resources and variable groups. Example pipeline snippets should use fake values only.

## Repository branches

When you use this exercise as its own Git repository:

- **`main`** — Branch to clone by default. It contains the **assignment and any starter files only**; there is **no completed solution**, so you practice on your own.
- **`result`** — Optional. Contains **reference solutions**, updated over time via commits. After trying yourself, you can compare or study them: `git fetch origin result` and `git checkout result`.

## Prerequisites

- Azure DevOps project with YAML pipelines from a repository
- An existing pipeline or minimal sample app to refactor

## How to use this folder

1. Use this directory as a **new Git repository root** (`git init` here, or create a repo in ADO/GitHub and clone into it).
2. Add `azure-pipelines.yml` that **extends** your templates.
3. Put shared logic in `templates/build.yml` and `templates/deploy.yml` (or your team’s naming convention).
4. Point the pipeline in Azure DevOps at `azure-pipelines.yml`.

## Completion checklist

- [ ] Root `azure-pipelines.yml` uses `extends` to reference template(s).
- [ ] Build logic lives in `templates/build.yml`.
- [ ] Deploy logic lives in `templates/deploy.yml`.
- [ ] After refactor, the pipeline outcome matches the previous behavior.
- [ ] **Bonus:** parameter(s) for `dev` / `test` / `prod` (e.g. `parameters.environment` passed into templates).

## Tips

- Type parameters explicitly (`string`, `boolean`, …) per Azure Pipelines docs.
- Variable groups and Key Vault integration can come in later labs; here focus on clean modularization.
