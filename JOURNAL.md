# Engineering Journal

## 2026-12-24 (v3.0.0)

### Dependency Refresh to Latest and Node.js 22.12 Minimum
- **What**: Updated every direct dependency to its newest release: chalk 4.1.2 → 6.0.1, commander 14.0.3 → 15.1.0, fs-extra 11.3.4 → 11.4.1, glob 10.5.0 → 15.0.10, eslint and @eslint/js 9.39.4 → 10.x, globals 17.4.0 → 17.15.1, jest 29.7.0 → 30.5.2, lint-staged 15.5.2 → 16.4.0, prettier 3.8.1 → 3.10.3. Raised minimum Node.js from >=20.0.0 to >=22.12.0
- **Why**: Lockfile had not been refreshed since May 2026; 22 Dependabot alerts open (cross-spawn, glob, minimatch, brace-expansion), 10 packages flagged by npm audit
- **How**: Bumped exact pins, ran npm audit fix for transitive packages, added a `glob: $glob` override so Jest's nested glob 10/13 copies resolve to the patched 15.0.10. chalk 6 and commander 15 are ESM-only, so `bin/init.js` now loads chalk via `require("chalk").default` (Node's built-in require of ES modules, available from 22.12). CI matrix reduced to Node 22/24
- **Issues**: Jest's module runtime cannot require ESM-only packages below Node 24.9, so the "dependencies should load" test now loads them in a real Node process. lint-staged 17.7.1 needs Node >=22.22.1 and `engine-strict=true` refuses it on Node 22.22.0, so lint-staged stays at 16.4.0
- **Result**: 0 vulnerabilities in npm audit, `npm outdated` reports nothing, 89/89 tests pass, lint and format checks clean

---

## 2026-03-31 (v2.2.0)

### Security Hardening and CVE Patching
- **What**: Full security audit of dependency tree, patched 2 active CVEs
- **Why**: Recent supply chain attacks (Axios hijack Mar 31 2026, chalk/debug Sep 2025) prompted audit
- **How**: npm audit fix, added overrides for brace-expansion/picomatch/minimatch, pinned all deps to exact versions
- **Issues**: brace-expansion v1.1.12 (GHSA-f886-m6hf-6m8v), picomatch v2.3.1 (GHSA-3v7f-55p6-f55p, GHSA-c2c7-rcm5-vvqj)
- **Result**: 0 vulnerabilities in npm audit, all deps pinned to exact versions

### Node.js 20 Minimum Version Bump
- **What**: Raised minimum Node.js from >=18.0.0 to >=20.0.0
- **Why**: Node 18 reached EOL April 2025, security best practice
- **How**: Updated engines field, CI matrix (20/22/24), README, SECURITY.md, issue templates
- **Issues**: None, all deps already compatible with Node 20+
- **Result**: Clean upgrade, zero deprecation warnings, all tests pass

### Comprehensive Test Suite (20 to 89 tests)
- **What**: Expanded test coverage from 20 to 89 tests across 20 describe blocks
- **Why**: Existing suite only covered happy paths for init/backup/restore
- **How**: Added tests for checkup, --full, --no-analyze, --deepscan, template integrity, package.json integrity, security config, CI config, file safety, edge cases, Node.js compatibility
- **Issues**: Two initial failures (Module.wrap API, version parsing regex) fixed immediately
- **Result**: Full coverage of all CLI commands, flags, and code paths

### npm Hardening
- **What**: Enhanced .npmrc, CI audit job, Dependabot config
- **Why**: Supply chain defense best practices for npm package maintainers
- **How**: save-exact=true, audit=true, package-lock=true in .npmrc; dedicated audit CI job; daily Dependabot checks
- **Issues**: None
- **Result**: Future installs pin exact versions, every PR audited automatically

---

## 2025-01-18 (v1.1.1)

### Fixed Security Scan Prompt Logic When User Declines
- **What**: Fixed issue where security scan instruction appeared in recommended next step even when user chose "N"
- **Why**: User reported that declining security scan still showed security scan instructions in the prompt
- **How**: Added conditional logic to check if user chose security checkup and only include security scan text when appropriate
- **Issues**: None - clean implementation
- **Result**: Recommended prompt now correctly excludes security scan instruction when user declines

### Added Contributors Link to Thank You Message
- **What**: Added link to THANKS.md at the end of initialization script
- **Why**: Acknowledge contributors and make it easy for users to see who helped build the project
- **How**: Updated animateThankYou() function to include contributor message with link to THANKS.md
- **Issues**: None
- **Result**: Users now see "Made with ❤️ by our amazing contributors" with link to recognition page

---

## 2025-01-14 19:15

### Added Legal Disclaimer to README
- **What**: Added "run at your own risk" disclaimer under the safety notice section
- **Why**: Legal protection and clear user expectations
- **How**: Added standard "as is" software disclaimer with no warranty language
- **Issues**: None
- **Result**: Users clearly informed that Super Basic Studio and maintainers are not responsible for issues

---

## 2025-01-14 19:00

