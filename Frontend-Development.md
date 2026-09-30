- [Frontend code](#frontend-code)
  - [Client-side code (TypeScript)](#client-side-code-typescript)
  - [HTMX](#htmx)
  - [Code organization](#code-organization)
  - [Bundling](#bundling)
  - [Content Security Policy](#content-security-policy)
  - [Prototypes (HTML and Tailwind CSS)](#prototypes-html-and-tailwind-css)
    - [Tailwind Play Examples](#tailwind-play-examples)
  - [Implementation](#implementation)
    - [Sample implementation](#sample-implementation)
    - [Becomes this Java code](#becomes-this-java-code)
  - [How to import a new stylesheet](#how-to-import-a-new-stylesheet)
- [U.S. Web Design System (USWDS)](#us-web-design-system-uswds)
  - [Why We Include It](#why-we-include-it)
  - [Where We Use It](#where-we-use-it)
  - [How to Bring In a USWDS Component](#how-to-bring-in-a-uswds-component)
  - [Modifying USWDS](#modifying-uswds)
  - [More details](#more-details)



## Frontend Code

As of Q32024, CiviForm is migrating to [Thymeleaf](https://github.com/civiform/civiform/wiki/Thymeleaf-Frontend-Development). As the migration proceeds, this page will be updated.  Please see this presentation for an overview of the migration: [Frontend Overhaul](https://docs.google.com/presentation/d/1sKfD5rkkbZJxogunaDT4jMteYVSqAdicAXPsNlpbzvs/edit?usp=drive_link).

## Legacy Frontend Code

In the legacy stack, everything is mostly Java.

_Our frontend is weird._\
_Nope! No two ways about it._\
_Just... it's really weird._

**The HTML?** Java ([J2HTML](https://j2html.com))\
**The CSS?** Java (Class wrappers around [Tailwind](https://tailwindcss.com) styles)\
**The JavaScript?** Well, okay... that part isn't Java, but it's pretty minimal.

### Client-side code (TypeScript)

CiviForm uses [Typescript](https://www.typescriptlang.org/) client-side code to add dynamic behavior to the app. The code is located in [server/app/assets/javascripts](https://github.com/civiform/civiform/tree/main/server/app/assets/javascripts).

For more information:

- [TypeScript best practices](development-standards#typescript-code)
- [TypeScript unit testing](testing.md#typescript-unit-tests)

### HTMX

[HTMX](https://htmx.org) is a Javascript library that we use to create dynamic components without needing client side scripting. At a high level, it allows HTTP requests to be sent in response to various events (page load, click, etc) and replace the contents of an element with the response of that HTTP request. To use HTMX, we need to import it in the appropriate bundle (via the appropriate entry point).

A typical usage of HTMX would consist of something like:

1. An element with HTMX attributes on it in the DOM: ```<button hx-get="some/route" hx-trigger="click">I have not been clicked</button>```
1. A route matching the value of the hx-get attribute (or different AJAX request).
1. Methods in the controller and view to render a new piece of DOM to put in place

The most commonly used HTMX attributes are:

- AJAX requests (`hx-get`, `hx-post`, `hx-put`, `px-patch`, or `hx-delete`). `hx-get` and `hx-post` are by far the most common values
- A trigger condition [`hx-trigger`](https://htmx.org/attributes/hx-trigger/).
- A target `hx-target`. You can specify a CSS selector for this attribute to have the HTTP response update the content of a different element than the one that triggered the request. For instance, imagine clicking a tab header, which would render the tab content in a different container.
- Swapping `hx-swap`. By default, the response will become the innerHTML of the target element, but that can be altered.

#### Naming conventions

Routes for responding to HTMX requests SHOULD use the form `/[prefix]/hx/[partial name]`
where prefix is the path of the complete HTML page associated with HTMX request and partial name matches the name of a server-side partial.

Controller actions (public methods) responding to HTMX requests MUST use the form `hx[method name]`.

A common practice with HTMX is to implement reusable UI components that appear on many pages of a site.  Component routes MUST use the pattern `/hx/[component-name]`.

### Code organization

There are no strict rules around TypeScript code organization. This codebase is relatively small so use your own judgement. If you are adding new functionality and that functionality is 100+ lines and focuses on a specific feature - consider adding it as a separate file.

### Bundling

Client-side code is bundled into a few bundle JS files and a CSS file. Our custom TypeScript files are bundled into `admin.bundle.js` and `applicant.bundle.js` (see below). Only one of those two bundles should be loaded on any given CiviForm page. Each of those two bundles is built from a file ending with `_entry_point.ts`. Entry point file imports a subset of TS files and calls corresponding `init()` functions. We also bundle USWDS JS and CSS, mostly directly from the `@uswds` node module but with some customization within the CiviForm project. At the moment we have the following bundles:

- admin.bundle.js - loaded on admin pages (CiviForm admin, Program admin). Entry point: [admin_entry_point.ts](https://github.com/civiform/civiform/blob/main/server/app/assets/javascripts/admin_entry_point.ts).
- applicant.bundle.js - loaded on applicant pages. Should be kept small. Entry point: [applicant_entry_point.ts](https://github.com/civiform/civiform/blob/main/server/app/assets/javascripts/applicant_entry_point.ts).
- uswds.bundle.js - loaded on all pages. Directly copied from `node_modules`. Entry point: `./node_modules/@uswds/uswds/dist/js/uswds.min.js`.
- uswds.min.css - loaded on all pages. Consists of compiled CSS which Webpack builds from Sass. Entry point: [styles.scss](https://github.com/civiform/civiform/blob/main/server/app/assets/stylesheets/uswds/styles.scss).

Bundling is done using [vite](https://vite.dev). Vite config is [vite.config.ts](https://github.com/civiform/civiform/blob/main/server/vite.config.ts).

#### Serving Assets

Assets are served from the main application or from the Vite Dev Server.

#### When running with the Vite Dev Server

When running in development mode (localhost) assets are served from the Vite Dev Server on port 5173. This is the default way when running `bin/run-dev`.

- Vite will server assets on port 5173.
- The first time you load a page you may see a `FOUC` (flash of unstyled content) while the Vite dev server finishes compiling files being requested. Subsequent page reloads will won't do this.
- For best performance make sure you do `NOT` have caching disabled in your browser dev tools. Let Vite work for you.
- Changes to scss and ts files in the application will automatically reload the browser on save. You can, but don't need to manually refresh the page.
- The Play run hook in [server/project/BundlerDevServer](https://github.com/civiform/civiform/blob/main/server/project/BundlerDevServer.scala) is automatically called which starts the server with `npm run dev`.

#### Running pre-compiled assets

Production builds, browser tests, typescript tests, and unit tests are run against pre-bundled files from the main Civiform application on port 9000 with the rest of the files. You can run this mode locally by running `USE_BUNDLER_DEV_SERVER=false bin/run-dev`. This can be used in the event something isn't loading correctly, but should rarely be needed.

- The Play run hook in [server/project/BundledAssetBuilder](https://github.com/civiform/civiform/blob/main/server/project/BundledAssetBuilder.scala) is automatically called which runs the `npm run build`.

#### Manually Compiling Assets

If you need to manually compile the assets, run:

```bash
cd ./server
npm run build
```



### Content Security Policy

CiviForm has a [strict](https://web.dev/articles/strict-csp) [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) (CSP), which means:

- Inline javascript is forbidden
- All script tags must have a "nonce" attribute set to the nonce value generated by Play. [CspUtil](https://github.com/civiform/civiform/blob/2e4b8dc0d2388cfa62230ab1d78b59c33a29548a/server/app/views/CspUtil.java) provides easy access to the nonce value.

Any other javascript will be blocked by the browser, with an error message in the console. For more details, check out the [original design doc](https://docs.google.com/document/d/18IiZhz61m1HD8eV3CUn-F_t29TGVJwiEepyjs5syhoM/edit).

### Prototypes (HTML and Tailwind CSS)

If you're really comfortable in HTML and CSS, the best place to get started is through developing tailwind prototypes. You can view some examples of tailwind component [here](https://tailwindcomponents.com/components). Feel free to implement a mock or just start from scratch and roll your own. [Tailwind Play](https://play.tailwindcss.com) is an excellent resource for creating and sharing quick tailwind mocks in your browser. We've also provided links to some of our Tailwind prototypes as a springboard for you to get started.

#### Tailwind Play Examples

TODO

### Implementation

Once we've got Tailwind prototypes in place, it all comes down to the implementation phase. Do you like slinging Java code? Well have we got a job for you! Convert the DOM structure to J2HTML then use the Tailwind prototypes as a reference for the CSS.

#### Sample implementation

[This Tailwind example](https://play.tailwindcss.com/ZVevfWqRdz)

```html
<div class="absolute transform -translate-x-1/2 left-1/2">
  <div class="relative flex flex-row bg-red-400 border border-red-500 bg-opacity-90 px-2 py-1 mb-4 text-gray-700 top-4 rounded-sm shadow-lg">
    <div class="flex-none pr-2">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" class="inline-block h-6 w-6" fill="currentColor">
        <path fill-rule="evenodd" 
            d="M8.257 3.099c.765-1.36 2.722-1.36 3.486 0l5.58 9.92c.75 1.334-.213 2.98-1.742 2.98H4.42c-1.53 0-2.493-1.646-1.743-2.98l5.58-9.92zM11 13a1 1 0 11-2 0 1 1 0 012 0zm-1-8a1 1 0 00-1 1v3a1 1 0 002 0V6a1 1 0 00-1-1z" clip-rule="evenodd"></path>
      </svg>
    </div>
    <span>Do not enter actual or personal data in this demo site.</span>
    <span class="font-bold pl-6 opacity-40 hover:opacity-100">x</span>
  <div>
</div>
```

#### Becomes this Java code

```Java
    ContainerTag wrappedWarningSvg =
        div()
            .withClasses(Styles.FLEX_NONE, Styles.PR_2)
            .with(
                Icons.svg(Icons.WARNING_SVG_PATH, 20)
                    .attr("fill-rule", "evenodd")
                    .withClasses(Styles.INLINE_BLOCK, Styles.H_6, Styles.W_6));
    ContainerTag messageSpan = span(BANNER_TEXT);
    ContainerTag dismissButton =
        div("x")
            .withId("warning-message-dismiss")
            .withClasses(
                Styles.FONT_BOLD,
                Styles.PL_6,
                Styles.OPACITY_40,
                Styles.CURSOR_POINTER,
                StyleUtils.hover(Styles.OPACITY_100));

    return div(wrappedWarningSvg, messageSpan, dismissButton)
        .withId("warning-message")
        .withClasses(
            Styles.ABSOLUTE,
            Styles.FLEX,
            Styles.FLEX_ROW,
            Styles.BG_RED_400,
            Styles.BORDER_RED_500,
            Styles.BG_OPACITY_90,
            Styles.MAX_W_MD,
            Styles.PX_2,
            Styles.PY_2,
            Styles.TEXT_GRAY_700,
            Styles.TOP_2,
            Styles.ROUNDED_SM,
            Styles.SHADOW_LG,
            Styles.TRANSFORM,
            Styles._TRANSLATE_X_1_2,
            Styles.LEFT_1_2,
            Styles.HIDDEN);
  }
```
### How to import a new stylesheet
On rare occasion, we may need to import a stylesheet from a node module.  Here is [an example of a PR in which we did this](https://github.com/civiform/civiform/pull/10967).  Here are the steps:
1. Add the new dependency to package.json and run `npm install`.  This will install the node modules in your local environment so that you can find the path to the new CSS file. 
2. In `webpack.config.js`, add a new entry point with the path to the new CSS file.  We've already set up a rule which will pick up the CSS from that entry point (css-loader) and put it in a file (MiniCssExtractPlugin).  The file will automatically be minified by Webpack since we're in "production" mode.
2. In [ApplicantBaseFragment.html](https://github.com/civiform/civiform/blob/0a7f3238c9f11f0f114e873ca02a77871f7fc4f5/server/app/views/applicant/ApplicantBaseFragment.html#L53), add a stylesheet link.
3. In [NorthStarBaseView.java](https://github.com/civiform/civiform/blob/0a7f3238c9f11f0f114e873ca02a77871f7fc4f5/server/app/views/NorthStarBaseView.java#L71), create the context variable for that link with the path to the asset in the `dist` folder.


## U.S. Web Design System (USWDS)

USWDS is a web design system and component library that is maintained by the U.S. General Services Administration. It aims to provide familiar design across government sites through a common design language. Many government sites already make use of USWDS. The USWDS component library is a package with styles, scripts, fonts and images that any project can import with a package manager such as [npm](https://www.npmjs.com/package/uswds). Our Renovate tool will alert us when there is an update to the USWDS package and we can update it like we do other dependencies.

### Why We Include It

USWDS follows UX best practices. It is based on human-centered design. Every component is 508-compliant (follows WCAG accessibility standards). It also closely follows the [21st Century IDEA](https://digital.gov/resources/delivering-digital-first-public-experience/) law and the associated memo, which are guidance for how government websites should provide a better user experience. By integrating USWDS components into CiviForm, we are delegating UI work to specialists in accessibility and UX best practices. We are also partnering with an organization that is doing the same thing we are, rather than working in isolation.

### Where We Use It

USWDS is meant to be adopted [incrementally and flexibly](https://designsystem.digital.gov/how-to-use-uswds/#adopt-uswds-incrementally-2). We are gradually replacing our existing components with [USWDS components](https://designsystem.digital.gov/components/overview/), focusing on applicant-facing content first. Right now, it is a tool in our toolbox. Our Tailwind CSS styles still take precedence, so we can easily customize the USWDS styles.

### How to Bring In a USWDS Component

1. Find the component on the [USWDS component list](https://designsystem.digital.gov/components/overview/) and click into it.
2. Open the “Component code” section.
3. Translate the HTML into j2html, if needed, and include it in our code.
4. Customize in one of these 3 ways:
   - By adding our base styles or Tailwind styles to the HTML element
   - If the component you're working on has component-specific settings (look for a "settings" section on the component page), you can go to [USWDS settings](https://designsystem.digital.gov/documentation/settings), find the setting you need to change and add the setting and its new value to [_uswds-theme.scss](https://github.com/civiform/civiform/blob/main/server/app/assets/stylesheets/uswds/_uswds-theme.scss).
   - By adding your style changes to [_uswds-theme-custom-styles.scss](https://github.com/civiform/civiform/blob/main/server/app/assets/stylesheets/uswds/_uswds-theme-custom-styles.scss), either as regular CSS or as Sass, using a USWDS [mixin](https://designsystem.digital.gov/utilities/height-and-width/#utility-mixins-2) or not. There are mixins for each of the [USWDS Utilities](https://designsystem.digital.gov/utilities/), which are categories like: border, color, margin and padding, flex, etc. As a rule-of-thumb, use a mixin if you need to reference a USWDS design token (for example, to get a particular color).

If the USWDS component differs from what you see on the USWDS website, it is because one of our project styles or scripts is overriding it. For example, a button will have a blue background and other differing styles because of our [base stylesheet](https://github.com/civiform/civiform/blob/88e5b9c94c80f825a2272d9000a8540811e199a5/server/app/assets/stylesheets/styles.css#L27). To overcome this, you may want to apply specific Tailwind styles at the component level.

### Modifying USWDS

If you need to make changes to the USWDS library, the [GitHub repository](https://github.com/uswds/uswds) has some instructions. The [`uswds-sandbox` project](https://github.com/uswds/uswds-sandbox) also provides a simpler test environment for running locally than the `uswds` one.

To test your version of USWDS with CiviForm, you can follow these steps:

1. In your fork of USWDS, push your changes to a branch on GitHub.
2. In your local CiviForm working copy, run `npm install "https://github.com/YOUR_USERNAME/uswds/tree/YOUR_BRANCH_NAME" --save` with your username and branch filled in.
3. Stop and remove the existing docker containers that have the standard version of USWDS: `docker rm -f $(docker ps --filter=name=civiform --quiet)`.
4. Run `bin/build-dev` and `bin/build-browser-tests` to rebuild the civiform-dev image for running the application and browser tests, respectively, which picks up the new version of USWDS.
5. Run `bin/run-dev` and/or `bin/run-browser-test-env` as normal, and they should reflect the version of USWDS on your branch.

Note: theoretically you can use [npm link](https://docs.npmjs.com/cli/v10/commands/npm-link) to link directly to a local working copy of USWDS in place of step 2, but I was not able to get this to work and it's more complicated than the method here anyway.

### More details

- [Design: USWDS component library import](https://docs.google.com/document/d/1EzBlasVoe9C3D0_AquYOsGy5FYubIHCpPeZFSm5ZGYk)
- [Pull request importing the USWDS component library](https://github.com/civiform/civiform/pull/5870)
