# Mac work preservation backup

Join the numbered archive parts in order, then extract the resulting gzip tar archive. Verify SHA256SUMS.json against each part first. The archive contains history.bundle, MANIFEST.json and worktree-specific changed files.

To restore Git history, use `git clone history.bundle recovered-project`. MANIFEST.json records all original refs, reflog commit IDs and worktree HEADs. Earlier stash entries and reflog-only commits can be recovered by creating refs for their recorded IDs after importing the bundle. Check out the relevant original worktree HEAD, then overlay that worktree's files and apply deletions listed in the manifest. Staged versus unstaged placement is not recreated automatically.

Original source repositories and their indexes were not modified. Exclusions are listed in the manifest. This backup does not authorize deletion of excluded data.
