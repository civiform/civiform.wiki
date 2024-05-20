CiviForm's official documentation [describes the technical design process](https://docs.civiform.us/governance-and-management/governance/governance-processes#technical-design-decisions). This page is intended to guide engineers in being successful with that process qua document-based collaboration.

## Intended outcomes of design docs

- Better overall system design
  - More readily understood by all contributors
  - More open to extension without requiring modification of existing code
  - More secure, performant, accessible, and reliable
- Documenting how the system works for future contributors
- Documenting why the system works the way it does i.e. documenting decisions
- Helps align understanding across the team the system's **current** condition

## Guidance for authors

Goal: write every doc with the intention that you could hand it to someone else once it's complete and the end result would be the same. Do not assume familiarity: provide links to and excerpts of code, mocks, other TDDs, documentation, etc. Include discussion of what particular area of the linked or quoted code is of relevance. A good TDD should require minimal to no searching/reading through code to understand what's going on for an approver or reviewer.

- Writing a TDD should feel like doing about 30%, maybe even 60% of the work
- Once the TDD is approved, it should be "paint by numbers" for code changes
- It's often helpful to [spike](https://en.wikipedia.org/wiki/Spike_(software_development)) on the work you're planning while writing the doc, just be willing to throw the code away
- Push for formal approval from all approvers
- Do not modify the doc after it's been approved without also notifying approvers

All this said, a TDD is an iterative process. Don't wait until it is "perfect" to send it out for comments, especially if there are open questions. By then you may have already invested a significant amount in approach with better alternatives.

> [!TIP]
> While spiking it can be faster/easier to turn off `-werror` and `ErrorProne` in the [build.sbt](https://github.com/civiform/civiform/blob/main/server/build.sbt) file.
>
> This can be done by starting the development server like this `DISABLE_ERRORPRONE=true bin/run-dev`

## Guidance for approvers

Approval criteria:
- You feel you could follow the doc and implement the same result as the author
- You understand the motivation (the **why**, not just the how) behind the decisions in the doc and see the motivations explicitly discussed
- You are confident in the outcome

**Do not approve docs that need significant changes:**
- If you are not understanding something, the doc needs changes so that the next reader will also understand it
- If part of the design is unclear, it may be because the author doesn't fully understand it either. Push on these areas until the design is complete

## Guidance for reviewers

Criteria are the same as with approvers, but
- You are reviewing, not approving
- It's fine to ask for changes, but the author is not required to implement them
- Indicate when you have reviewed the document. If you would like to give it another round of review after changes have been made, that's fine too.
- If you have serious reservations about a design, bring it up with the author and/or one of the approvers.
