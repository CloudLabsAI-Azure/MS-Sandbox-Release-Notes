# Hyper-Velocity Legacy Modernisation with GitHub Copilot
 
Welcome to the Hyper-Velocity Legacy Modernisation with GitHub Copilot Readme.md. In this page, we will document the changes made during the last testing cycle, including updates related to the infrastructure, content, screenshots, bug fixes, and other relevant changes for the lab.
 
## Overview
 
This page contains detailed notes about the latest updates and modifications made after each testing cycle. It includes:
 
* Testing dates
* Descriptions of changes to lab infrastructure
* Updates to content or documentation
* Changes to screenshots and visuals used in the lab

`For any further details or inquiries, feel free to reach out to the CloudLabs support team.`
`Email Support: cloudlabs-support@spektrasystems.com`

# Release Notes

<details>
  <summary>2026-12-10</summary>

## Release Date: 2026-12-10

### Summary of Changes

Updated the lab content to align with the latest Microsoft product updates from Microsoft Ignite 2026 and the current Microsoft Learn documentation. The main themes are the move to the GitHub Copilot harness in VS Code, the current MCP configuration, and the latest Copilot chat and code review features.

### Infrastructure Changes

N/A

### Content Changes

- Added a "Verify GitHub Copilot" section to Getting Started and the overview, covering sign-in, the Session Target and the Ask, Agent and Plan modes in the agents dropdown.
- Updated the MCP setup in Challenge 4. The config now lives in a workspace-root `.mcp.json` with `mcpServers`, **docsServer** and `"tools": ["*"]`. Server and tool steps now use **Chat: Open Customizations**, with the old path kept as a fallback.
- Replaced the `@codebase` prompts with `#file:inventory.py` prompts and added a note on `#file` and `#codebase`.
- Updated Challenge 5 to use the blank description plus **Copilot actions > Summary** for the pull request, with Copilot Chat as the fallback and a new "What I Learned" section.
- Added optional notes and stretch tasks: **MAI Code 2**, a **Plan** step with Start Implementation, path-specific `tests.instructions.md`, **Copilot Evals** (preview), a code review request (preview), `/security-review`, and a custom agent stretch.
- Fixed the docs location in the MCP server folder and updated the GitHub MCP link.

## Validations

No changes to the validations in this update.

### Testing Notes

- **Testing Date**: Pending

### Testing Scope

Content review and update against the official Microsoft documentation. End-to-end lab testing of the updated content is pending.

---
</details>

<details>
  <summary>2026-10-01</summary>
  
## Release Date: 2026-10-01

### Summary of Changes

- Completed the lab testing for all Challenges 01 to 05 and updated the instructions.
- Updated the powershell script to align with the latest requirements.

### Infrastructure Changes

N/A

### Content Changes

- Updated the deployment script to install Python 3.11, as Bandit fails on the image's default Python 3.14.
- Added the missing lab packages (pytest-cov, pytest-mock, bandit, pbr) to the deployment script.
- Added fork, clone and Git setup steps to Getting Started.
- Removed Copilot Code Review from Challenge 05.

## Validations

N/A

### Testing Notes

- **Testing Date**: 2026-10-01

### Testing Scope 

Successfully completed end-to-end testing for the lab. Verified the complete lab workflow and updated the lab guide based on observations identified during testing to ensure a smooth learner experience.

</details>

<details>
  <summary>2026-08-10</summary>

## Release Date: 2026-08-10
 
### Summary of Changes
 
Performed end-to-end lab testing across all five challenges, with content updates and the addition of the lab code assets.
 
### Infrastructure Changes
 
N/A
 
### Content Changes
 
* Added the `codefiles` asset package containing the legacy `inventory.py` module, project dependencies, and the local MCP documentation server.
* Replaced the bundled MCP documentation server with a protocol-compliant implementation. The original was unable to complete the VS Code MCP handshake, which prevented Challenge 04 from being completed.
* Added `pbr` to `requirements.txt`. Bandit 1.7.5 imports this package at runtime but does not declare it as a dependency, causing `bandit --version` to fail on a clean environment.
* Updated Challenge 05 to use the correct Bandit suppression syntax (`# nosec` in place of `# noqa`), and revised severity references to align with the actual scan output following a successful migration.
* Added environment setup instructions to the Getting Started page covering repository clone, dependency installation, Git identity configuration, and working branch creation.
* Updated `@workspace` references to `@codebase` to align with the current Copilot Chat syntax in VS Code.
* Refined instructions across Challenges 01 to 04 for accuracy and consistency with the verified lab flow.
### Screenshot Update
 
* Added screenshots to the Getting Started page covering the GitHub account activation and sign-in flow.
### Validations
 
* No automated validations as the lab fully depends on GitHub Copilot.
### Testing Notes
 
* Testing Date: 2026-08-10
### Testing Scope
 
Successfully completed end-to-end testing of Challenges 01 through 05. All lab instructions were reviewed and validated against the observed lab flow, with content corrections applied where instructions did not match actual behaviour.

</details>