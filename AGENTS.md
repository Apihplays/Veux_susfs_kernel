# AGENTS.md

Repository: `Apihplays/Veux_susfs_kernel` (Redmi Note 11 Pro 5G / `veux` fork of `cyberc3dr/nGKI_Kernel_Build`).

## GitHub Actions Workflows
- `.github/workflows/build-release.yml`: Builds and releases the `veux` kernel via `.github/workflows/build-redmi-note11pro-5g-aosp-a16.yml`.
  - Keep `REPO_OWNER` (`${{ github.repository_owner }}`) and `REPO_NAME` (`${{ github.event.repository.name }}`) dynamic rather than hardcoded to upstream (`cyberc3dr/nGKI_Kernel_Build`), otherwise `gh api repos/$REPO_OWNER/$REPO_NAME/tags` fails with HTTP 404.
