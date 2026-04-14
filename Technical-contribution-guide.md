## Table of contents

- [Getting started](#getting-started)
- [Community contributors (not part of Exygy, Google, or a Civic Entity)](#community-contributors-not-part-of-exygy-google-or-a-civic-entity)
- [Issue tracking](#issue-tracking)
- [Git workflows](#git-workflows)
- [Commit signing](#commit-signing)
- [Pull requests](#pull-requests)
	- [Creating a pull request](#creating-a-pull-request)
	- [Reviewing a pull request](#reviewing-a-pull-request)
- [Workflow tips](#workflow-tips)
- [Getting up to speed](#getting-up-to-speed)
- [Technical Design Reviews](#technical-design-reviews)
- [Community Contributor Stewards](#community-contributor-stewards)


## Getting started

This is a guide for making technical contributions to CiviForm.

If you haven't already, please **read our** [**code of conduct**](https://github.com/civiform/civiform/blob/main/code\_of\_conduct.md)**.**

Join the conversation in the [CiviForm Slack workspace](https://app.slack.com/client/T01Q6PJQAES/C01R3BWAL1E). Channels relevant to engineering are prepended with `#eng-`.

>To join the fun, search for channels prepended with `#fun-` :smile:

To set up your environment and learn how to run a local CiviForm server and tests, see [Getting started.](https://github.com/civiform/civiform/wiki/Getting-started)

<!--- 
HEY YOU!!! Yes you!

If you update this header you need to update the link in .github/workflows/contributor_response.yml
-->
## Community contributors (not part of Exygy, Google, or a Civic Entity)

We are not currently accepting community contributors. If you've contributed in the past, and would like to again, please send a message in the #community-contributors Slack channel.

## Issue tracking

Development tasks are managed in the [GitHub issues](https://github.com/civiform/civiform/issues) for this repository. When you begin working on an issue, please self-assign it to indicate you're beginning work to avoid duplicate effort. 

Please coordinate your work with Rocky and Shreya to assist in coordination of work across teams. A ping in the [Civiform Slack](https://join.slack.com/t/civiform/shared\_invite/zt-niap7ys1-RAICICUpDJfjpizjyjBr7Q) would be appreciated.

If you're just getting started, check out issues labeled with [Good First Issue](https://github.com/civiform/civiform/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22). Also check out issues in the [next milestone](https://github.com/civiform/civiform/milestones?direction=asc\&sort=due\_date\&state=open) so you can work on the highest-priority tasks.

## Git workflows

### Command line

To start working on a change, get the latest state from the github repository into your main branch then create a new local development branch:

```sh
# Switches to your main branch, which is used for syncing only and checks that you are indeed on the main branch.
git checkout main
git branch

# Downloads any commits from the github repository that your local repository does not have.
git fetch origin

# Creates a new local branch `your_username/dev-branch-description`.
# The repository file contents are set to the same as the github repository's main branch.
git checkout -b your_username/dev-branch-description origin/main
```

When you make a change, the change initially is 'unstaged'. To package a change into a commit you need to instruct git to 'stage' the change. See [this guide](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository) for details on staged vs unstaged changes.

```sh
# Shows what branch you are on and what files you have modified. All changes will start as unstaged.
git status

# Stage changes for a commit.
#
# The add command supports many ways to specify what changes to stage. To stage only certain changes, use:
git add -- path/to/file/1 path/to/file/2

# To interactively choose what changes to stage, use:
git add --patch

# To stage all changes:
git add .
```

Once some changes are staged, you can create a commit that packages them together with a description:

```
# Double-check only the desired changes are staged.
git status

# Create a new commit packaging the staged changes with the description `My change`.
git commit --message 'My change'
```

When you are ready to have your commits reviewed, create a branch on the github repository that corresponds to your local branch:

```sh
git push --set-upstream origin your_username/dev-branch-description
```
This will push it to a new branch on the civiform repo, or on your fork if you're an community contributor.

If you need to make any changes before merging into main, first get any new commits from the github repository and merge them into your local branch:

```sh
git pull
```

Make the desired changes.  Then stage and package them into another commit:

```sh
git status
git add .
git commit --message 'My updates'
```

Re-push your local branch to the github repository:

```sh
git push
```
### GitHub Desktop

This is a stand alone UI that is installed from https://desktop.github.com/

#### Add your repository (Needs updating for community contributors)

1. In the upper left click Current Repository.
2. Selected Add -> Add Existing Repository...
3. Navigate to the /civiform directory for your repository and select it.

#### Create a new branch

For each PR you create you'll want to make a new branch.

1. In the upper middle click Current Branch
2. Click New Branch
3. Type in a name for the branch. Branches are unique across the project repo so, prefixing it with you userid and being specific to the PR will help prevent conflicts with others.
4. Base your branch off of main in most cases.

#### Locally Commit changes

As you change files they will appear in the "changed files" section on the left, both edited and added one.

1. Select the files you want to commit locally with the checkboxes
2. Type a Summary and optional description
3. Click commit

You can do this many times as you work and want to commit where you are.

Note: Try to be careful and only commit the files you mean to.  Until you Push your local commits (below) you can try to uncommit, however it's success is not always gauranteed.

#### Push changes to GitHub

1. In the upper right section click Push Origin

Your changes are now available to be added to a PR in GitHub as outlined below.  You can commit and push as much as desired.

#### Sync your repo and branch with main

As others merge in new code you may want or need to update your local repo and branches to also contain them.

Update your main
1. Change the current branch to your main
2. From the menu do Repository -> Pull

Update your branch from your main
1. Change the current branch to the branch you're working in
2. From the menu do Branch -> Update from Main

If you're editing files that others have merged changes to you may need to resolve the merge conflicts.  The tool will let you select each file and manually resolve the conflict.  Look for the <<<< and >>> sections indicating your changes and the main repos and decide what your PR should have.

## Commit Signing

Setting up your Git client and GitHub account to sign each of your commits is required to contribute to the project. Your PR will be unable to be merged if it contains any unsigned commits. This feature signs each of your commits with a key that belongs to you. GitHub verifies this signature to ensure that the commit really did come from you. If, for example, your account was compromised, or a GitHub Personal Access Token tied to your account was used to push commits under your name, they would not be signed with your personal key. This allows us to detect and potentially block account compromises.

For more details, see the [GitHub docs about signing commits](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

### Setting it up in GitHub

The easiest way to implement this is to use the SSH key you already use to access GitHub, and have it do double duty to sign your commits as well. To do this:

1. In your GitHub account settings, go to the `SSH and GPG keys` item in the left nav. You should see your existing SSH authentication key.

![signing1](https://github.com/user-attachments/assets/80df2a56-9a8d-44c0-9921-ad79bfee7528)

If you recall when you set this up, you paste in the public key that was created when you created the key originally. For example, in my `~/.ssh` directory, I have `id_rsa-github` which is my private key, and `id_rsa-github.pub`, which is the public key. These might also be called `id_ecdsa` and `id_ecdsa.pub` or `id_ed25519` and `id_ed25519.pub` respectively.

Click `New SSH key`, then paste in the contents of your public key. For `Key type`, select `Signing Key`. Then click `Add SSH key`.

![image](https://github.com/user-attachments/assets/29dc6fc3-a095-4f2b-86ec-80cd11a5a5b2)

You should now see the key with the same `SHA256` hash as both an authentication key as well as a signing key.

![signing2](https://github.com/user-attachments/assets/1dee1478-57bb-4573-9b15-b56cd9df3555)

#### Optional

* You may use a separate key if you wish. If you do so, follow the instructions below, but replace the key file with your other key.
* If you like, you can turn on `Vigilant mode`. For any commits of yours that are not signed, it will show and `Unverified` flag. This makes it visually easier to recognize if there are any unexpected commits from your account. However, every commit you made before setting this up will be shown as `Unverified`, so you may or may not be interested in doing this.

### Setting it up with your git client

Run the following commands:
```
git config --global user.signingKey <path/to/key.pub>
git config --global gpg.format ssh
git config --global commit.gpgsign true
```

This will allow git to sign every commit for you without having to provide the `-S` flag to `git commit`.

Once this is complete, every signed commit you generate should have a `Verified` tag on it.

![image](https://github.com/user-attachments/assets/ae9f4e25-7e0f-47a8-9166-404f87c39958)

### Setting it up with Github Codespaces

See the [Github docs on enabling GPG verification](https://docs.github.com/en/codespaces/managing-your-codespaces/managing-gpg-verification-for-github-codespaces#enabling-or-disabling-gpg-verification).


## Pull Requests

### Creating a pull request
When you're ready to have your code reviewed, open a pull request. After pushing a new branch there should be a "Compare & pull request" button on the github repository. Alternatively, go to the [new pull request](https://github.com/civiform/civiform/compare) page in github. If you are an community contributor, you will need to use the `new pull request` button on your fork, with the `civiform/civiform` repository as the base.

1. Open a draft PR
3. Ensure your PR follows the [code quality](#code-quality) and [pull request description](#pull-request-description) guidelines
4. Add the [relevant labels](#adding-appropriate-labels)
5. Mark PR as [ready for review](#Marking-a-pull-request-as-ready-for-review)
6. [Add reviewer(s)](#adding-reviewers).
7. (civiform staff) Tag the reviewer(s) in a message in the #eng-pull-request-discuss Slack channel. When you post your PR in #eng-pull-request-discuss make sure to indicate who is the primary and who is the FYI reviewer. For example:
`@reviewer (fyi: @fyi-reviewer) here is my pr: <link to pr>`

We want to generally follow the best practices in [these code author recommendation pages](https://google.github.io/eng-practices/review/developer/). We don't require strict adherence to them, but use these practices as inspiration when writing PRs.
#### Code Quality
- When possible, create [small PRs](https://google.github.io/eng-practices/review/developer/small-cls.html) that are focused on one self-contained change. This speeds up the review process and submission process.
- Create unit and browser tests to ensure code coverage
- `bin/fmt` is a local command that keeps code formatting standardized. The pipeline will fail if the code in a PR is not formatted corrected
- Manual testing should ideally be performed with both Chrome and Firefox if your PR includes a front-end change. Note that some accessibility functionality, such as tabbing through buttons, may not work on Firefox.
- Disclose in the PR is any of the code was written by AI

#### Pull Request Description
- Ensure the PR references the relevant issue it relates to in the PR comment. At the bottom of the PR template is a place to add "Fixes #X" which will link your PR to the issue and close it once the PR is merged.
- Remove Checkbox sections from the PR template that don't apply (EG The Database section if there's no Database change). For the remaining relevant sections check all boxes that you actually do and leave those you do not. Reviewers will double check what is unchecked makes sense given the PR."
- If appropriate, add instructions in PR comments for reviewers on how to manually test it.
- You can also add screenshots (mac keyboard shortcut: `cmd+shift+4`) or a screen recording (mac keyboard shortcut: `cmd+shift+5`) to demo the expected behavior.

#### Adding appropriate labels
Labels determine where information about changes shows up in our release notes. It's very important to label your PRs correctly to ensure we are sharing accurate information with stakeholders. Each PR should only be tagged with one label. See below for a description of available labels and when to apply them.

- `feature`: This label should only be used for PRs that enable a feature for use in production environments. This label should not be used for features that are behind a feature flag.
- `enhancement`: This label should be used for minor improvements to existing features that are available for use in production.
- `bug`: This label should be used for bug fixes that affect productions features.
- `under-development`: This label should be used for PRs related to any work that is behind a feature flag and not yet available for use in production.
- `dependencies`: This label should only be used for dependency updates.
- `infrastructure`: This label should be used for deployment tool-specific or infrastructure-specific (read: dev tooling) changes. PRs labeled with `infrastructure` are removed from the release notes.
- `ignore-for-release`: This label removes any mention of the PR from the release notes and should only be used for minor changes that have no impact on app functionality (for example adding tests, changes to github templates or actions, etc.).
- `database`: This label should be used for PRs that include database evolutions.

#### Marking a pull request as ready for review
- Before requesting review, all PR checks should be passing
- If you have received comments and need a re-review, press the "re-request review" button (the "arrows pointing in a circle" icon next to the reviewer's name in the Reviewers section on the Conversation tab) when you've fixed all the things mentioned in the comments and are ready for the reviewer to re-review. You can also tag them in slack.
- After receiving a review, resolve any minor, non-blocking comments. Blocking comments should only be resolved by the reviewer.

#### Adding Reviewers

##### Community Contributors
In a comment on your PR, ping [`@civiform/community-contributor-stewards`](#community-contributor-stewards) to review your PR.

##### CiviForm staff

You can select the reviewer you feel most has context on your PR. If you want a round robin review, add `civiform/developers` as a reviewer and a team member will be chosen. To select a random admin reviewer, add `civiform/eng-admin` as a reviewer on your PR. More details on [how to add roundrobin reviews here](https://docs.github.com/en/organizations/organizing-members-into-teams/managing-code-review-settings-for-your-team). Alternatively, you may use one of the subsystem groups to get a domain expert to review. Currently, these are:
- `civiform/deployment-system`

The teams can be viewed by expanding the `Teams` dropdown under `Developers` at [https://github.com/orgs/civiform/teams](https://github.com/orgs/civiform/teams). If you are a member of the `civiform` GitHub organization, feel free to add yourself to any focus areas you would like to conduct reviews for.

_How many reviewers should I tag?_

Tag two primary reviewers (at least one admin) if any of the following apply:
- Your PR includes a database change
- Your PR includes a durable job change

Tag one primary reviewer and one FYI reviewer if any of the following apply:
- Your PR includes functionality changes
- Note: If the PR author or primary reviewer is an admin, FYI reviewer is not necessary.
- Note: Unless your FYI reviewer lets you know otherwise, you do not need to wait for their approval before merging your PR.

Tag one reviewer if:
- Your PR is a trivial change and doesn't fall into one of the categories above

_Who is an Admin reviewer?_

Admin reviewers are any full time engineers working for Exygy or Google.org.

_Why do we care about tagging an Admin reviewer?_

CiviForm regularly has people rolling on and off the project. Tagging Admin reviewers ensures people with the most context can scan for potential problems that might not be obvious to newer people. Additionally, it provides important continuity of knowledge and makes work handoff easier.

### Reviewing a pull request
If you are tagged as a primary reviewer, aim to turnaround the PR [as soon as you've reached a natural stopping point](https://google.github.io/eng-practices/review/reviewer/speed.html#fast). If that's not possible, aim for a turnaround time of at most 24 hours. Responding to any subsequent changes to your comments should be a priority and addressed ASAP.

1. React to the slack message in #eng-pull-request-discuss with :eyes: to acknowledge the PR
2. Review the PR following the [review guidelines](#Review-Guidlines) and using [conventional comments](#code-comments)
4. Once the PR is approved, react to the same slack message with :white_check_mark:

If you are tagged as an FYI reviewer, it is up to your discretion how much you review the PR. You should at least read the description so you are aware of what the change is. If you want to do a more in depth review, make sure to let the PR author know that they should hold off on merging until you have fully reviewed. Do not approve a PR unless you do an in-depth review.

We want to generally follow the best practices in [these code reviewer recommendation pages](https://google.github.io/eng-practices/review/reviewer/). We don't require strict adherence to them, but use these practices as inspiration when reviewing PRs.

#### Review Guidelines
- When reviewing, always come with curiosity and aim to understand what the PR is trying to do
- As the reviewer, try to confirm the PR achieves what it's trying to do, has sufficient testing, and is an improvement to the code base
- Manually testing the PR is up to your discretion as the reviewer
- Resolve blocking comments after re-reviewing. Minor, non-blocking comments should be resolved by the implementer
#### Code Comments
- It's easy for the intention of code review comments to be unclear or get misinterpreted. To help with communication, reviewers are encouraged to use [conventional comments](https://conventionalcomments.org) and explicitly indicate that comments are `(blocking)`, where the discussion must be resolved for PR to be merged, or `(non-blocking)` where resolving the discussion is optional for the implementer. There are browser extensions to make using conventional comments easier, like [this one](https://chromewebstore.google.com/detail/conventional-comments/pagggmojbbphjnpcjeeniigdkglamffk?hl=en)
- Commenting on code style, such as when leaving a `(nitpick)` conventional comment, is up to the discretion of the reviewer, and can be helpful when reviewing a PR for someone that is new to the code base

## Workflow tips

### Provide comments concisely

There are two ways to leave comments (whether giving or replying), and two interfaces to reply to a PR review request.  

The `Discussions` tab will only let you apply single comments and replies that each generate an email.

The `Files` tab, will allow you to do the above as well "Start a review" when you leave your first comment.  All subsequent comments in the `Files` tab will be batched into the review.  When you're done reviewing them you can then publish them all with `Review Changes` in the upper right.

It's recommended that you batch comments this way to reduce email noise, provide a clear review, as well let you edit/delete comments before sending.

### View changes since your last review

You can view only changes since your last Review (using `Review Changes` above)

As you're reviewing files, you can checkmark that you're done with the changes in it by clicking the checkbox to the far right of the file name.

When you publish your review the checkbox state will be remembered.

When new commits occur you can see only those changes by finding `Changes from all commits` just below the PR name, selecting `all commits` and clicking `Show changes since your last review`


GitHub kinda lets you do this ad hoc, but the UI is hard to use and it doesn't track where you left off if you're doing multiple review rounds.

### Incrementally see your own PR changes

You can do Tip #2 on your own PRs through the same process of selection the check box and publishing a Review.  You can just do a "comment" review and give a perfunctory comment of "Baselining for review"

### "Stack" PRs

While we do not currently support a third party framework for stacking PRs, we have some recommended git workflows to allow you to work on additional changes on top of a PR that is already up for review:
1. Make sure the branch associated with your PR (we’ll call this “Branch 1”) is up to date with main by running:
```sh
git checkout main
git pull
git checkout branch-1
git merge main
```
2. From Branch 1, checkout a new branch (we’ll call this “Branch 2”)
```sh
git checkout -b branch-2
```
3. Run `git log` on Branch 2 to confirm you have the most recent commits from main + the commits from Branch 1
4. Work on Branch 2 like normal
    - Tip: If you don’t care about your commit history, it will make your life easier later to keep all your changes under one commit. After your first commit, you can use `git commit --amend` to continue updating the same commit.
    - Tip: Avoid rebasing on or merging main to Branch 2 — it can mess with your commit history and make things more difficult later on. Also avoid rebasing on or merging any changes you make to Branch 1 if you can.
5. After your Branch 1 PR has been merged to main, pull it down to your local main and checkout a new branch (we’ll call this “Branch 3” from there.
```sh
git checkout main
git pull
git checkout -b branch-3
```
6. You can run git log again to make sure all the changes you expect are on Branch 3.
7. Now we need to cherry-pick the commits you want from Branch 2 over to Branch 3:
```sh
# get the relevant commit hashes from Branch 2
git checkout branch-2
git log

# copy the hashes from the oldest and newest commits that you want to move over from the list that prints out

git checkout branch-3
git cherry-pick <oldest-hash-to-include>^..<newest-hash-to-include>
```
    - Note: if you leave out the `^` in `git cherry-pick <oldest-hash-to-include>^..<newest-hash-to-include>` it will exclude the starting hash
    - If you only have one commit to move over, run `git cherry-pick <single-commit-hash>`
    - If you’re moving multiple commits, this will apply them one by one onto Branch 3.
8. Hooray you’re done! Branch 3 should only have the relevant commits on top of main.

Tip: If you regret your choices and wish you had kept all your changes to one commit, you can abort your cherry-pick and squash your commits down to one commit on Branch 2:

```sh
git cherry-pick abort
git checkout branch-2
git log

# copy the commit hash from the most recent commit that you DO NOT want to include

git rebase -i <most-recent-hash-to-exclude>
```
This will open a menu where you can decide what to do with each commit. Leave "pick" for the first commit, and update the action for all other commits to "f". This stands for "fixup" and will squash that commit into the first one and discard the commit message.

After completing your Interactive Rebase, follow the steps above to cherry-pick the single commit over to Branch 3.

## Getting up to speed

Want to get up to speed on this project? Awesome! Please see the following:

* Read the [code of conduct](https://github.com/civiform/civiform/blob/main/code\_of\_conduct.md).
* Join our [Slack workgroup](https://join.slack.com/t/civiform/shared\_invite/zt-niap7ys1-RAICICUpDJfjpizjyjBr7Q).
* Check out the [Google Drive](https://drive.google.com/corp/drive/u/0/folders/109bb32dwMPiqSaDUAyAkViXJu6KYFUkQ) containing our design docs.
* Read through the developer guide docs in the right nav. Here are some good docs to get you started:
  * [Getting started](https://github.com/civiform/civiform/wiki/Getting-started)
  * [Technology overview](https://github.com/civiform/civiform/wiki/Technology-overview)
  * [Development standards](https://github.com/civiform/civiform/wiki/Development-standards)
* Work on at least one issue tagged with [`good first issue`](https://github.com/civiform/civiform/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) before moving to others. Feel free to ask for task recommendations in Slack.
* Pair program with one of the project's main engineers. Reach out on Slack - we're happy to help!

## Technical Design Reviews

See the [Governance Processes](https://docs.civiform.us/governance-and-management/governance/governance-processes#technical-design-decisions) page for an overview of how technical design decisions are made and the process for creating a technical design document.

## Community Contributor Stewards
This group will be volunteers from the group of CiviForm developers who will review and manage issues being tackled by community contributors.

* All non-trivial PRs should have at least two reviewers from the CiviForm engineering team.
* Take extra care in reviewing these PRs to ensure they do not introduce vulnerabilities, such as XSS and SQL injection.
* When someone pings @civiform/community-contributor-stewards to have their PR reviewed, assign two people from the civiform/developers team to review it.
* Ensure the PR mentions the issue it addresses. When the PR is merged, close the issue and move the status to "Done".
