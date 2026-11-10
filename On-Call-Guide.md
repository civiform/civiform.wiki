### Table of Contents

- [Onboarding](#onboarding)
  - [Join the GitHub repo](#join-the-github-repo)
  - [Ensure you have visibility into comms](#ensure-you-have-visibility-into-comms)
- [On-call responsibilities](#on-call-responsibilities)
  - [Downstream production incident support](#downstream-production-incident-support)
    - [Tracking incidents](#tracking-incidents)
  - [Handling a vulnerability report](#handling-a-vulnerability-report)
  - [Security vulnerability fixes](#security-vulnerability-fixes)
  - [Dependency updates](#dependency-updates)
    - [Best practices for dependency updates](#best-practices-for-dependency-updates)
  - [Upgrading demo sites](#upgrading-demo-sites)
- [Swapping on-call shifts](#swapping-on-call-shifts)

### Onboarding
Exygy engineers are responsible for on-call shifts, and Google.org and Civic Entity engineers can opt-in to the rotation. To get added to the rotation, contact Rocky Fine on Slack.

Do these things when you initially onboard to the CiviForm on-call rotation.

#### Join the GitHub repo

Join the CiviForm GitHub repo ([https://github.com/civiform/civiform](https://github.com/civiform/civiform)). Ask someone who already has access to add you as an admin.

Also join the CiviForm GitHub org ([https://github.com/civiform](https://github.com/civiform)).

Add the CiviForm Shared Google Calendar. Contact Rocky Fine on Slack to get added to the permissions list.

#### Ensure you have visibility into comms

* Join the CiviForm public Slack org (https://civiform.slack.com)
* Ensure that you are receiving emails to civiform-technical@googlegroups.com and are not catching them in email filters.
* Subscribe to the [Play Framework security announcement group](https://groups.google.com/g/play-framework-security)
* Subscribe to the [OpenJDK security announcement mailing list](https://mail.openjdk.java.net/mailman/listinfo/vuln-announce)
* Subscribe to the [pac4j security announcement mailing list](https://groups.google.com/g/pac4j-security)

### On-call responsibilities

1. [Draft a release](https://github.com/civiform/civiform/wiki/Releasing) on the first Tuesday of your shift by 12pm Pacific Time
2. Publish the release on the second Tuesday of your shift.
2. Once the release is published, upgrade the version in the demo sites config files by running [this action](https://github.com/civiform/civiform-staging-deploy/actions/workflows/update_demo_versions.yaml) then merging the [generated PR](https://github.com/civiform/civiform-staging-deploy/pulls)
3. Check security lists daily
   * [Play Framework security announcement group](https://groups.google.com/g/play-framework-security)
   * [Codecov](https://about.codecov.io/security-update)
   * [pac4j security announcement mailing list](https://groups.google.com/g/pac4j-security)
4. Make a weeks worth of progress (4 days) on an issue from the [On Call board](https://github.com/orgs/civiform/projects/1/views/95), a broken dependency update (see below), or a more urgent issue if one was assigned to you from the EM or PM.
5. Once per shift, check Transifex to see if strings are ready to be sent for translation. See [Managing Translations](https://github.com/civiform/civiform/wiki/Exygy-Admin-Info#managing-translations) for detailed instructions.
6. Monitor staging deployments in the [#ci](https://app.slack.com/client/T01Q6PJQAES/C03UXPUEXU4) Slack channel. Investigate failed deployments and re-run if appropriate. (Note: our browser tests can be flakey and case deployments to fail. If this is the case, re-running the deployment will often fix the issue.)
7. Check for dependency updates a few times per shift
   Do your best to merge any passing dependency updates that come up during your shift. If there are broken updates, try to fix and merge at least one during your shift. See [Dependency updates](#dependency-updates) for more details and best practices.
   * Renovate PRs for [civiform/civiform](https://github.com/civiform/civiform/pulls/civiform-github-automation)
   * <strike>Renovate PRs for [civiform/civiform](https://github.com/civiform/civiform/pulls/app%2Frenovate)</strike> Note: using civiform-github-automation service account currently.
   * Renovate PRs for [civiform/civiform-staging-deploy](https://github.com/civiform/civiform-staging-deploy/pulls/app%2Frenovate)
   * Renovate PRs for [civiform/cloud-deploy-infra](https://github.com/civiform/cloud-deploy-infra/pulls/app%2Frenovate)
8. Create an oncall issue for the next rotation using the [Oncall Issue Template](https://github.com/civiform/civiform/blob/main/.github/ISSUE_TEMPLATE/oncall-rotation.md) and close the oncall issue assigned to you.
9. If a vulnerability report is still open, hand it to the next on-call engineer. See [Handling a vulnerability report](#handling-a-vulnerability-report).

#### Downstream production incident support

The top priority for the on-caller is addressing urgent needs from downstream deployments of CiviForm. An urgent need is an outage, privacy, or security incident caused by bugs in the CiviForm application or deployment code. When an incident occurs it may not be clear what the root cause is and whether or not it is ultimately the responsibility of the upstream project to resolve it. Assume it is though until proven otherwise. 

The EM and PM will monitor incoming bugs and issues reported by governments and may ask you to look into something. Your primary responsibility with respect to incident response is to ensure resolution as is appropriate. That does **NOT** mean you are solely responsible for implementing fixes. Pull in other engineers and delegate fixes to whoever is most able to help as necessary.

When you are assigned an issue, make sure there is an issue tagged `bug` for it in GitHub issues. **Throughout your investigation into the issue, ensure public visibility in the resolution by updating the issue with your progress.**

##### Tracking incidents

If the issue is an outage, privacy, or security incident in a production deployment, add the `incident` label alongside `bug`. Bugs that only show up in staging or test environments don't get it.

Add a comment to the issue with two times: when someone on our side first knew about it, and when a government or applicant first reported it. Use the earliest record you can find. A Slack message or an email to gov support is often earlier than the issue itself. Write "none" if one of them didn't happen.

```text
Incident timing:
- First known internally: [time, zone] via [alert / uptime check / code review / engineer noticed / none]
- First adopter or applicant report: [time, zone] via [issue / Slack / gov support email / none]
- Who knew first: [us / adopter / applicant]
```

This is how we track whether we're finding problems before governments do. It's not a measure of anyone's response.

Security vulnerabilities follow [SECURITY.md](https://github.com/civiform/civiform/blob/main/SECURITY.md): they're reported privately through GitHub's vulnerability reporting form, and the fix is coordinated before anything is disclosed. Don't open a public issue for one. Put the two times in the private advisory's description instead. See [Handling a vulnerability report](#handling-a-vulnerability-report).

#### Handling a vulnerability report

Reports come in through GitHub's private vulnerability reporting form, as described in [SECURITY.md](https://github.com/civiform/civiform/blob/main/SECURITY.md). A vulnerability we find ourselves gets a draft advisory and follows the same steps. The Director of Engineering owns every report and makes the judgment calls in steps 3 and 5. Other engineers can write the fix. When she's out, the on-call engineer takes over steps 1 to 9 until she's back.

1. **Reply within one business day.** Send one line: "Thanks, we received your report and we'll review it." The Director of Engineering sends it. If she's out, the on-call engineer sends it and says so in the private #civiform-coreteam channel. Once you've replied, remove the reporter as a collaborator on the advisory. They stay credited. Don't contact the reporter again after that reply, unless they are a CiviForm employee or work for a government that runs CiviForm. SECURITY.md promises governments regular updates.
2. **Reproduce it on a local instance,** not on a deployed one. Don't open a public issue or PR that describes it. Once you've reproduced it, and before you write the fix, post a short note in the private #civiform-coreteam channel saying which area it touches and who is working on it. You can include the impact if you want advice on it. Keep the steps to reproduce in the advisory, not in Slack.
3. **Rate it.** Score it with CVSS v3.1 and set the severity, CWE and affected versions on the advisory. Add the incident timing block from [Tracking incidents](#tracking-incidents) (the two times and who knew first) to the advisory description. It's for our tracking only. For the report time, use the advisory's created time, which is when GitHub received the report, or something earlier if you can find it. For a vulnerability we found ourselves, the draft's created time can be later than when we found it. See [Editing a repository security advisory](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/edit-repository-advisories) for where each field is. To score it, use the [CVSS Calculator](https://www.first.org/cvss/calculator) with the [v3.1 user guide](https://www.first.org/cvss/v3-1/user-guide) and pick the weakness from the [CWE list](https://cwe.mitre.org/index.html).
4. **Fix it privately.** Push a branch to `civiform/civiform-private` and open a PR there. Use that repo only for branches and PRs that go back to `civiform/civiform`, and never commit to its `main`. Its `main` falls behind public `main`, so don't base the PR on it, or the PR page will show hundreds of changed files. Push a second branch at the public commit your fix starts from and use that as the PR's base. CodeQL and Auto Request Review always fail there, so ignore them. Ask for review by requesting the reviewer on that PR, then post the link in the private #civiform-coreteam channel and say who you've asked. Keep the discussion there. Don't post private repo PRs in the shared pull request channel.
5. **Decide how fast it ships.** This is the Director of Engineering's call, or on-call's when she's out. Follow [Out-of-schedule releases](https://github.com/civiform/civiform/wiki/Releasing#out-of-schedule-releases) in the Releasing guide. If the fix is significant and affects every government, such as a risk of data exposure, cut a release now from the tip of main. If main has changes you don't want to ship yet, talk with the team first. If only some governments need the fix, give them a snapshot image tag. Otherwise it goes out in the next scheduled release. If a setting can protect governments in the meantime, tell the affected ones which setting to change, by direct message or in a private channel limited to the people who need to know, and not in a shared channel, and keep the details until the release is out.
6. **Merge on `civiform/civiform`.** Once the tests pass and the PR is approved, open the PR there and merge it. Don't name the advisory in the title or description until it is published.
7. **Check that governments have upgraded.** Each site's pages carry a `civiform-build-tag` meta tag like `SNAPSHOT-<commit>-<time>`. Compare the commit with the release's tag. If you asked a government to change a setting, tell them it's safe to change back once they've upgraded, not on a date.
8. **Write the advisory.** Use these sections: Summary, Affected, Impact (CVSS vector and CWE), Patches, Workarounds, Credit. Leave out reproduction steps and exploit scripts, and remove the incident timing block from the description. Once the severity, CWE, affected versions and patched version are final, request a CVE ID from the draft. Don't wait for the ID to publish. It can arrive afterward. GitHub's [best practices](https://docs.github.com/en/code-security/tutorials/fix-reported-vulnerabilities/write-security-advisories) explain how to write the version ranges.
9. **Publish** once the fix is in a release and governments have upgraded. In the repo, go to Security and quality, then Advisories, click the advisory and use Publish advisory at the bottom. See [Publishing a repository security advisory](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/fix-reported-vulnerabilities/publish-repository-advisory). Aim for about one release after the fix. An advisory that was closed has to be reopened first. Credit the reporter unless they asked to stay anonymous.

**Handoffs.** If a report is still open when an on-call shift ends, the outgoing on-call engineer tells the next one, in a direct message or in the private #civiform-coreteam channel, the advisory's state, whether the reply has gone out, what's left, and where the fix branch and private PR are. Keep the steps to reproduce in the advisory, not in Slack.

#### Security vulnerability fixes

In open source software development, it's common for library maintainers to release updates when a new security vulnerability is discovered. Subscribe to the security mailing lists mentioned in the [Preparation section](#ensure-you-have-visibility-into-comms). If you receive an advisory during your on-call shift, including OpenJDK advisories, the most common response will be to update the appropriate dependency to the latest patch version that includes a fix.  Once the update is available, Renovate will automatically create a PR with the update.  If the vulnerability is being actively exploited and an update with a fix isn't available yet, create an issue in GitHub and triage it appropriately so that it receives immediate attention.

#### Dependency updates

CiviForm relies on versioned dependencies managed by an open source dependency management system. These dependencies include [the web framework itself](http://playframework.com) along with a variety of other libraries that provide functionality such as view rendering, database interaction, cryptographic tools, data serialization, and more.

CiviForm's dependencies are mostly listed in the [`build.sbt` file](https://github.com/civiform/civiform/blob/main/server/build.sbt). Dependencies in here are retrieved by [sbt](https://www.scala-sbt.org) (CiviForm's build tool) from the [Maven Central Repository](https://search.maven.org), which is where you can check to see if new versions are availabe. Additionally, there are some dependencies managed as [sbt plugins here](https://github.com/civiform/civiform/blob/main/server/project/plugins.sbt). These dependencies must be checked at their individual project pages for updates.

CiviForm relies on [renovate bot](https://github.com/renovatebot/renovate) to automatically detect new versions of dependencies and create pull requests to update them. It is the on-call engineer's responsibility to review and merge these pull requests.

Unless an update is an urgent security patch, it has a minimum release age of 3 days.  This will show as a yellow dot in the dependency dashboard and means that we should wait 3 days before reviewing and merging that update.  Because of Renovate's rate limiting, it sometimes won't update the stability check, meaning that the update may seem to be in a waiting period long after 3 days.  In that case, we can ignore the check and proceed with merging the update.

##### Best practices for dependency updates
- **Do not simply approve and merge every pull request renovate bot creates.** While in most cases passing CI checks indicates the change is acceptable, that is not always the case and more diligence is required ([here's an example](https://github.com/civiform/civiform/pull/2130#discussion\_r834714183)).
- Be sure you understand what is being updated before approving. Scan the release notes and pay close attention to deprecated things or breaking changes. If need be, get in touch with the broader engineering team to help evaluate a given PR.
- Merge dependencies in chunks of 3-5 to avoid flooding the github actions and blocking humans merging their changes.
- Try not to approve multiple things that are editing the same config (e.g. server/package.json) as it is likely to become not mergeable when other changes go in and will need renovate to refresh it.
- Broken dependency updates:
  - Failures often happen because the docker/package manager limits are hit so try re-running the failed jobs first.
  - If dependency updates are still failing, pick at least one to look into during your oncall shift if you are not working on another on-call issue(feel free to look at more than one if you have time/interest).
  - Look at the logs for the job and/or run `bin/dev-show-trace-file` on the branch to see what is up.
  - If it's a small fix (will take you <1 day) or Playwright update where images changed for no actual reason, push a fix to the branch, and ask for an additional approval.
  - For larger fixes, create a new GitHub issue for the dependency update and document your findings. Ping Rocky so the issue gets added to our roadmap, mark the Renovate PR as "draft", and add a comment on the PR with the link to the new issue.

> [!NOTE]
> **Do not merge terraform-related dependency updates without first manually exercising the code, we do not have automated tests for terraform/deployment configuration.** Feel free to close related PRs and file issues for performing the upgrade.

A way to test terraform changes:

1. Deploy a [personal test instance](https://github.com/civiform/civiform/wiki/Deploy-System#prerequisites-and-developer-setup) setting the current release version explicitly for
    1. CIVIFORM_VERSION
    1. CIVIFORM_CLOUD_DEPLOYMENT_VERSION
1. Change `CIVIFORM_CLOUD_DEPLOYMENT_VERSION` to the hash in the dependency update commit.
    1. Note your local repo needs to have that commit locally.
1. Run `bin/deploy`
    1. Evaluate the proposed update
1. Apply any proposed update
    1. Evaluate the effect on the aws service

#### Upgrading demo sites

We have all of our demo sites managed in [this repository](https://github.com/civiform/civiform-staging-deploy). In order to upgrade the demo sites' version number in the config files, we can run the [update demo versions action](https://github.com/civiform/civiform-staging-deploy/actions/workflows/update_demo_versions.yaml). This will create a pull request that you can approve and merge. By default, this new version will get picked up the next time the site is automatically deployed. In order to do a one-off deployment of the demo sites, the [deploy action](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy_all_demos.yaml) can be used. Please make sure nobody is actively using the demo site if you are planning to run the deploy action to ensure no issues.

### Swapping on-call shifts

To swap on-call shifts, follow instructions #2 and #3 in [this sheet](https://docs.google.com/spreadsheets/d/1mtvt_ZwJ33y7WD3K5LSw0GFkf3fPshAyhes_KgADxrY/edit?gid=1561767342#gid=1561767342).