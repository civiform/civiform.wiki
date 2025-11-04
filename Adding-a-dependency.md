# Adding a dependency to CiviForm

## Dependency Docs

Before adding any new dependency to CiviForm, contributors must create a Dependency Doc. This document helps the team evaluate whether a proposed dependency is appropriate, secure, and maintainable. It also helps us maintain a record of which dependencies were added when and for what reason.

### Examples

- [JSON Schema Validation Dependency Doc](https://docs.google.com/document/d/1_5Ki3nrhAkdlbeDt11rmU6dvREAYT-ZlXGRXthKjO6Q/edit?usp=sharing)
- [HTMX Response Targets Dependency Doc](https://docs.google.com/document/d/16MQT3sJ4AxL1y9MsOgdb8TLkYUo9ajSiQM5DrcF0kuY/edit?usp=sharing)
- [Dependencies Google Drive Folder](https://drive.google.com/drive/folders/1TOW-T6iU6CcyWrwk5CTpBDf-S-3yu2rn?usp=drive_link)

### Process

1. **Make a copy** of the [Dependency Doc Template](https://docs.google.com/document/d/1IEtUVsdGdbEBx_GhbrkSupt1KBhf0RKi4DLcbK3evhE/edit?usp=sharing) - contributors without access to make a copy can ask an Exygy engineer to make a copy for them or use one of the existing copies.
2. **Fill out the document** thoroughly. Sections can vary depending on what is relevant to that specific dependency. Be sure to address security, maintainability, and possible alternatives.
2. **Share with required approvers** and tag them in the document. Required approvers can be anyone you choose or people that are interested. Post the document in **#eng-general** on Slack for larger team awareness.
3. **Address feedback** - respond to comments and update the doc as needed
4. **Wait for two required approvals** before adding the dependency
5. **Add the dependency**

## Adding an npm dependency

1. Add the dependency to the appropriate `package.json`.
- `server/package.json` will affect the app build
- `formatter/package.json` will affect the formatter
- `browser-test/package.json` will affect the browser tests
- `test-support/package.json` will affect the test support module

Two options for adding a dependecy:
> 1. Manually add the package-name to the `package.json` you would like to add the dependency to and then run `npm install` from that module
> **OR**
> 2. Run `npm install <package-name>` from the module that you would like to add the dependency to
* Ensure the dependency is installed at the package level and not in the root of the project.
* The associated 'package-lock.json' will update automatically.
2. Update `webpack.config.js` with this dependency. The specific configuration depends on the dependency and will take some fiddling.
3. If the dependency requires a stylesheet, [follow these instructions](https://github.com/civiform/civiform/wiki/Frontend-Development#how-to-import-a-new-stylesheet) to import the stylesheet

### Examples
- [MapLibre](https://github.com/civiform/civiform/pull/10967/)
- [HTMX Response Targets](https://github.com/civiform/civiform/pull/11644/)

## Adding a java dependency

1. Add dependency to `build.sbt`

### Examples
- [JSON Schema Validator](https://github.com/civiform/civiform/pull/10940/)

## Troubleshooting?

### npm install access denied
If you are using a Github Codespace, you will not have the correct permissions for all the folders npm install needs. This error can be safely ignored. Simply grant yourself access to whichever directories are failing with `chmod`.

### Webpack
We use webpack to bundle our Javascript and dependencies. Sometimes it takes a bit of extra work to make webpack play nicely with dependencies. See [HTMX](https://github.com/civiform/civiform/blob/57299813079ca410f9fe425381524465052898e6/server/app/assets/javascripts/htmx.ts#L5) for an example.

## Questions?

If you have questions about the dependency process, ask in the **#eng-general** Slack channel.