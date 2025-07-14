# CI Pipeline Overview

Our Continuous Integration (CI) pipeline ensures code quality and enforces our team’s Git workflow policies.

### 🧪 Quality Checks

The CI runs automatically on:

* Every push

* Every pull_request

### It performs:

* ✅ Code formatting check using black

* 🧹 Linting using flake8

It uses a Conda environment defined in backend/environment.yml, provisioned via GitHub Actions using setup-miniconda.

### 🔒 PR Branch Enforcement

* Only pull requests from the development branch are allowed to target main.

* If a contributor tries to create a PR to main from any other branch, the CI will fail with:

* ❌ You can only create PRs to main from development

### 📁 Workflow Files

`.github/workflows/ci.yml` – runs code quality checks

`.github/workflows/enforce-pr-branch.ym`l – blocks PRs to main from non-development branches