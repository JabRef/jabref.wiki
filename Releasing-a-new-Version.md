# How to release a new version

## Ensure that all tests are green

1. Execute test locally to ensure everything (especially the fetchers) is working
2. MathSciNet and zbNet may fail (Discussion at https://github.com/JabRef/jabref/issues/3854).

## Prepare project files

> Hint: You can work on a branch `master-release`. This will trigger the [GitVersion](https://gitversion.net/docs/) tool, but not indicate a real release. After JabRef works fine, you can push to `master`.

1. Update Journal Abbreviation List

    - Frozen until <https://github.com/JabRef/jabref/pull/5749> is solved.
    - Have <https://github.com/JabRef/abbrv.jabref.org> checked out out at .
    - Have JabRef checked out at `../jabref`
    - `git pull`
    - ̀`./combine_journal_lists.py ../jabref/src/main/resources/journals/journalList.csv journals/*.csv`

2. Update `external-libraries.txt`

3. Update `AUTHORS` file

    - `scripts/generate-authors.sh`
    - Commit changes and update `.mailmap` if necessary.
      - Use `git log | grep -A 15 -B 1 USERNAME` for searching the commit of an unknown user.
        Try to follow the GitHub user account for user names.
        In case it is just an additional email address, one can also add a `grep -v` statement to `generate-authors`.

4. `CHANGELOG.md`

    - Change version from `[Unreleased]` to `[5.1] – 2020-08-25`.
    - At the very end of the file:  
      `[5.1]: https://github.com/JabRef/jabref/compare/v5.0...v5.1`

5. `GitVersion.yml`:

   - No changes required except if there have been alpha / beta releases, or this release is a pre-release.
   - In this case, the `tag` and the `pre-release-weight` have to be changed according to:

     | New release | `tag`   | `pre-release-weight` |
     |-------------|---------|----------------------|
     | alpha       | `alpha` | `15000`              |
     | beta        | `beta`  | `30000`              |
     | stable      | `''`    | `50000`              |

     Reason: we need to have an always increasing build number

6. Create a release commit

    - `git commit -m "Release v5.1"`

## Do Release

1. `git tag v5.1`
2. `git push origin v5.1` - to push the newly created tag
3. `git push origin` - to push the `master` branch with the state of the tag -- this is important as the "Deployment" workflow has to be run on the `master` branch with the tag `v5.1`
4. Quickly add a new commit (maybe as indicated at "Prepare for next version" below)
5. `git push origin` - to push the `master` branch -- an updated master branch is important for the build of `master` with state of the tag succeeds.
6. Download binaries from GitHub Actions

(Maybe the master branch has to be pushed with the same state as `v5.1`. Needs to be checked at next release)

## Test Release

1. At least, quickly check if contents in __Help - About JabRef__ are properly replaced.

## Release to Ubuntu Store

1. In case everything works fine, push master (having the tag)
2. Then, GitHub actions builds the `snap` file.
3. Wait until GitHub actions succeeds.
4. Go to <https://dashboard.snapcraft.io/dev/snaps/7999/> and release the master branch version

## Prepare for next version

1. `CHANGELOG.md`

    - At the beginning of the file:

      ```md
      ## [Unreleased]
     
      ### Added

      ### Changed

      ### Fixed

      ### Removed


      ```

      <s>The 50 empty lines are required to cause conflicts for pull requests not being merged before the release, but affecting the CHANGELOG.</s> No empty lines are possible any more as the diff algorithm is very smart

    - At the very end of the file:  
      `[Unreleased]: https://github.com/JabRef/jabref/compare/v5.1...HEAD`

2. After a stable release, set `pre-release-weight` in `GitVersion.yml` back to `0`.
3. Commit the changes for the new dev cycle  

    - `git commit -m "Show development information"`  
    - `git push origin master`  

## Publish Binaries

1. FossHub (via developer account)

    - It is very important to do that **BEFORE** GitHub, because of the auto update feature.
    - Use tools/wget
      - point to the binaries at the build artifacts of CircleCI (the ones at https://builds.jabref.org/ also work)
      - After the upload: adjust them under "files".
    - (currently not working) Semi-automatic upload (see Tools - JSON on FossHub)
      - adapt `upload-to-fosshub.json`
      - POST it to <https://www.fosshub.com/JSTools/uploadJson>
    - Manual upload:
      - For each file:
        - "Add File"
        - Type: Select fitting type. E.g., "Windows Installer (32 bit)"
        - Version: `v3.4`
        - Drag file

2. GitHub  

    - [Create new release](https://github.com/JabRef/jabref/releases) based on tag.
    - Upload binaries to GitHub release page. 

## Spread the word

1. Add news text to the GitHub release
2. Write a blog entry
3. Follow https://github.com/JabRef/jabref/wiki/Information-update-after-a-release/
