# AGENTS.md

Repository: `Apihplays/Veux_susfs_kernel` (`rebase` branch) — Redmi Note 11 Pro 5G (`veux`) fork of `cyberc3dr/nGKI_Kernel_Build`, which is forked from `JackA1ltman/NonGKI_Kernel_Build_2nd` (`mainline`).

## GitHub Actions Workflows
- `.github/workflows/build-release.yml`: Builds and releases the `veux` kernel via `.github/workflows/build-redmi-note11pro-5g-aosp-a16-bakasu.yml`.
  - Keep `REPO_OWNER` (`${{ github.repository_owner }}`) and `REPO_NAME` (`${{ github.event.repository.name }}`) dynamic rather than hardcoded to upstream (`cyberc3dr/nGKI_Kernel_Build`), otherwise `gh api repos/$REPO_OWNER/$REPO_NAME/tags` fails with HTTP 404.
  - Uses `git clone -b main https://github.com/Baka-SU/BakaSU.git` + `git rev-list --count HEAD` for `KSU_BAKASU_VERSION` (matching `JackA1ltman`'s approach).
- `.github/workflows/build-redmi-note11pro-5g-aosp-a16-bakasu.yml`: Primary `veux` workflow.
  - Uses `frost-testzone/kernel_xiaomi_sm6375` (`main`) instead of `dereference23/kernel_xiaomi_sm6375` (which boots into lockscreen/bootloop issues).
  - Targets `KERNELSU_AUTO_FORK: "bakasu"` (`backslashxx/KernelSU` was renamed to `RexxSU/KernelSU`), `HOOK_METHOD: "inline"`, `SUSFS_PATCH_FIXED: "midori_susfs_fix"`, `NOMOUNT_ENABLE: "true"`, and `BASEBAND_GUARD_ENABLE: "false"`.
  - Includes 5.4 build fixes: `clang-r614150` + `EXTRA_CMDS: "LD=ld.lld KCFLAGS=--target=aarch64-linux-gnu"` + `CONFIG_THINLTO=y` (`__stack_chk_guard`), non-`static` `inode_doinit_with_dentry` patch in `security/selinux/hooks.c`, and `make O=out ... headers_install` for BakaSU `preinit_runner.mk`.

## Upstream PRs & Branches
- `pr/veux-bakasu`: Clean branch off `JackA1ltman/NonGKI_Kernel_Build_2nd:mainline` for [PR #234](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/pull/234). Maps `build-redmi-note11pro-5g-aosp-a16-bakasu.yml` to `build-redmi-note11pro-5g-aosp-a16.yml` (called by upstream `build-kernel.yml`) and excludes fork-only `build-release.yml` and `AGENTS.md`.

## Known Issues
- Rare intermittent softlock / screen-wake hang on `veux`: screen occasionally freezes, and if turned off, the power button will not wake it back up (requires force reboot). Root cause not yet investigated.
