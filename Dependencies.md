This page describes the ways in which CiviForm maintainers manage, track, and update dependencies.

## Dependency Plugin for sbt

To view all dependencies, open an sbt shell using `bin/sbt`, then run the `dependencyBrowseTree` command. This will open up an HTML page displaying a searchable version of the complete Java dependency graph (including transitive dependencies). 

## Dependency Updates

Dependency updates are automated using [RenovateBot](https://docs.renovatebot.com/). Some dependencies are updated individually, while other dependencies (like pac4j and fasterxml/jackson) are grouped and updated together. The `renovate.json` file at the root of the repo controls which dependencies are grouped together for updates. The `renovate.json` file is also where you can configure Renovate to ignore updates for specific dependencies.

A Renovate PR will look something like this:
<img width="1009" alt="image" src="https://user-images.githubusercontent.com/19631367/160932499-3c19b703-841b-4c39-837e-7e608f72a78b.png">

Before merging a Renovate PR, you can check the adoption rate, age of the new dependency version, and Renovate's confidence that it won't break your build. You can also view the changelog between the current and new versions.

In general dependency updates for parts of the code base that are heavily tested (like Java code) are good to merge as long as tests pass, while updates to less thoroughly tested parts of the code (like Terraform code) should be handled with caution.


### civiform/civiform repository

The civiform/civiform repository has a custom github action that runs periodically within the allowed update window. This is due to issues we've had with the [hosted Mend app](https://developer.mend.io) failing because calls to Maven result in http 422 and get rate-limited. When this occurs the entire update just fails, even if other package managers (pip, npm) would have been fine. On their hosted version we have no control over it and are subject to all uses that have jobs running from that IP. Running the action on github also has the risk of reaching the rate limiting, but as of Sept 2026 we've its been a big enough issue that it is worth trying.

Branches are still prefixed with `renovate/`, but now they are created by the `civiform-github-automation` service account instead of 
the `app/renovate` bot account.

You can [filter for PRs from renovate created under the civiform-github-automation user](https://github.com/civiform/civiform/pulls/civiform-github-automation).

List of pending dependencies can be found at the new [Dependency Dashboard](https://github.com/civiform/civiform/issues/13945).

### All other civiform repositories

These are managed by the Mend Renovate App. The author is `app/renovate` when filtering for PRs.

Each repository has its own Dependency Dashboard issue, but you can also see what is pending at https://developer.mend.io site.