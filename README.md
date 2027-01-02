# FileZilla Notes

![filezilla notes overview](screenshot.png)

A beginner-friendly, chapter-based course for learning FileZilla Client and FileZilla Server. It starts with file-transfer basics and protocol differences, then moves through secure connections, reliable transfers, troubleshooting, Server administration, and guided practice.

The course contains **70 lessons**. Each lesson explains concepts in plain language and includes worked examples, exercises, challenges, and their answers or solutions.

## Who these notes are for

These notes are for learners who want to transfer files safely and understand how FileZilla works. Basic computer and folder navigation skills are enough to begin. Server lessons are also useful for administrators, but public server deployment requires appropriate authorization and security review.

## What you will learn

- Navigate the Client interface and distinguish local files from remote files.
- Understand FTP, FTPS, and SFTP, including their different security and network behavior.
- Create connection profiles, verify server identities, and protect passwords and SSH keys.
- Upload, download, resume, compare, search, and verify files while avoiding accidental overwrites.
- Read connection logs and diagnose common authentication, permission, firewall, and transfer errors.
- Understand FileZilla Server users, shared folders, TLS, passive ports, logging, maintenance, and recovery.
- Apply the concepts in a local lab and secure file-publishing workflow.

## Prerequisites

No programming experience is required. You should be comfortable opening folders and files on your computer. To practice real connections, use only a server and account you are authorized to access. Server installation and network administration are optional for the Client lessons.

## How to study

1. Start with Lesson 001 and continue in order; later lessons build on earlier concepts.
2. Read the examples, then repeat them with harmless test files in a practice folder.
3. Try each exercise or challenge before checking its answer.
4. Verify the selected profile, protocol, local path, and remote path before transferring.
5. Use the message log and transfer queue together when troubleshooting.
6. For a real service, follow its administrator’s instructions and confirm settings for the installed FileZilla version.

## Learning path
### Part 1 — Foundations and protocols

- [Lesson 001: Course Map and Learning Path](lessons/001-course-map-and-learning-path.md)
- [Lesson 002: What FileZilla Is and Its Components](lessons/002-what-filezilla-is-and-its-components.md)
- [Lesson 003: File Transfer Fundamentals](lessons/003-file-transfer-fundamentals.md)
- [Lesson 004: FTP Protocol Basics](lessons/004-ftp-protocol-basics.md)
- [Lesson 005: FTP FTPS SFTP and Protocol Comparison](lessons/005-ftp-ftps-sftp-and-protocol-comparison.md)
- [Lesson 006: FTP Control and Data Connections](lessons/006-ftp-control-and-data-connections.md)

### Part 2 — Install and configure FileZilla Client

- [Lesson 007: Installation Platforms and Product Editions](lessons/007-installation-platforms-and-product-editions.md)
- [Lesson 008: First Launch and Interface Tour](lessons/008-first-launch-and-interface-tour.md)
- [Lesson 009: Local and Remote File Navigation](lessons/009-local-and-remote-file-navigation.md)
- [Lesson 010: Connect With Quickconnect](lessons/010-connect-with-quickconnect.md)
- [Lesson 011: Create Connections With Site Manager](lessons/011-create-connections-with-site-manager.md)
- [Lesson 012: Organize Export and Import Sites](lessons/012-organize-export-and-import-sites.md)
- [Lesson 013: Authentication Passwords and Keys](lessons/013-authentication-passwords-and-keys.md)
- [Lesson 014: Trusting Host Keys and TLS Certificates](lessons/014-trusting-host-keys-and-tls-certificates.md)
- [Lesson 015: Configure SFTP and SSH Keys](lessons/015-configure-sftp-and-ssh-keys.md)
- [Lesson 016: Configure Explicit FTPS](lessons/016-configure-explicit-ftps.md)
- [Lesson 017: Configure Implicit FTPS and Compatibility](lessons/017-configure-implicit-ftps-and-compatibility.md)
- [Lesson 018: Connect With Plain FTP and Its Limitations](lessons/018-connect-with-plain-ftp-and-its-limitations.md)
- [Lesson 019: Active and Passive Transfer Modes](lessons/019-active-and-passive-transfer-modes.md)
- [Lesson 020: Firewalls NAT Routers and FTP Connectivity](lessons/020-firewalls-nat-routers-and-ftp-connectivity.md)

### Part 3 — Transfers and Client workflows

