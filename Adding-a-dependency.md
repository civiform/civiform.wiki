# Adding a dependency to CiviForm

## Dependency Docs

Before adding any new dependency to CiviForm, contributors must create a Dependency Doc. This document helps the team evaluate whether a proposed dependency is appropriate, secure, and maintainable.

### Examples

- [JSON Schema Validation Dependency Doc](https://docs.google.com/document/d/1_5Ki3nrhAkdlbeDt11rmU6dvREAYT-ZlXGRXthKjO6Q/edit?usp=sharing)
- [HTMX Response Targets Dependency Doc](https://docs.google.com/document/d/16MQT3sJ4AxL1y9MsOgdb8TLkYUo9ajSiQM5DrcF0kuY/edit?usp=sharing)
- [Dependencies Google Drive Folder](https://drive.google.com/drive/folders/1TOW-T6iU6CcyWrwk5CTpBDf-S-3yu2rn?usp=drive_link)

### Process

1. **Make a copy** of the [Dependency Doc Template](https://docs.google.com/document/d/1IEtUVsdGdbEBx_GhbrkSupt1KBhf0RKi4DLcbK3evhE/edit?usp=sharing) - contributors without access to make a copy can ask a full time CiviForm admin to make a copy for them.
2. **Fill out the document** thoroughly. Sections can vary depending on what is relevant to that specific dependency. Be sure to address security, maintainability, and possible alternatives.
2. **Share with required approvers** and tag them in the document. Required approvers can be anyone you choose or people that are interested. Post the document in **#eng-general** on Slack for larger team awareness.
3. **Address feedback** - respond to comments and update the doc as needed
4. **Wait for two required approvals** before adding the dependency
5. **Add the dependency**

## Adding an npm dependency

### Examples
- [MapLibre](https://github.com/civiform/civiform/pull/10967/)
- [HTMX Response Targets](https://github.com/civiform/civiform/pull/11644/)

1. Add the dependency to `server/package.json` or cd into server and run npm install <package-name>. Ensure to install this at the server package level and not in the root of the project.
2. Update `webpack.config.js` with this dependency. The specific configuration depends on the dependency and will take some fiddling.

## Adding a java dependency

1. Add dependency to `build.sbt`
### Examples
- [JSON Schema Validator](https://github.com/civiform/civiform/pull/10940/)

## Questions?

If you have questions about the dependency process, ask in the **#eng-general** Slack channel.