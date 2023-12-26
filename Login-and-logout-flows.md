This page shows server logs for sample login and logout flows and explains each step. The examples use Auth0 for applicant authentication.

The initial flow for a guest user is the same as the steps in the [Logout flow](#logout-flow), starting at line 2.

A tech talk giving an overview of authentication in CiviForm is available [here](https://drive.google.com/file/d/1F0MNMmf_L50VMPH0CRktqE7qzAUcQE9s/view?usp=drive_link).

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

Line 6: The `/programs` route is rendered per normal Play behavior.

## Logout flow

The user clicks "Logout" (or a guest user chooses "End session").

```
1. [info] loggingfilter - GET	/logout	24ms	302 -> http://localhost:9000/
2. [info] loggingfilter - GET	/	9ms	303 -> /callback?client_name=GuestClient
3. [info] loggingfilter - GET	/callback?client_name=GuestClient	4ms	303 -> /callback?client_name=GuestClient
4. [error] o.p.c.e.DefaultCallbackLogic - Unable to renew the session. The session store may not support this feature
5. [info] loggingfilter - GET	/callback?client_name=GuestClient	20ms	303 -> /
6. [info] loggingfilter - GET	/	17ms	303 -> /applicants/3/edit
7. [info] loggingfilter - GET	/applicants/3/edit	29ms	303 -> /programs
8. [info] loggingfilter - GET	/programs	33ms	200
```

Line 1: The `/logout` [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L229) invokes the `pac4j` `LogoutController` to perform [local or central](https://www.pac4j.org/docs/logout-endpoint.html) logout, based on [configuration](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/modules/SecurityModule.java#L92-L93). This controller then redirects to the our home page, as configured [here](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/modules/SecurityModule.java#L81). This also clears the `pac4j` profile from the Play session cookie. (Other session attributes are not cleared at this time.)

Line 2: The homepage redirect hits the `/` [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L13), invoking `HomeController.index()`. Since the `pac4j` profile is missing from the session, the controller [initiates](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/HomeController.java#L56) the flow to create a guest session. This [redirects](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/auth/DefaultToGuestRedirector.java#L21) the user to the `GuestClient` callback URL with a [new session](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/auth/DefaultToGuestRedirector.java#L22).

Line 3: As the `GuestClient` callback URL is processed, the `SessionIdFilter` is invoked. Since this is a new session, the session id is not yet present, so it [populates](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/filters/SessionIdFilter.java#L48) a session id. Since Play sessions are immutable, the filter then sends a redirect to the browser (with the same target URL), but with the `Set-Cookie` header to populate the session id.

Line 4: The `PlayCookieSessionStore` does not support session renewal; harmless.

Line 5: The `GuestClient` callback URL is processed again. This time, the `SessionIdFilter` [leaves it alone](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/filters/SessionIdFilter.java#L38) this time. The `GuestClient` has [configured](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/auth/GuestClient.java#L40-L41) a default authenticator which creates a new applicant and matching `pac4j` profile and [redirects](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/auth/GuestClient.java#L43) to the home page. This `redirect` response will include the user profile in the session cookie.

Line 6: The homepage redirect hits the `/` [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L13), invoking `HomeController.index()`. In this case, `ApplicantData` does not have a preferred locale set, so we [redirect](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/HomeController.java#L89-L91) to the [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L147) for `ApplicantInformationController.setLangFromBrowser()`.

Line 7: This route looks like the legacy applicant URL schema, starting with `/applicants/:id`, but that's okay, because the controller always [redirects](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/applicant/ApplicantInformationController.java#L102), so this is a transient URL. In this example, the [redirect target](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/HomeController.java#L86) is computed by [`ApplicantRoutes.index()`](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/applicant/ApplicantRoutes.java#L58-L65). Since the applicant ID is present in the profile, it [returns](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/app/controllers/applicant/ApplicantRoutes.java#L63C43-L63C76) the [route](https://github.com/civiform/civiform/blob/e9f8449aaa13f6402ad41fb3acc14a8b33ad8eff/server/conf/routes#L151) for `ApplicantProgramsController.index()`, which is `/programs`.

Line 8: The `/programs` route is rendered per normal Play behavior.
