## Scenario 3: Hotfix in Production

### Problem
Critical bug found in production while develop had unfinished features.

### Solution
- Create hotfix branch from main
- Fix bug
- Merge into main and develop
- Tag the release

### Key Learnings
- Never deploy develop directly
- Hotfix branches isolate production fixes
- Tags help with rollback and auditing
