<div align="center">

# Runtime Forge: Dependency & Runtime Manager for Windows 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://Ankur12321.github.io/runtime-forge/)

[![downloads](https://img.shields.io/badge/DOWNLOADS-412-dc2626?style=flat&labelColor=0d1117)]() [![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=flat&labelColor=0d1117)]() [![license](https://img.shields.io/badge/LICENSE-GPL--3.0-ef4444?style=flat&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5%2B-b91c1c?style=flat&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/PIPELINE-PASSING-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

Runtime Forge is a desktop installer and inventory manager for Windows runtimes and development toolchains, giving operators a single view of what is present before installing, updating, or removing DirectX, VC++,.NET, Java, Python, Go, Rust, Git, Node, Terminal, and more than sixty additional components. Each download is validated through Authenticode publisher checks and SHA-256 digests before execution, with staged files kept outside user-writable locations. The application provides PATH backups, registry and filesystem-based detection, and a native PyQt6 interface that adapts to dark or light themes.

## ✅ Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

Runtime Forge provides a unified management surface for Windows runtimes and development toolchains, exposing installed state, version drift, and removal paths through a single native interface.

**Installed-state visibility**
The application enumerates detected runtimes and tools via registry uninstall keys, filesystem artifacts, and platform package records, presenting each component with its detected version, install location, and provenance. Components absent from the system are surfaced separately so operators can distinguish "not present" from "present but outdated."

**Install, update, and remove operations**
Each managed component supports install, update, and uninstall actions from within the same view. Update operations compare the detected version against the current release advertised by the component's source and stage only the delta required. Removal locates the component's registered uninstaller and confirms safe execution paths before proceeding.

**Broad component catalog**
The catalog spans DirectX, Visual C++ redistributables,.NET runtimes, Java, Python, Go, Rust, Git, Node, Terminal, and more than sixty additional runtimes and toolchains. Every entry carries an explicit detection strategy, so support for a component means both installation and reliable state reporting.

**Integrity verification at every stage**
Downloads are validated before execution and re-validated immediately prior to launch. Verification combines Authenticode signature checks against the expected publisher and SHA-256 comparison against published or pinned digests. A failed check discards the artifact and does not retry. Package-manager-backed components are validated against their reviewed manifest hashes.

**PATH and environment safety**
Modifications to system PATH and related environment variables are preceded by an automatic backup, enabling deterministic restoration. Changes are applied only after the target installation is confirmed complete.

**Component sourcing model**
Components are resolved either through delegated package-manager pipelines or through dedicated download-and-verify flows with explicit publisher and digest constraints. Installers are staged only in administrator-writable locations, never in user-writable directories.

**Interface and ergonomics**
The desktop interface offers dark and light themes, per-component status indicators, and a detail pane describing version, source, and detection method. Operations report progress inline, and completed actions remain in a session log for review.

**Extensible catalog**
New components are added through a declarative definition covering detection, download, verification, and uninstall behavior, with offline-testable validation paths. The catalog is designed to be extended without altering the application core.

## How It Works

Runtime Forge operates as a local orchestration layer between the desktop and the Windows package ecosystem. On launch, the application performs a non-invasive scan of the host machine to build an inventory of detected runtimes and developer tooling. This discovery pass reads registry uninstall keys, filesystem markers, and Appx package registrations to determine what is present, which versions are active, and which components are missing — without modifying anything on disk. The resulting state map drives the entire interface: installed items are flagged, outdated items are highlighted, and absent items appear as selectable candidates.

Component operations are dispatched through two pipelines. For catalog-backed entries, Runtime Forge delegates to the system package manager and honors its reviewed manifest hashes. For direct-distribution entries, the application resolves the appropriate release artifact, stages it in an administrator-writable directory beside the executable, and validates authenticity prior to execution — an expected publisher signature check and/or a pinned SHA-256 digest must pass both before and immediately before the installer runs. A failed verification discards the artifact and halts the operation without retry. This verification model is applied uniformly across install, update, and removal workflows, ensuring that no binary reaches execution without a matching trust record.

Environment mutation is handled transactionally. When a component alters system PATH, Runtime Forge captures a backup of the prior state so that removal or rollback restores the environment to its original configuration. Dependency-aware ordering ensures that shared prerequisites are resolved before dependents are staged, and removal operations respect reverse dependencies to avoid orphaning active tooling. Version selection is driven by a locally cached catalog that refreshes on a daily cadence, so the interface reflects current release channels without requiring a manual sync step.

The interface layer is built on PyQt6 and separates the discovery engine from the presentation surface. Long-running operations — scanning, downloading, verifying, executing — run on worker threads and report progress through a queue that updates the UI without blocking input. Theme state, window geometry, and per-component preferences persist across sessions. Because every operation is logged with its verification outcome, users can audit exactly which artifact was fetched, which trust check it passed, and what system changes were committed, giving the desktop a transparent and reversible record of its own configuration.

## Compatibility

Runtime Forge targets Windows 10 (version 1809 and later) and Windows 11 on x64 and ARM64 systems, with administrator privileges required for installer execution and system-level PATH modifications.

The application is built on PyQt6 and ships as a self-contained executable, so no separate Python runtime is needed on the host machine. It runs natively on both desktop editions and Windows Server / where the standard desktop experience is present.

Component detection covers registry Uninstall keys, filesystem signatures, Appx packages, and version probes for command-line toolchains. Each of the 60+ supported components — including DirectX, VC++ redistributables,.NET, Java, Python, Go, Rust, Git, Node, and Windows Terminal — is validated against detection logic that works on machines where the component is already installed.

Installer integrity is enforced at two points: before download execution and again immediately prior to launch. Authenticode signatures from expected publishers are verified via `WinVerifyTrust`, and SHA-256 digests are checked against vendor-published hashes or values pinned in the source. Packages routed through the winget pipeline are validated by winget against its reviewed manifest hashes. Any file that fails verification is discarded and never retried.

Installer staging occurs beside the executable in an admin-writable-only location, never in a user-writable directory. The `data/versions.json` manifest, refreshed daily, is used solely to select which version to fetch and does not bypass signature or hash checks.

PATH modifications are applied with automatic backups, allowing rollback if a toolchain update alters system environment variables unexpectedly. The interface supports dark and light themes and adapts to standard Windows display scaling.

Runtime Forge does not require network access beyond the download operations you initiate. No telemetry is collected, and no verification step can be weakened through configuration.

## FAQ

**Q: What exactly does Runtime Forge manage?**
Runtime Forge inventories and manages runtime and developer-tooling installations: DirectX, the Visual C++ redistributables,.NET, Java, Python, Go, Rust, Git, Node, Terminal, and more than sixty additional components. For each entry it surfaces the detected version, install state, and available actions — install, update, or remove.

**Q: How does detection work?**
Each component has a dedicated detection routine that queries the authoritative source for that package — registry Uninstall keys, on-disk artifacts, or Appx package state — rather than relying on a single heuristic. The result is an accurate installed/not-installed verdict per component, including version comparison against the catalog's current release.

**Q: Is Runtime Forge accessible at no cost?**
Yes. Runtime Forge is distributed as an openly accessible desktop utility with no paid tier, license key, or feature gating. The complete component catalog and every management capability are available from the first launch.

**Q: Can I extend the catalog with my own components?**
Yes. The catalog is data-driven: components are declared with a download source, an integrity policy (expected publisher signer and/or SHA-256 digest), an install pipeline (EXE or MSI), an optional flag, and an uninstall path where one is safe. Adding an entry requires no changes to the UI layer.

**Q: What integrity guarantees apply to downloads?**
Every installer is verified before execution against a valid Authenticode signature from the expected publisher and/or a pinned SHA-256 digest. Packages routed through winget are validated by winget against its reviewed manifest hash. Staging occurs only in an administrator-writable location beside the executable, never a user-writable directory.

**Q: Does Runtime Forge modify my PATH or system state permanently?**
Environment changes such as PATH edits are applied with a backup taken beforehand, so prior state can be restored. Component removals use each package's own safe uninstall path when one exists.

**Q: Which Windows versions are supported?**
Runtime Forge targets modern Windows desktop releases and requires administrator rights for installer execution. Individual components may carry their own OS floor, which is reflected in the catalog metadata for that entry.

**Q: Is telemetry collected?**
No. Runtime Forge performs no telemetry collection and transmits no usage data; network access is limited to retrieving component metadata and installers.

**Q: The interface — is theming supported?**
Yes. Runtime Forge ships with light and dark themes that apply across the entire application, and the selection persists between sessions.

**Q: A component failed verification. What happens next?**
The download is discarded, execution is refused, and the operation is not retried automatically. This is by design: a failed integrity check is treated as a hard stop rather than a transient error.

## Disclaimer

Runtime Forge performs privileged system modifications, including package installation, version changes, PATH updates, and component removal. By using this software, you acknowledge and accept the following conditions.

**Administrative Scope.** Runtime Forge executes installers and package operations with elevated privileges. Every action that writes to system directories, registry hives, or environment variables carries inherent risk. You are responsible for maintaining current backups and restore points before performing bulk operations or removing shared runtime components.

**Verification Model.** Runtime Forge validates each downloaded installer through Authenticode signature checks against the expected publisher and, where available, SHA-256 digest comparison against vendor-published or source-pinned hashes. Packages routed through the package manager are validated against reviewed manifest digests. A failed verification discards the artifact and does not retry. This model reduces supply-chain exposure but does not eliminate it; verification depends on the accuracy of publisher identities and hash sources at the time of retrieval.

**Third-Party Components.** Runtime Forge orchestrates installation of software maintained by third parties, including DirectX, Visual C++ redistributables,.NET, Java, Python, Go, Rust, Git, Node, and terminal tooling. Each component remains governed by its own license terms, support lifecycle, and vendor security policy. Runtime Forge does not modify vendor binaries and does not assume responsibility for vendor-side defects, deprecations, or end-of-life transitions.

**Environment Interaction.** Component detection relies on registry Uninstall keys, filesystem markers, and package manifests. Detection can produce false negatives where installations were performed through non-standard methods, portable deployments, or manual registry edits. PATH modifications are recorded with backups, but conflicts arising from pre-existing custom PATH entries remain the operator's responsibility to review.

**No Warranty.** Runtime Forge is provided on an "as is" basis, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

**Operational Guidance.** Perform a system restore point before first use. Review the component list and deselect optional entries you do not require. Retain the generated PATH backups until you have confirmed the environment behaves as expected. Report suspected integrity failures through the private security channel rather than public issue trackers.