- [Lesson 021: Upload Download and Transfer Folders](lessons/021-upload-download-and-transfer-folders.md)
- [Lesson 022: Transfer Queue Priorities and Processing](lessons/022-transfer-queue-priorities-and-processing.md)
- [Lesson 023: Resume Overwrite Rename and Skip Actions](lessons/023-resume-overwrite-rename-and-skip-actions.md)
- [Lesson 024: ASCII Binary and Automatic Transfer Types](lessons/024-ascii-binary-and-automatic-transfer-types.md)
- [Lesson 025: Connections Speed Limits and Parallel Transfers](lessons/025-connections-speed-limits-and-parallel-transfers.md)
- [Lesson 026: Transfer Settings Timeouts and Retries](lessons/026-transfer-settings-timeouts-and-retries.md)
- [Lesson 027: Directory Listings Encoding and Time Zones](lessons/027-directory-listings-encoding-and-time-zones.md)
- [Lesson 028: Filename Filters Hidden Files and Ignore Rules](lessons/028-filename-filters-hidden-files-and-ignore-rules.md)
- [Lesson 029: File Permissions Ownership and chmod](lessons/029-file-permissions-ownership-and-chmod.md)
- [Lesson 030: Symbolic Links and Special Files](lessons/030-symbolic-links-and-special-files.md)
- [Lesson 031: Bookmarks and Synchronized Browsing](lessons/031-bookmarks-and-synchronized-browsing.md)
- [Lesson 032: Compare Local and Remote Directories](lessons/032-compare-local-and-remote-directories.md)
- [Lesson 033: Search For Files and Directories](lessons/033-search-for-files-and-directories.md)
- [Lesson 034: Edit Remote Files and Safe Workflows](lessons/034-edit-remote-files-and-safe-workflows.md)
- [Lesson 035: Messages Logs and Transfer Results](lessons/035-messages-logs-and-transfer-results.md)
- [Lesson 036: Common Client Errors and Solutions](lessons/036-common-client-errors-and-solutions.md)
- [Lesson 037: Proxies and Network Profiles](lessons/037-proxies-and-network-profiles.md)
- [Lesson 038: Interface Preferences and Layout](lessons/038-interface-preferences-and-layout.md)
- [Lesson 039: Back Up Migrate and Restore Client Settings](lessons/039-back-up-migrate-and-restore-client-settings.md)
- [Lesson 040: Command Line and Launch Options](lessons/040-command-line-and-launch-options.md)
- [Lesson 041: Automation and Batch Transfer Approaches](lessons/041-automation-and-batch-transfer-approaches.md)
- [Lesson 042: Client Security and Credential Safety](lessons/042-client-security-and-credential-safety.md)
- [Lesson 043: Accessibility Keyboard and Productivity Workflows](lessons/043-accessibility-keyboard-and-productivity-workflows.md)
- [Lesson 044: FileZilla Product Editions and Cloud Workflows](lessons/044-filezilla-product-editions-and-cloud-workflows.md)

### Part 4 — FileZilla Server administration

- [Lesson 045: FileZilla Server Overview and Use Cases](lessons/045-filezilla-server-overview-and-use-cases.md)
- [Lesson 046: Install FileZilla Server](lessons/046-install-filezilla-server.md)
- [Lesson 047: Server Components and Administration Interface](lessons/047-server-components-and-administration-interface.md)
- [Lesson 048: Initial Server Setup and Listening Ports](lessons/048-initial-server-setup-and-listening-ports.md)
- [Lesson 049: Create Users and Groups](lessons/049-create-users-and-groups.md)
- [Lesson 050: Shared Folders and Access Permissions](lessons/050-shared-folders-and-access-permissions.md)
- [Lesson 051: Server Protocols and FTP FTPS Support](lessons/051-server-protocols-and-ftp-ftps-support.md)
- [Lesson 052: Configure Server TLS and Certificates](lessons/052-configure-server-tls-and-certificates.md)
- [Lesson 053: Server Passive Mode and Port Ranges](lessons/053-server-passive-mode-and-port-ranges.md)
- [Lesson 054: Server Firewall Router and NAT Configuration](lessons/054-server-firewall-router-and-nat-configuration.md)
- [Lesson 055: Server IP Access Controls and Connection Limits](lessons/055-server-ip-access-controls-and-connection-limits.md)
- [Lesson 056: Server Logs Events and Monitoring](lessons/056-server-logs-events-and-monitoring.md)
- [Lesson 057: Server Security Hardening](lessons/057-server-security-hardening.md)
- [Lesson 058: Test Server Connections With A Client](lessons/058-test-server-connections-with-a-client.md)
- [Lesson 059: Server Backup Restore and Migration](lessons/059-server-backup-restore-and-migration.md)
- [Lesson 060: Server Updates Maintenance and Recovery](lessons/060-server-updates-maintenance-and-recovery.md)
- [Lesson 061: Deploy A Small Team File Transfer Server](lessons/061-deploy-a-small-team-file-transfer-server.md)
- [Lesson 062: Troubleshoot Server Connectivity and Transfers](lessons/062-troubleshoot-server-connectivity-and-transfers.md)
- [Lesson 063: Verify Transfer Integrity and Completeness](lessons/063-verify-transfer-integrity-and-completeness.md)
- [Lesson 064: Privacy Data Retention and Safe Sharing](lessons/064-privacy-data-retention-and-safe-sharing.md)

### Part 5 — Projects, glossary, and review

- [Lesson 065: Guided Project Secure File Publishing](lessons/065-guided-project-secure-file-publishing.md)
- [Lesson 066: Guided Project Build A Local Transfer Lab](lessons/066-guided-project-build-a-local-transfer-lab.md)
- [Lesson 067: Capstone Secure File Transfer Workflow](lessons/067-capstone-secure-file-transfer-workflow.md)
- [Lesson 068: FileZilla and File Transfer Glossary](lessons/068-filezilla-and-file-transfer-glossary.md)
- [Lesson 069: Practice Exercises and Solutions](lessons/069-practice-exercises-and-solutions.md)
- [Lesson 070: Final Review Quiz and Answers](lessons/070-final-review-quiz-and-answers.md)
## Safe practice

Use secure protocols and verify the server’s certificate or SSH host key. Keep private keys and passwords secret. Practice with test files and staging folders; do not experiment on production data. Before overwriting or deleting remote files, confirm the destination, authorization, and recovery plan. Keep Server administration interfaces restricted to authorized administrators.

## Repository contents

- `notes/` — the 70 course lessons.
- `LICENSE` — MIT License.

FileZilla’s interface and supported settings may change between versions. When working with a real server, confirm the exact protocol, port, authentication method, permissions, and network requirements with its administrator.

## License

These learning notes are provided under the MIT License. See [LICENSE](LICENSE) for the license text.
