Updates are made in branches (e.g. `ticket/123-fy2022`) and merged to the `develop` branch via a pull request, following stakeholder and technical approval.

After updated data is uploaded (see the [maintenance documentation](https://teams.microsoft.com/_#/apps/d7958adf-f419-46fa-941b-1b946497ef84/sections/MyNotebook) for details), the release is tagged and merged to `main`.

## Finishing a release.

1. Capture the commit hash of the released code.  (This will be the most recent commit in the release branch.)
2. Create a new directory somewhere.
3. `cd <DIR>`
4. `git clone https://github.com/NCIOCPL/cgov-chart-data`
5. `cd cgov-chart-data`
6. Create a GitHub Release (uses the [hub](https://github.com/github/hub/) tool.  https://hub.github.com/)
   - `hub release create -t <COMMIT_HASH> -m "<DATE> update" <VERSION>`
   - Where:
     - `<COMMIT_HASH>` is the hash from step 1.
     - `<DATE>` is the "go live" date in human-friendly format (e.g. `August 16, 2023`)
     - `<VERSION>` is  the "go live" date in sort-friendly format (e.g. `2023-08-16`)
7. Merge commit to `main`
   1. `git checkout main`
   2. `git merge --no-ff <COMMIT_HASH> -m "Merging <VERSION> release to main"`
   3. `git push`
7. Merge commit to `develop` unless there is an active release branch; if there is an active release branch, merge there. (When the release goes, it will get into `develop`!)
   1. `git checkout develop`
   2. `git merge --no-ff <COMMIT_HASH> -m "Merging <VERSION> release to develop"`
   3. `git push`
8. Remove the release branch.
9. Update the release notes in GitHub.

