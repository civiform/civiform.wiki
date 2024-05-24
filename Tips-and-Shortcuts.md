# Tips and Shortcuts

## Useful Tools
* [Graphite.dev](http://graphite.dev) is a layer on top of git that lets you stack PRs
* [Sourcegraph.com](http://sourcegraph.com) is a different UI for searching code on GitHub that some prefer to GitHub's search.

## Custom Search Engines
In Chrome, you can create [custom search engines](https://support.google.com/chrome/answer/95426?hl=en&co=GENIE.Platform%3DDesktop) to simplify searching GitHub, the docs, the wiki, etc.

To use them type the shortcut, hit \<tab\> and type your search query.

Some custom search engines that might be useful are below:

|Search Engine        |Shortcut|Url with %s in place of query                                                       |Notes                                                    |
|---------------------|--------|------------------------------------------------------------------------------------|---------------------------------------------------------|
|CiviForm Docs        |cfd     |https://docs.civiform.us/?q=%s                                                      |                                                         |
|CiviForm Github      |cf      |https://github.com/search?q=repo%3Aciviform%2Fciviform%20%s&type=code               |                                                         |
|CiviForm Wiki        |cfw     |https://github.com/search?q=repo%3Aciviform%2Fciviform+%s&type=wikis                |                                                         |
|CiviForm Github Issue|gh      |https://github.com/civiform/civiform/issues/%s                                      |Use like `gh` + \<tab\> + issue number + \<enter\>       |
|Civiform SourceGraph |sg      |https://sourcegraph.com/search?q=context:global+repo:%5Egithub%5C.com/civiform/.*+%s|Update with your own SourceGraph context or default repos|

## Low disk space available (<1%) in Codespace

```Low disk space available (<1%). Please free some space to ensure your codespace continues to work correctly.```

If you see this error, your builds will fail and you will be unable to save files.

Run `docker system prune` to free up disk space.