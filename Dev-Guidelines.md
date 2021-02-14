**Note:** Until the MVP launch, there will be no commits to `master`.

All pull requests will be merged into `develop`. Pull requests will be rebased and merged.

All feature branches should take the form of `feature/issue-X` where `X` is the issue number in GitHub.

All commit messages should take the form of `#X: Implement XYZ.` where `X` is the issue number in GitHub. Commit messages should be complete sentences and provide a brief description of the change.

## Release Checklist
- [ ] Open a PR with the staged work.
- [ ] Run Optimize imports
- [ ] Run tests
- [ ] Bump version number
- [ ] Merge PR
- [ ] Build phar
- [ ] Create release (and attach phar)