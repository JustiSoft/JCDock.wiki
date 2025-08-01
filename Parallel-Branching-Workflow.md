# Parallel Branching Workflow for JCDock Wiki

[← Back to Home](Home)

This document describes the workflow for maintaining parallel branches between the main JCDock repository and its wiki repository.

## Overview

The JCDock project maintains synchronized development branches across two repositories:
- **Main Repository**: `JustiSoft/JCDock` - Contains the source code
- **Wiki Repository**: `JustiSoft/JCDock.wiki` - Contains the documentation

## Branch Synchronization Strategy

### 1. Creating Development Branches

When starting work on a new feature branch in the main repository:

```bash
# In main repository
cd D:\scripts\JCDock
git checkout -b feature-branch-name
# Make your code changes...

# In wiki repository
cd D:\scripts\JCDock\wiki
git checkout -b feature-branch-name
# Update documentation to match code changes...
```

### 2. Parallel Development

- **Code changes** go in the main repository branch
- **Documentation changes** go in the corresponding wiki branch
- Keep both branches synchronized with your development progress
- Commit frequently to both repositories

### 3. Merging Process

When ready to merge your feature:

```bash
# 1. First merge the main repository
cd D:\scripts\JCDock
git checkout master
git merge feature-branch-name
git push origin master

# 2. Then merge the wiki repository
cd D:\scripts\JCDock\wiki
git checkout master
git merge feature-branch-name
git push origin master

# 3. Clean up branches
git branch -d feature-branch-name
git push origin --delete feature-branch-name
```

## Current Development Example

The `persistence-improvements` branch demonstrates this workflow:

- **Main repo branch**: Contains code for MainDockWindow elimination, layout serialization fixes, performance optimizations
- **Wiki branch**: Contains updated documentation reflecting these changes

## Benefits

1. **Version Alignment**: Documentation always matches the code state for each branch
2. **Review Isolation**: Changes can be reviewed independently before merging
3. **Rollback Safety**: Can revert both code and docs together if needed
4. **Clear History**: Git history shows parallel development of features and docs

## Best Practices

- Always create wiki branches when creating code branches
- Update documentation as you develop, not just at the end
- Use descriptive commit messages in both repositories
- Test documentation accuracy before merging
- Merge both repositories together to maintain synchronization

## Alternative: Automated Sync

For simpler workflows, consider using GitHub Actions to automatically sync documentation:
- [Bi-directional Wiki Sync Action](https://github.com/marketplace/actions/bi-directional-wiki-sync-action)
- [Sync Wiki to Branch Action](https://github.com/marketplace/actions/sync-wiki-to-a-branch)

However, manual parallel branching provides more control over when documentation changes are published.