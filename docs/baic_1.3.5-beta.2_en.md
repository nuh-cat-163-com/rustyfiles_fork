# BAIC 1.3.5-beta.2: Detailed Change Summary

This document records the fork-specific changes prepared for the `baic_1.3.5-beta.2` release. It describes the work from the five commits that were ahead of upstream before the upstream synchronization; it is not a summary of the hundreds of independent upstream changes.

## Release identity

- Application/package version: `1.3.5-beta.2`.
- Git tag and GitHub pre-release: `baic_1.3.5-beta.2`.
- Windows package: `rustyfiles-win-Portable.zip`, built for x64.
- The workflow keeps a seven-day GitHub Actions artifact. The ZIP can then be inspected or manually attached to the prefixed GitHub pre-release.
- No Winget manifest, Winget submission, installer, ARM64 or Linux package, update feed, or automatic public release publishing is prepared by this fork's release workflow.
- The prefix belongs to the Git tag and release name. The application itself keeps the valid SemVer package version `1.3.5-beta.2`.

## Release workflow

The release workflow was reduced from the repository's multi-platform publishing pipeline to a single Windows x64 portable-package job.

1. It can be started manually from GitHub Actions with a package-version input, or by pushing a `v*` tag (the `baic_` release tag itself is not a workflow trigger).
2. It installs the Windows MSVC x64 Rust target and builds `rf-app`, `rf-dialog`, `rf-shellguard`, `rf-elevate`, and `rf-launcher` in release mode with the committed lockfile.
3. It stages the application executables, dialog DLL, and license, then uses Velopack to create the portable ZIP.
4. It verifies that the ZIP contains `rustyfiles.exe` and that this entry is the project's launcher, rather than Velopack's stub. It removes other generated package outputs from the staging directory.
5. It uploads only `rustyfiles-win-Portable.zip` as an Actions artifact named `rustyfiles-win-x64-portable`, retained for seven days.

The workflow has read-only repository-content permissions. It does not publish setup installers, update/delta packages, ARM64 or Linux builds, code-signing requests, VirusTotal submissions, or Winget material. The beta release asset was attached separately after the successful build.

## Command-line current-directory fix

### Symptom and cause

Running `rustyfiles.exe .` could fail to open the current directory in an already-running Rustyfiles instance. The ordinary startup path resolved relative arguments, but a faster single-instance handoff ran earlier. That handoff accepted only drive-absolute or UNC paths, so `.` and other relative folder arguments were rejected before normal path resolution could help.

### Change

- The early handoff resolves a single relative folder argument against the launching process's current working directory.
- The resolved absolute path is sent to the running instance, so `.` means the command prompt's current directory, not the active folder of the already-running window.
- Relative child paths such as `Photos` are resolved the same way.
- The resolution reuses the existing path helper and retains the early handoff's guards for device namespaces, command-line options, shell locations, files, and multiple arguments.
- Upstream's subsequent short-name-path handling is preserved: full paths containing Windows 8.3 names such as `AAAAAA~1` are converted to their long names where possible, with its bounded wait behavior. The resolved argument goes through that normalization before it is forwarded.

### Regression coverage

The focused tests cover `.` and a relative child folder against a supplied Windows working directory, as well as existing absolute drive and UNC paths, invalid device paths, options, shell names, and multiple arguments. The original fix was also exercised in the resulting Windows x64 portable build.

## Version and in-app release notes

- The workspace package version and corresponding workspace lockfile entries were advanced from `1.3.5-beta.1` to `1.3.5-beta.2`.
- The manual release-workflow default was aligned to `1.3.5-beta.2`.
- The beta.2 in-app What's New page includes upstream's beta highlights and a separate English/Turkish card for opening `.` or another relative folder from the command line.
- During upstream synchronization, the upstream What's New picture support and the beta.2 release highlights were retained. The CLI fix was added as an additional card, and the beta.2 page remains listed once.

## Commit history before upstream synchronization

| Commit | Change |
| --- | --- |
| `7471cb6bc` | Restrict release packaging to Windows x64 portable output; remove automatic installers, other architectures/platforms, signing and publishing integrations. |
| `3ca69f546` | Preserve the portable ZIP as the local build output. |
| `4b89678fc` | Add manual workflow dispatch and a version input. |
| `8171b2435` | Resolve relative CLI folder arguments before early single-instance handoff. |
| `1705473e5` | Set the beta.2 version, align the lockfile, and add the release's in-app notes. |

## Deliberate scope

This change set is specifically for producing and distributing the BAIC-branded x64 portable ZIP. It does not restore the upstream multi-platform installer pipeline or make the fork's build publish unrelated artifacts.
