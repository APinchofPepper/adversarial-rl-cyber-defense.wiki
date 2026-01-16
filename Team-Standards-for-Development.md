# Team Standards for Development
Last updated: Jan 15, 2026
Owner: Jack Mustonen

This is a solo project, but I am using team style standards so that the project is easy to understand and hand off later.

## Communication
- Updates go in the task board
- Any major decisions get added to the Decision Log page

## Coding standards
- Python
- Format: Black
- Keep functions small, readable and organized
- Keep comments short and focused on the "Why"

## Testing Plan
Not a huge formal test suite, but minimum checks:
- Env resets without crashing
- Env step() runs for full episodes
- Training script can run at least one thousand steps without errors
How to run basic checks:
`python -m training.train_defender`
`python -m evaluation.run_eval`

## Branching and Releases
- main = stable
- feature/... branches for big changes
- At the end of each sprint: tag a release like v0.1-sprint1

## Code Review
- Small commits
- Reread all code before merging to main

## CI/CD
- GitHub Actions runs lint and basic "can run it" check
