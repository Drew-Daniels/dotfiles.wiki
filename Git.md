# Git

## Worktree Workflow

[Inspiration](https://matklad.github.io/2024/07/25/git-worktrees.html ) 

```bash
cd ~/project/test-project

# on `main`
# Create `review` worktree for reviewing PRs & MRs
git worktree add -b review ../project-review origin/main

# Create `work` worktree for working on my own features
git worktree add -b work ../project-work origin/main

# Create `scratch` worktree for throwaway work and testing
git worktree add -b scratch ../project-scratch origin/main
```
