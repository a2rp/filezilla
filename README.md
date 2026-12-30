# FileZilla Notes

A beginner-friendly, chapter-based course for learning FileZilla Client and FileZilla Server. It starts with file-transfer basics and protocol differences, then moves through secure connections, reliable transfers, troubleshooting, Server administration, and guided practice.

The course contains **70 chapters**. Each chapter explains concepts in plain language and includes worked examples, exercises, challenges, and their answers or solutions.

## Who these notes are for

These notes are for learners who want to transfer files safely and understand how FileZilla works. Basic computer and folder navigation skills are enough to begin. Server chapters are also useful for administrators, but public server deployment requires appropriate authorization and security review.

## What you will learn

- Navigate the Client interface and distinguish local files from remote files.
- Understand FTP, FTPS, and SFTP, including their different security and network behavior.
- Create connection profiles, verify server identities, and protect passwords and SSH keys.
- Upload, download, resume, compare, search, and verify files while avoiding accidental overwrites.
- Read connection logs and diagnose common authentication, permission, firewall, and transfer errors.
- Understand FileZilla Server users, shared folders, TLS, passive ports, logging, maintenance, and recovery.
- Apply the concepts in a local lab and secure file-publishing workflow.

## Prerequisites

No programming experience is required. You should be comfortable opening folders and files on your computer. To practice real connections, use only a server and account you are authorized to access. Server installation and network administration are optional for the Client chapters.

## How to study

1. Start with Chapter 001 and continue in order; later chapters build on earlier concepts.
2. Read the examples, then repeat them with harmless test files in a practice folder.
3. Try each exercise or challenge before checking its answer.
4. Verify the selected profile, protocol, local path, and remote path before transferring.
5. Use the message log and transfer queue together when troubleshooting.
6. For a real service, follow its administrator’s instructions and confirm settings for the installed FileZilla version.

## Learning path
### Part 1 — Foundations and protocols

- [Chapter 001: Course Map and Learning Path](notes/001-course-map-and-learning-path.md)
- [Chapter 002: What FileZilla Is and Its Components](notes/002-what-filezilla-is-and-its-components.md)
- [Chapter 003: File Transfer Fundamentals](notes/003-file-transfer-fundamentals.md)
- [Chapter 004: FTP Protocol Basics](notes/004-ftp-protocol-basics.md)
- [Chapter 005: FTP FTPS SFTP and Protocol Comparison](notes/005-ftp-ftps-sftp-and-protocol-comparison.md)
- [Chapter 006: FTP Control and Data Connections](notes/006-ftp-control-and-data-connections.md)

### Part 2 — Install and configure FileZilla Client

- [Chapter 007: Installation Platforms and Product Editions](notes/007-installation-platforms-and-product-editions.md)
- [Chapter 008: First Launch and Interface Tour](notes/008-first-launch-and-interface-tour.md)
- [Chapter 009: Local and Remote File Navigation](notes/009-local-and-remote-file-navigation.md)
- [Chapter 010: Connect With Quickconnect](notes/010-connect-with-quickconnect.md)
- [Chapter 011: Create Connections With Site Manager](notes/011-create-connections-with-site-manager.md)
- [Chapter 012: Organize Export and Import Sites](notes/012-organize-export-and-import-sites.md)
- [Chapter 013: Authentication Passwords and Keys](notes/013-authentication-passwords-and-keys.md)
- [Chapter 014: Trusting Host Keys and TLS Certificates](notes/014-trusting-host-keys-and-tls-certificates.md)
- [Chapter 015: Configure SFTP and SSH Keys](notes/015-configure-sftp-and-ssh-keys.md)
- [Chapter 016: Configure Explicit FTPS](notes/016-configure-explicit-ftps.md)
- [Chapter 017: Configure Implicit FTPS and Compatibility](notes/017-configure-implicit-ftps-and-compatibility.md)
- [Chapter 018: Connect With Plain FTP and Its Limitations](notes/018-connect-with-plain-ftp-and-its-limitations.md)
- [Chapter 019: Active and Passive Transfer Modes](notes/019-active-and-passive-transfer-modes.md)
- [Chapter 020: Firewalls NAT Routers and FTP Connectivity](notes/020-firewalls-nat-routers-and-ftp-connectivity.md)

### Part 3 — Transfers and Client workflows

