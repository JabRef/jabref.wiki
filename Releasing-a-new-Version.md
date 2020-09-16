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

2. Update `external-libraries.md`. Howto inside.
3. Update `AUTHORS` file (should not be necessary any more as we nag at a PR in case authors are added)

    - `scripts/generate-authors.sh`
    - Commit changes and update `.mailmap` if necessary.
      - Use `git log | grep -A 15 -B 1 USERNAME` for searching the commit of an unknown user.
        Try to follow the GitHub user account for user names.
        In case it is just an additional email address, one can also add a `grep -v` statement to `generate-authors`.

4. `CHANGELOG.md`

    - Change version from `[Unreleased]` to `[5.2] – 2020-10-03`.
    - At the very end of the file:  
      `[5.2]: https://github.com/JabRef/jabref/compare/v5.1...v5.2`

5. Push these changes to trigger a [Citation Style Update](https://github.com/JabRef/jabref/blob/master/.github/workflows/refresh-csl-subtrees.yml). Wait whether the master branch gets updated. Do a `git pull`.
6. `GitVersion.yml`:

   - No changes required except if there have been alpha / beta releases, or this release is a pre-release.
   - In this case, the `tag` and the `pre-release-weight` have to be changed according to:

     | New release | `tag`   | `pre-release-weight` |
     |-------------|---------|----------------------|
     | alpha       | `alpha` | `15000`              |
     | beta        | `beta`  | `30000`              |
     | stable      | `''`    | `50000`              |

     Reason: we need to have an always increasing build number

7. `snap/snapcraft.yml`. Check that `grade` is `stable` (should be)

  - `grade: stable`

8. Create a release commit

    - `git commit -m "Release v5.1"`

## Do Release

1. `git tag v5.1`
2. `git push origin v5.1` - to push the newly created tag
3. (**Do not do, because a wrong version number is generated then**) Add an empty line to `deployment.yml`. This is required for GitVersion to include the version correctly.
   The release build will run with that information! Therefore, we do NOT alter any file included in the release build.
   UPDATE 5/12/2020: With https://github.com/GitTools/GitVersion/issues/1994 being fixed now, step 3 might no longer be necessary.
   Step 4 is still necessary, because when GitHub runs GitVersion, the tag has to be present
4. `git push origin` - to push the `master` branch -- an updated master branch is important for the build of the release to succeed.
5. Wait the build to complete. DO NOT UPDATE THE `master` BRANCH.
6. Download binaries from GitHub Actions.

## Test Release

1. At least, quickly check if contents in __Help - About JabRef__ are properly replaced.

## Release to Ubuntu Store

1. Checkout new branch `snapcraft` from the tag
2. Push this branch
3. GitHub actions build the `snap` file.
4. @koppor:
  - Go to <https://snapcraft.io/jabref/releases> and release the build version to `beta`.
  - Other information is available at <https://dashboard.snapcraft.io/dev/snaps/7999/>
5. On Ubuntu `snap install --beta jabref`
6. Test whether JabRef shows the right version
7. Update the download url for the new dev versions in the [snap/snapcraft.yml](https://github.com/JabRef/jabref/blob/master/snap/snapcraft.yaml)

## Publish Binaries

1. FossHub (via developer account)

    - It is very important to do that **BEFORE** GitHub, because of the auto update feature.
    - Use tools/wget
      - point to the binaries at the build artifacts of GitHub (the ones at https://builds.jabref.org/ also work)
      - After the upload: adjust them under "files".
    - (currently not working) Semi-automatic upload (see Tools - JSON on FossHub)
      - adapt `upload-to-fosshub.json`
      - POST it to <https://www.fosshub.com/JSTools/uploadJson>
    - Manual upload:
      - For each file:
        - "Add File"
        - Type: Select fitting type. E.g., "Windows Installer (32 bit)"
        - Version: `v5.1`
        - Drag file

2. GitHub  

    - [Create new release](https://github.com/JabRef/jabref/releases) based on tag.
    - Upload binaries to GitHub release page. 

3. [WinGet](https://github.com/microsoft/winget-cli)

   - Create a new yml in https://github.com/microsoft/winget-pkgs/tree/master/manifests/JabRef/JabRef
   - Use [sha256sum](http://manpages.ubuntu.com/manpages/bionic/de/man1/sha256sum.1.html) to calculate the checksum
   - See https://github.com/microsoft/winget-pkgs/pull/505 for an example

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

    - At the very end of the file:  
      `[Unreleased]: https://github.com/JabRef/jabref/compare/v5.1...HEAD`

2. After a stable release, set `pre-release-weight` in `GitVersion.yml` back to `0`.
3. Commit the changes for the new dev cycle  

    - git commit with message: `Show development information\n\n+semver: minor`
      - `+semver: minor` to increase the version number
      - The commit must not be empty (otherwise no build is triggered)
    - `git push origin master`
4. Remove old binaries at `/var/www/builds.jabref.org/www/master` and `/var/www/builds.jabref.org/www/nightly`

## Spread the word

1. Add news text to the GitHub release
2. Write a blog entry
3. Follow https://github.com/JabRef/jabref/wiki/Information-update-after-a-release/
