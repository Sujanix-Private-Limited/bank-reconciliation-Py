# Release checklist

Copy this list into the release record in the project folder and fill in names and actual dates.

| No | Step | Who | Name | Date done |
|---|---|---|---|---|
| 1 | Set the new version in `app/__init__.py` and write `docs/releases/vX.Y.Z.md`, in one pull request | Developer | | |
| 2 | Review and merge the pull request; CI on `main` is green | Second developer | | |
| 3 | Complete the release audit | SQA | | |
| 4 | Approve the release, by email | Project Manager | | |
| 5 | Tag `main`: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`, then `git push origin vX.Y.Z` | Developer | | |
| 6 | Check that the Release run passed and that the release has `build-record.txt`, `build-log.txt` and `test-results.zip` | Developer | | |
| 7 | Save those three files and the approval email in the project folder, under `06. Deployment/Releases/vX.Y.Z/` | Project Manager | | |
| 8 | Deploy to production, then run the smoke test | Developer | | |

## Rules

- Records carry the date the work was done. Do not backdate or move a tag.
- If a Release run fails, fix the cause and release the next version number. Keep the failed run.
- This repository is public, so its logs and releases are too. Keep real bank data and passwords out of tests and release notes.

To try the process without publishing, open **Actions > Release > Run workflow**. It makes the same build record, marked as a demo.