- [Chapter 021: Upload Download and Transfer Folders](notes/021-upload-download-and-transfer-folders.md)
- [Chapter 022: Transfer Queue Priorities and Processing](notes/022-transfer-queue-priorities-and-processing.md)
- [Chapter 023: Resume Overwrite Rename and Skip Actions](notes/023-resume-overwrite-rename-and-skip-actions.md)
- [Chapter 024: ASCII Binary and Automatic Transfer Types](notes/024-ascii-binary-and-automatic-transfer-types.md)
- [Chapter 025: Connections Speed Limits and Parallel Transfers](notes/025-connections-speed-limits-and-parallel-transfers.md)
- [Chapter 026: Transfer Settings Timeouts and Retries](notes/026-transfer-settings-timeouts-and-retries.md)
- [Chapter 027: Directory Listings Encoding and Time Zones](notes/027-directory-listings-encoding-and-time-zones.md)
- [Chapter 028: Filename Filters Hidden Files and Ignore Rules](notes/028-filename-filters-hidden-files-and-ignore-rules.md)
- [Chapter 029: File Permissions Ownership and chmod](notes/029-file-permissions-ownership-and-chmod.md)
- [Chapter 030: Symbolic Links and Special Files](notes/030-symbolic-links-and-special-files.md)
- [Chapter 031: Bookmarks and Synchronized Browsing](notes/031-bookmarks-and-synchronized-browsing.md)
- [Chapter 032: Compare Local and Remote Directories](notes/032-compare-local-and-remote-directories.md)
- [Chapter 033: Search For Files and Directories](notes/033-search-for-files-and-directories.md)
- [Chapter 034: Edit Remote Files and Safe Workflows](notes/034-edit-remote-files-and-safe-workflows.md)
- [Chapter 035: Messages Logs and Transfer Results](notes/035-messages-logs-and-transfer-results.md)
- [Chapter 036: Common Client Errors and Solutions](notes/036-common-client-errors-and-solutions.md)
- [Chapter 037: Proxies and Network Profiles](notes/037-proxies-and-network-profiles.md)
- [Chapter 038: Interface Preferences and Layout](notes/038-interface-preferences-and-layout.md)
- [Chapter 039: Back Up Migrate and Restore Client Settings](notes/039-back-up-migrate-and-restore-client-settings.md)
- [Chapter 040: Command Line and Launch Options](notes/040-command-line-and-launch-options.md)
- [Chapter 041: Automation and Batch Transfer Approaches](notes/041-automation-and-batch-transfer-approaches.md)
- [Chapter 042: Client Security and Credential Safety](notes/042-client-security-and-credential-safety.md)
- [Chapter 043: Accessibility Keyboard and Productivity Workflows](notes/043-accessibility-keyboard-and-productivity-workflows.md)
- [Chapter 044: FileZilla Product Editions and Cloud Workflows](notes/044-filezilla-product-editions-and-cloud-workflows.md)

### Part 4 — FileZilla Server administration

- [Chapter 045: FileZilla Server Overview and Use Cases](notes/045-filezilla-server-overview-and-use-cases.md)
- [Chapter 046: Install FileZilla Server](notes/046-install-filezilla-server.md)
- [Chapter 047: Server Components and Administration Interface](notes/047-server-components-and-administration-interface.md)
- [Chapter 048: Initial Server Setup and Listening Ports](notes/048-initial-server-setup-and-listening-ports.md)
- [Chapter 049: Create Users and Groups](notes/049-create-users-and-groups.md)
- [Chapter 050: Shared Folders and Access Permissions](notes/050-shared-folders-and-access-permissions.md)
- [Chapter 051: Server Protocols and FTP FTPS Support](notes/051-server-protocols-and-ftp-ftps-support.md)
- [Chapter 052: Configure Server TLS and Certificates](notes/052-configure-server-tls-and-certificates.md)
- [Chapter 053: Server Passive Mode and Port Ranges](notes/053-server-passive-mode-and-port-ranges.md)
- [Chapter 054: Server Firewall Router and NAT Configuration](notes/054-server-firewall-router-and-nat-configuration.md)
- [Chapter 055: Server IP Access Controls and Connection Limits](notes/055-server-ip-access-controls-and-connection-limits.md)
- [Chapter 056: Server Logs Events and Monitoring](notes/056-server-logs-events-and-monitoring.md)
- [Chapter 057: Server Security Hardening](notes/057-server-security-hardening.md)
- [Chapter 058: Test Server Connections With A Client](notes/058-test-server-connections-with-a-client.md)
- [Chapter 059: Server Backup Restore and Migration](notes/059-server-backup-restore-and-migration.md)
- [Chapter 060: Server Updates Maintenance and Recovery](notes/060-server-updates-maintenance-and-recovery.md)
- [Chapter 061: Deploy A Small Team File Transfer Server](notes/061-deploy-a-small-team-file-transfer-server.md)
- [Chapter 062: Troubleshoot Server Connectivity and Transfers](notes/062-troubleshoot-server-connectivity-and-transfers.md)
- [Chapter 063: Verify Transfer Integrity and Completeness](notes/063-verify-transfer-integrity-and-completeness.md)
- [Chapter 064: Privacy Data Retention and Safe Sharing](notes/064-privacy-data-retention-and-safe-sharing.md)

### Part 5 — Projects, glossary, and review

- [Chapter 065: Guided Project Secure File Publishing](notes/065-guided-project-secure-file-publishing.md)
- [Chapter 066: Guided Project Build A Local Transfer Lab](notes/066-guided-project-build-a-local-transfer-lab.md)
- [Chapter 067: Capstone Secure File Transfer Workflow](notes/067-capstone-secure-file-transfer-workflow.md)
- [Chapter 068: FileZilla and File Transfer Glossary](notes/068-filezilla-and-file-transfer-glossary.md)
- [Chapter 069: Practice Exercises and Solutions](notes/069-practice-exercises-and-solutions.md)
- [Chapter 070: Final Review Quiz and Answers](notes/070-final-review-quiz-and-answers.md)
## Safe practice

Use secure protocols and verify the server’s certificate or SSH host key. Keep private keys and passwords secret. Practice with test files and staging folders; do not experiment on production data. Before overwriting or deleting remote files, confirm the destination, authorization, and recovery plan. Keep Server administration interfaces restricted to authorized administrators.

## Repository contents

- `notes/` — the 70 course chapters.
- `LICENSE` — MIT License.

FileZilla’s interface and supported settings may change between versions. When working with a real server, confirm the exact protocol, port, authentication method, permissions, and network requirements with its administrator.

## License

These learning notes are provided under the MIT License. See [LICENSE](LICENSE) for the license text.
