---
paths:
  - "**/*.{tf,tfvars}"
  - "**/Dockerfile*"
  - "**/*compose*.{yml,yaml}"
  - ".github/workflows/**"
  - "**/.gitlab-ci.yml"
  - "**/Chart.yaml"
  - "**/values*.yaml"
  - "**/templates/**/*.yaml"
  - "**/{charts,helm,k8s,kubernetes,manifests}/**/*.{yml,yaml}"
---

# Infrastructure and CI

- Pin new actions, images, providers, modules and tools to the current stable version. Look the version up.
- Use the repository's existing way of handling secrets.
- Give new IAM roles and CI jobs only the permissions they need.
- Keep workflows simple and reuse existing actions and workflows. Suggest extra checks or hardening, but don't add them unless I ask.
- Don't rename workflow files. It breaks running them from a branch.
- CI jobs must not depend on Homebrew, my paths or my tools.
- If someone changed a shared or live environment by hand, put the same change in the code.
- Suggest logs, metrics and alerts for new services. If an existing service lacks them, tell me.
