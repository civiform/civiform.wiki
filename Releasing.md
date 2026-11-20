- [Creating a new release](#creating-a-new-release)
- [Out of schedule releases](#out-of-schedule-releases)
- [Patch releases](#patch-releases)
- [Undoing a release](#undoing-a-release)

See [Upgrading to a New Release](https://docs.civiform.us/it-manual/sre-playbook/upgrading-to-a-new-release) for an overview of CiviForm release practices.

Releases are drafted by the on-call engineer during the first week of their shift on Tuesday before 12pm Pacific Time and released on Tuesday (or Wednesday if delayed) during the second week of their shift. See [Out-of-schedule releases](#out-of-schedule-releases) for information about cutting a release at other times and other ways to release hotfixes.

New releases go through a QA process that takes them from a draft state to fully published. The QA process is best-effort for official release images, and may be skipped if resources are not available.

Releases are ideally published on Tuesdays, but may be pushed to Wednesdays if QA is not available in time for a Tuesday release.

> [!IMPORTANT]
> If the release is going to be later than Wednesday EOD, email civiform-announce@googlegroups.com and civiform-technical@googlegroups.com to let admins know when to expect the next release.

## Creating a new release

### 1. Find the most recent commit that is passing CI for all staging environments:

Check the #eng-ci Slack channel for the latest successful SNAPSHOT id that was deployed in:

- Seattle Deploy with Env: staging
- AWS Staging Deploy
- AWS QA Deploy
- AWS e2e test

Extract the commit SHA from it. The SHA is the middle item in the SNAPSHOT-sha-hash ID. For example for `SNAPSHOT-fa971bb-1666156765` ID the commit SHA is `fa971bb`.

NOTE: If the last successful snapshot for ALL environments is not the most recent one, contact a Seattle software engineer to request that they deploy the release candidate to their staging environment. If changes are introduced after Monday night that should be included in the release, we'll want to [re-deploy QA](https://github.com/civiform/civiform-staging-deploy/actions/workflows/qa_deploy.yaml). To deploy a specific release candidate or snapshot to QA instead of the latest, see [How to deploy a specific version to QA](Staging#how-to-deploy-a-specific-version-to-qa).

### 2. Create a New Draft Release

Before proceding you'll need to determine the Commit SHA and the next Release number.

#### Commit SHA

This is the middle item in the SNAPSHOT-sha-hash ID from Step 1.

#### Release number

- The release version string looks like "vX.Y.Z". Previously, this followed [semver](https://semver.org/). Now, while this still looks like semver, it isn't semver. Generally, we'll always increment Y on a release and set Z to 0. If we do a patch release in order to fix a bug in the last release, we'll increment Z. See [Patch releases](#patch-releases).
- Incrementing X will only happen after discussion with the wider team, and is reserved for major changes that require IT admins to deploy the release with care (e.g. we've updated the PostgreSQL version and there's a risk of data loss if things go wrong deploying the release), or perhaps a major change in how CiviForm works.
- [Docs explanation about versioning](https://docs.civiform.us/it-manual/sre-playbook/upgrading-to-a-new-release#version-numbers)
- Review the version number from the [last release](https://github.com/civiform/civiform/releases) and determine the new release number. To see which commits are going into the release, you can compare the main branch to the last tag ([example](https://github.com/civiform/civiform/compare/v1.48.0...main)). Note that we aren't actually releasing HEAD of main, so only look at commits up to the SHA determined in step 1.
- Make sure to include the 'v' prefix.

With those values create the draft release with one of the following options.

#### Option 1: Via GitHub Actions

- [Step 1 & 2] Navigate to the [Create Release](https://github.com/civiform/civiform/actions/workflows/release.yaml) GitHub Action.
- [Step 3] Click the "Run workflow" button
  - Supply the `Commit SHA` and `Release number` values
  - Leave `Branch` as `main`. It is only changed for [patch releases](#patch-releases).
- [Step 4] Click the "Run workflow" button

![create-release](https://user-images.githubusercontent.com/195162/197020802-0d9ba335-f31d-4e79-944b-d79c2f9796f9.png)

#### Option 2: Manually

Setup:

- Login to docker. If you're an Exygy employee, login as the `civiformexygy` user. Otherwise, login with your DockerHub account if you're a part of the DockerHub `civiform` organization. Contact an Exygy engineer if you need to be added.
- Generate a GH access token and provide it as [documented](https://github.com/civiform/civiform/blob/main/bin/create-release#L14).

When ready run [create-release](https://github.com/civiform/civiform/blob/main/bin/create-release) script:

```shell
bin/create-release SHA vNumber [--branch BRANCH]
```

`--branch` defaults to `main` and is only needed for [patch releases](#patch-releases).

If the script fails due to missing `requests` library. Try the following:

```shell
python3 -m ensurepip
pip3 install requests --user
```

The release script will then:

1. Validates the commit SHA is on the selected branch (`main` by default), that RELEASE_NUMBER matches the convention, and that a `SNAPSHOT-` or `RELEASE-` image exists on Docker Hub for the commit. Versions from `main` must end in `.0`. Patch release versions from a `release/*` branch must have Z greater than 0. `DEV-` images are never promoted.
1. Tags the git commit with the release number, annotated with description that includes the email address of the release caller, and pushes it to github
1. Pulls the existing server image from Docker Hub (identified by the commit SHA), tags it with the release number and pushes it to Docker Hub
1. Calls the GitHub API to create a new draft release
1. Prints the GH URL to the draft release

### 3. Check tags

Ensure both the [civiform](https://github.com/civiform/civiform/tags) and [cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra/tags) repos and [civiform](https://hub.docker.com/r/civiform/civiform/tags) Docker are tagged appropriately after running the Create Release action.

### 4. Edit the generated draft release

If you used the GitHub action in Step 1: Navigate to [the repo's releases page](https://github.com/civiform/civiform/releases) and find the new draft release.

If you did the manual option: Follow the GitHub URL to the draft release printed at the end of the `bin/create-release` script step.

Next, edit the release notes to include the following:

- Description of fixed bugs
- Description of new features
- Database schema changes
- Other stateful changes (such as stored file key name schema)
- API version changes and deprecation notices
- New configuration values
- Infrastructure changes
- Dependency changes (for the server only) including new, removed, and version updates

Check every PR that is not Under Development for a Release Notes section, if it's present use that instead of the title.

Additionally, add a sentence or two to the top of the release notes summarizing what is in the release. It should be friendly to non-technical readers (think CiviForm and Program Admins). Feel free to use phrases like "small usability improvements" rather than listing each improvement.

> **_NOTE:_**
> When drafting the summary blurb, you can run [`bin/summarize-release-messages`](https://github.com/civiform/civiform/blob/main/bin/summarize-release-messages) locally to output PR titles, authors, and descriptions for all changes that have gone in since the latest release. This saves you the time and effort of clicking through each PR in the release to read their summaries. This script accepts an optional release version tag if you want a summary of commits since an older release.

### 5. Notify QA of the new release candidate

Message Matthew Sprenke (City of Seattle) in the `#eng-release-discussion` channel on Slack, notifying QA that a new release candidate is ready for review. Make sure to do this AFTER Seattle has deployed the release candidate to staging if it is not the most recent snapshot.

Also tag any engineers who made changes that are going out in the release so they can review the summary you wrote at the top of the release notes.

```
A new draft release vX.X.X is ready for testing. Release notes can be found here: [INSERT LINK TO GITHUB DRAFT RELEASE HERE].
Draft release is available on the following stagings:
https://civiformstage.seattle.gov/
https://qa.civiform.dev/
https://staging-aws.civiform.dev/

Please perform necessary QA checks before EOD Tuesday [INSERT DATE] PT time. If you find any issues with the release - reply to this announcement.

Folks to notify: @Matthew Sprenke
```

Wait until Matthew provides feedback on the release to proceed to step 6, do not proceed if he reports any blocking issues with the release candidate.

If Matthew is not available, recruit engineers, PMs, and other contributors to evaluate the release candidate. Direct them to specific areas of interest based on the release notes. You can also use Seattle's [QA test plan](https://docs.google.com/document/d/1vErerwCfEHydV74GrTz56xu6K0yXKYdL_a2Lq-zZj3w/edit?tab=t.0) as a guide for baseline functionality to test.

### 6. Publish the release notes and email all stakeholders

On Tuesday (or Wednesday if delayed) of your second week on call, you will publish the draft release. Make sure QA has been completed and release notes look good before publishing. Publish the draft release (click the edit button and then "Publish" at the bottom of the screen) and then email the release notes to civiform-announce@googlegroups.com and civiform-technical@googlegroups.com. Ensure the sentence or two summary you added to the release notes is also present in the emails, in addition to the link pointing to the release notes on GitHub.

## Out-of-schedule releases

### Releasing a fix for specific Governments

If you need to release a change for one or more individual Governments, you can provide them with a Docker image tag that contains your changes. A tagged image is automatically created when changes are merged to main. If you have already merged your changes, you will need to find the correct tag in our [Docker Hub](https://hub.docker.com/r/civiform/civiform/tags). The correct `SNAPSHOT` tag will have your commit hash in the middle eg: `SNAPSHOT-[your commit hash]-12345`.

If you want to release changes from a branch, you can use [this action](https://github.com/civiform/civiform/blob/main/.github/workflows/build-push-image-from-branch.yml) to build and push an image to Docker Hub from your branch. The created image will have a tag like `DEV-[your commit hash]-12345-your-branch-name`. Branches named `release/*` produce a `RELEASE-` tag instead, and only those can be promoted to a [patch release](#patch-releases).

Once you have the correct image tag, share it with the Government and instruct them to add it to their `civiform_config.sh` file (or whatever file controls the settings for their deployment) in their local copy of the `civiform-deploy` repo as the value for the `CIVIFORM_VERSION` var (eg. `export CIVIFORM_VERSION="SNAPSHOT-[your commit hash]-12345`).

> [!IMPORTANT]
> Generating and deploying a fix with a snapshot tag should _only_ be used for bug fixes (ideally only issues that have a `bug` label) for a Government that cannot wait until the next release. This should not be used for releasing or testing features.

> [!WARNING]
> If `CIVIFORM_CLOUD_DEPLOYMENT_VERSION` is set to `${CIVIFORM_VERSION}` (this is what we currently recommend people do), you will need to set this to either the last CiviForm release version, or use `latest`. Ensure it gets set back to `${CIVIFORM_VERSION}` when deploying the next release.

### Releasing a fix for everyone

Cutting an official release mid-cycle is generally discouraged and should only be done if it is a significant issue that affects all Governments using CiviForm (eg. if there is risk of data loss or exposure). If main is in a releasable state, the preference is to cut a release from the tip of main the way we normally do and bump Y.

If main already has changes that should not go out, cut a [patch release](#patch-releases) instead.

## Patch releases

A patch release ships a fix on top of an existing release without picking up anything else that has landed on main since. Patch releases keep X.Y from the release being fixed and increment Z, eg. `v3.37.1` is the first patch release of `v3.37.0`.

Patch releases are built from a `release/X.Y.Z` branch instead of main. The branch is short-lived. It exists to hold the fix while the patch release is created and is deleted once the patch release is published.

### 1. Create the patch release branch

Only admins can create `release/*` branches. Branch from the highest existing tag on the release line being patched. For the first patch release that is `vX.Y.0`, for later patch releases it is the previous `vX.Y.Z`:

```shell
git fetch origin --tags
# The vX.Y.0 is the current existing release number
git checkout -b release/X.Y.Z vX.Y.0
git push origin release/X.Y.Z
```

### 2. Land the fix on the patch release branch

Fix the bug on main first if it exists there. Then open a temporary draft PR against `release/X.Y.Z` with the cherry-pick. The draft PR is the easiest way to run all the tests at this time. If main has drifted and the cherry-pick does not apply cleanly, write an equivalent commit by hand. Only the fix goes into the patch release. No unrelated changes.

### 3. Build the patch release image

Run the [Build a server image from a branch](https://github.com/civiform/civiform/actions/workflows/build-push-image-from-branch.yml) action with `release/X.Y.Z` as the branch name. This pushes an image tagged `RELEASE-[commit hash]-12345-release-X.Y.Z` to Docker Hub.

Do this after the last commit has landed on the patch release branch. The next step finds the image by commit hash, so any commit pushed after the build will have no image and the patch release will fail.

### 4. Create the patch release draft

Run the [Create Release](https://github.com/civiform/civiform/actions/workflows/release.yaml) action with:

- `Commit SHA`: the full SHA at the head of `release/X.Y.Z`, the one you built in step 3
- `Branch`: `release/X.Y`
- `Release number`: `vX.Y.Z` with Z greater than 0. The script rejects `.0` for a patch release.
- `cloud-deploy-infra SHA`: the infra commit that matches this release line. Do not leave it as `main` if infra has changed since `vX.Y.0`, because the infra repo is tagged with this version at that SHA.

Or manually:

```shell
bin/create-release SHA vX.Y.Z --branch release/X.Y.Z
```

### 5. Review and publish the patch release

Follow steps 3 through 6 of [Creating a new release](#creating-a-new-release) with two extra checks before publishing:

- Uncheck **Set as latest release** if a newer minor release already exists. GitHub marks the newest published release as latest by default.
- Check the generated notes. GitHub picks the most recent release as the comparison base, which may be a newer minor rather than the previous patch release on this line. Fix the range by hand if so.

Deploy the patch release to staging for QA the same way as a normal release. The `RELEASE-` tag from step 3 can be used directly with `CIVIFORM_VERSION` if a Government needs it before the patch release is published.

### 6. Delete the patch release branch

Once the patch release is published, delete the branch. The tag keeps the commit, and the next patch release branches from the tag again:

```shell
git push origin --delete release/X.Y.Z
```

Do not delete the branch before the patch release is published. `bin/create-release` checks that the commit is on `origin/release/X.Y.Z` and will fail without it.

## Undoing a release

> [!WARNING]
> Do not do this if a release has already been communicated and published! This should only be done when a release is still in the draft state.

Sometimes, we find problems with a release after we've run the automation to create a release draft. If we decide we can't do a release this week, we need to undo some of the artifacts created by the release automation so that they don't collide with the release next week.

1. Go to https://github.com/civiform/civiform/releases and delete the draft release.
2. Go to https://github.com/civiform/civiform/tags and delete the release tag.
3. Go to https://github.com/civiform/cloud-deploy-infra/tags and delete the release tag.
4. Go to https://hub.docker.com/repository/docker/civiform/civiform/tags and delete the release tag. An Exygy engineer will need to do this with the `civiformexygy` account.
5. Revert the docs commit created by `civiform-github-automation` for the release at https://github.com/civiform/docs/commits/main/.
6. If this was a patch release, delete the `release/X.Y` branch as well so the next patch release attempt starts clean from the tag.