### Clarified README Examples vs Actual Dependencies
- **What**: Added clear labeling that Tech Stack examples are hypothetical, not Claude Conductor's deps
- **Why**: User confusion - examples looked like actual Claude Conductor dependencies
- **How**: Renamed section to "How Your Project's ARCHITECTURE.md Will Look" and added explicit notes
- **Issues**: None
- **Result**: Clear distinction that React/Express/etc are examples, Claude Conductor only uses Commander, fs-extra, glob, and chalk

---

## 2025-01-14 18:45

### Renamed Command and Added Interactive Checkup Prompt
- **What**: Changed `vuln-scan` command to `checkup` and added optional prompt during init
- **Why**: Better naming convention and improved user experience
- **How**: Updated all references from vuln-scan to checkup, added interactive prompt after initialization
- **Issues**: None
- **Result**: Users now see "Would you like Conductor to perform a security checkup?" after init

### Interactive Security Checkup Features:
- Optional prompt after framework initialization
- Clear explanation that no files will be changed
- Generates checkup prompt if user confirms
- Skipped with --yes flag for automation

---

## 2025-01-14 18:30

### Refactored Security Scanning to CLI Command
- **What**: Changed security scanning from CLAUDE.md toggle to explicit CLI command
- **Why**: User feedback - more obvious control and explicit user action required
- **How**: Added `vuln-scan` subcommand to CLI that generates Claude Code prompts
- **Issues**: None - cleaner separation of concerns
- **Result**: Users now run `npx claude-conduct vuln-scan` to generate security scan prompts

### CLI Command Structure Update
- **What**: Restructured CLI to support multiple commands (init, vuln-scan)
- **Why**: Better extensibility for future commands
- **How**: Used commander.js subcommands with init as default
- **Issues**: None
- **Result**: Clean command structure with room for growth

---

## 2025-01-14 18:15

### Security Scanning Feature Implementation
- **What**: Added optional security scanning feature to CLAUDE.md with toggle control
- **Why**: Help users identify critical security vulnerabilities without being intrusive
- **How**: Added Security Scanning section with CONDUCTOR_SECURITY_SCAN toggle (enabled/disabled)
- **Issues**: None - feature is informational only and never modifies code
- **Result**: Claude can now perform periodic security scans branded as "Conductor🪄 is scanning for vulnerabilities"

### Security Scan Checks Include:
- Exposed .env files or API keys in code
- Unsafe innerHTML usage (XSS risk)
- Missing .gitignore entries for sensitive files
- Hardcoded credentials or secrets
- Common security anti-patterns

---

## 2025-01-14 18:00

### CLAUDE.md Integration Instructions for Existing Files
- **What**: Added detection and instructions for when CLAUDE.md already exists
- **Why**: Users with existing CLAUDE.md files need to manually add journal requirements
- **How**: Modified CLI to show blue info box with instructions, updated README
- **Issues**: None - gracefully handles existing files without overwriting
- **Result**: Clear guidance for users to integrate Conductor's journal system with existing CLAUDE.md

---

## 2025-01-14 17:45

### GitHub Pages Setup and Documentation Updates
- **What**: Set up GitHub Pages for privacy/terms pages and updated documentation
- **Why**: Provide accessible legal pages and improve project documentation
- **How**: Configured docs/ directory with index.html, privacy.html, and terms.html
- **Issues**: None - pages ready for GitHub Pages activation
- **Result**: Complete static site ready for deployment via GitHub Pages settings

### Shorthand Command Fix
- **What**: Fixed CLI shorthand from `claude-c` to `claude-conduct` throughout docs
- **Why**: Incorrect shorthand would cause command not found errors for users
- **How**: Updated README.md and all references to use correct `claude-conduct` command
- **Issues**: Found typos like "claude-conductonductor" in several places
- **Result**: Consistent and correct command usage documentation

### Security Health Check Feature
- **What**: Added security vulnerability scanning to setup instructions
- **Why**: Help users identify common security issues early in development
- **How**: Updated both Option 1 and Option 2 setup prompts to include security checks
- **Issues**: None - instructions clearly state to only list issues, not fix them
- **Result**: Users now prompted to check for exposed .env files, API keys, missing .gitignore entries, etc.

### Privacy Policy URL Fix
- **What**: Fixed documentation website URL formatting in PRIVACY.md
- **Why**: Plain text URL wasn't clickable in rendered markdown
- **How**: Converted to proper markdown link format
- **Issues**: None
- **Result**: Clickable link to documentation website in privacy policy

### Journal System Clarification
- **What**: Added Journal Update Requirements section to CLAUDE.md
- **Why**: User expected automatic journal updates but system requires manual prompts
- **How**: Added clear requirements for when/how to update JOURNAL.md
- **Issues**: Journal wasn't being updated frequently enough
- **Result**: Clear guidance for maintaining development history

---

## 2025-01-14 16:00

### Initial Repository Setup
- **What**: Created claude-conductor repository with complete documentation framework
- **Why**: Establish open-source tool for AI-assisted documentation
- **How**: Set up npm package, CLI tool, and comprehensive template system
- **Issues**: None
- **Result**: Working npm package with 12 modular documentation templates

---