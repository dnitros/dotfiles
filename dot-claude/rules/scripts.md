---
paths:
  - "**/*.{sh,bash}"
  - "**/Makefile"
---

# Shell scripts

- Write for a human reader: run the steps in order, use few variables, and call commands by name instead of through a variable such as `"$TOOL"`.
- Don't add usage banners, tool checks, install hints or help text unless I ask.
- Scripts that run in CI must not depend on Homebrew, my paths or my tools.
- Use `curl -fsSL` by default. Edit YAML with `yq`, not `sed`.
- Check shell scripts with `shellcheck` and format them with `shfmt`.
