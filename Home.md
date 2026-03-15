Welcome to the nsw-r-visualisations wiki! This is a public repository and part of the digitalnsw organisation.

## Development notes

We are "outside collaborators", with one of us an admin to the repository. The current workflow for development is to **create a fork of the repository** to your own github account, work from there (**create a branch, make changes**) and then **create a pull request (PR)** to merge changes into this repository.

### Common branch naming prefixes

Using a prefix to categorize the work helps in quickly identifying the branch's purpose and enables automation. Common prefixes include: 

 - `feature/` (or `feat/`): For developing new features or significant changes. Example: feature/add-login-page.
 - `bugfix/` (or `fix/`): For fixing a bug in the existing codebase. Example: bugfix/fix-header-bug.
 - `hotfix/`: For urgent fixes to the production environment that need to be deployed out of the normal process. Example: hotfix/security-patch.
 - `release/`: For branches preparing a new release, often for last-minute bug fixes and version number updates. Example: release/v1.2.0.
 - `chore/`: For routine maintenance tasks, such as updating documentation, dependencies, or build processes, that don't change production code behavior.
 - `docs/`: Specifically for changes to documentation (e.g., README.md files).
 - `refactor/`: For code improvements that don't add new features or fix bugs in functionality (e.g., restructuring code for better readability or performance).
