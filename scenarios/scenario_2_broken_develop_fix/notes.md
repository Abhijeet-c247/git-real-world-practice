## Scenario 2: Broken Code in Develop

### Problem
A bad commit was merged into a shared branch and broke the build.

### Wrong Solutions
- git reset --hard
- git push --force

### Correct Solution
- git revert

### Key Learnings
- Shared branches must preserve history
- Revert is safe and auditable
- VS Code Git Graph makes revert easy
