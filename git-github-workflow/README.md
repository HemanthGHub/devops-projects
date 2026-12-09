# Git and GitHub Workflow: Python Calculator

## Objective
Build a Python calculator phase by phase using Git and GitHub.

**Project repository:** [python-calculator](https://github.com/HemanthGHub/python-calculator)

> I completed this project alone and simulated three developer roles
> using separate local clones and branches.

## Tools
Git, GitHub, GitHub Actions, VS Code, Python

## Calculator Features
- **Basic:** add, subtract, multiply, divide
- **Advanced:** power, square root, percentage, modulus
- **Scientific:** sine, cosine, tangent, logarithms, factorial
- **History:** successful calculations from the current session

## Phases
| Pull request | Work | Branch |
|---|---|---|
| #1 | Basic operations | `feature/basic-ops` |
| #2 | Advanced operations | `feature/advanced-ops` |
| #3 | Scientific functions and merge conflict | `feature/scientific` |
| #5 | History and `.gitignore` (closed Issue #4) | `feature/history` |
| #6 | Unit tests and CI workflow | `feature/tests-ci` |
| #7 | Project documentation | `docs/readme` |

## What I Did
- Developed features on separate branches and merged them through pull requests
- Resolved a merge conflict in `calculator.py`
- Used an Issue to plan the history feature
- Added 6 unit tests and a GitHub Actions workflow
- Protected `main` with a required test check
- Published release v1.0.0
- Ran the tests and opened the calculator from a fresh clone

## Problems and Fixes
| Problem | Fix |
|---|---|
| A commit showed another GitHub account because of a wrong Git email | Set my GitHub noreply email, amended the commit and used `--force-with-lease` on my feature branch |
| Two branches changed the same lines in `calculator.py` | Combined both versions, tested and committed the result |
| `git add` could not find the workflow file | Placed `tests.yml` in the repository's `.github/workflows` folder |

## What I Learned
- How to use branches and pull requests for each feature
- How to read and resolve merge conflict markers
- How automated checks and branch protection guard `main`

## Screenshots

### Pull Requests and Merging
![Merged pull request for advanced operations](01-pull-request-merged.png)

### Merge Conflict
![GitHub cannot merge automatically](02-cannot-auto-merge.png)
![Conflict markers in calculator.py](03-conflict-markers.png)
![Conflict resolution commit and merged pull request](04-conflict-resolved.png)

### Issue Tracking
![History pull request linked to Issue 4](05-pr-linked-to-issue.png)
![Closed issue](06-issue-closed.png)

### Testing and CI
![Six tests passing locally](07-local-tests.png)
![Successful GitHub Actions run](08-actions-passed.png)

### Branch Protection
![Branch protection rule for main](09-branch-rule.png)
![Merge blocked while the required check runs](10-required-check.png)

### Release and Final Check
![Release v1.0.0](11-release.png)
![Tests and calculator menu in a fresh clone](12-final-run.png)
