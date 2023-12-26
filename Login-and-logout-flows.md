This page shows server logs for sample login and logout flows and explains each step. The examples use Auth0 for applicant authentication.

## Login flow

The user is on the home page (`/programs`) and clicks the "Log in" button. Here are resulting server logs:

```
1. [info] loggingfilter - GET	/applicantLogin	65ms	302 -> https://civiform-staging.us.auth0.com/authorize?response_mode=form_post&redirect_uri=...&...
2. [warn] o.p.o.p.c.TokenValidator - Preferred JWS algorithm: null not available. Using all metadata algorithms: [HS256, RS256, PS256]
3. [error] o.p.c.e.DefaultCallbackLogic - Unable to renew the session. The session store may not support this feature
4. [info] loggingfilter - POST	/callback/generic-oidc	719ms	303 -> /
5. [info] loggingfilter - GET	/	9ms	303 -> /programs
6. [info] loggingfilter - GET	/programs	33ms	200
```

Line 1: the "Log in" button hits the `/applicantLogin` [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L225). The `LoginController` uses the configured `pac4j` client to [compute](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/LoginController.java#L98-L99) the redirect target, which in this case, is an Auth0 target.

Line 2: Our `pac4j` config has not specified a preferred JWS algorithm; harmless.

Line 3: The `PlayCookieSessionStore` does not support session renewal; harmless.

Line 4: The Auth0 flow posts the user credentials back to the URL on our server that was provided in the `/authorize` request on Line 1. The CiviForm-specific `CallbackController` [invokes](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/CallbackController.java#L23) the `pac4j` `CallbackController`. This causes the registered OIDC profile creator to [`create()`](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/auth/oidc/CiviformOidcProfileCreator.java#L180-L207) an OIDC profile for the applicant and merge it with the guest profile that was already present in the browser. Our `CallbackController` then [redirects](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/CallbackController.java#L39) the browser to the home page. This response contains a `Set-Cookie` header for `PLAY_SESSION` that includes the `pac4j` profile.

Line 5: The homepage redirect hits the `/` [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L13), invoking `HomeController.index()`. The [redirect target](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/HomeController.java#L86) is computed by [`ApplicantRoutes.index()`](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/applicant/ApplicantRoutes.java#L58-L65). Since the applicant ID is present in the profile, it [returns](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/applicant/ApplicantRoutes.java#L63C43-L63C76) the [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L151) for `ApplicantProgramsController.index()`, which is `/programs`.

Line 6. The `/programs` route is rendered per normal Play behavior.