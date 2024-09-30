This page explains how sessions work in CiviForm.

## Related content

* [[Authentication providers]]
* [[Login and logout flows]]
* [Session replay design doc](https://docs.google.com/document/d/1AOEebYiUVKnVfmO1JgutflyM3vZ_ltoVecH7TUhyhaE)
* [Session timeout design doc](https://docs.google.com/document/d/1MU29BEZQnxW1b-BochVlyBlVOlSnsgy1dQbA_cmsO4I)
* Authentication in CiviForm - [slides](https://docs.google.com/presentation/d/1uE95dnHztlITlLmgy9f_QIlMz_m0Bg4HGIvq7pmMI2U), [recording](https://drive.google.com/file/d/1F0MNMmf_L50VMPH0CRktqE7qzAUcQE9s/view)

## Concepts

* A **session** is a general web concept used to refer to a user's visit to a web site.
* A **[Play session](https://www.playframework.com/documentation/2.9.x/ScalaSessionFlash)** is a construct that stores information about a user's **session**. It is [stored client-side in a browser cookie](https://www.playframework.com/documentation/2.9.x/SettingsSession) in a signed JWT format. You can read your Play session by visiting the `/dev/session` URL in a non-prod CiviForm environment.
* A **[user profile](https://www.pac4j.org/docs/user-profile.html)** or **profile** is a [pac4j](https://www.pac4j.org/) construct that stores information about a user. CiviForm uses [pac4j's PlayCookieSessionStore](https://github.com/pac4j/play-pac4j/blob/70f154f01c40f570f1d9c03b2adb85654ef46d4c/shared/src/main/java/org/pac4j/play/store/PlayCookieSessionStore.java) to store the **profile** in the **Play session**. You can read your profile by visiting the `/dev/profile` URL in a non-prod CiviForm environment.

## Sessions in CiviForm

CiviForm mainly uses the pac4j profile to store session-related content, such as the user's role (e.g. applicant, admin) and identity (e.g. name, email address). Profiles are created for both guest and logged-in users. A profie can be created two ways:

* The user visits a page covered by [CiviFormProfileFilter](https://github.com/civiform/civiform/blob/e3cf9eb8b4a142751b0f1885f6b9535b0907e3d5/server/app/filters/CiviFormProfileFilter.java), which automatically creates a guest profile for the user.
* The user [logs in as an applicant or admin](https://github.com/civiform/civiform/wiki/Login-and-logout-flows), and pac4j's [callback endpoint](https://www.pac4j.org/docs/callback-endpoint.html) creates the profile.

CiviForm sessions are client-side, which means the server is generally stateless. However, two features require server state:

* [Enhanced OIDC logout](https://github.com/civiform/civiform/wiki/Authentication-Providers#enhanced-oidc-logout) ([original design doc](https://docs.google.com/document/d/1K2bZSYgoExJgAs-oVf4CkqQ6ZFoVY9fvN8fwRMzQwBQ)) requires storing a token for each session to send to the auth provider at logout time.
* [Session replay prevention](https://docs.google.com/document/d/1AOEebYiUVKnVfmO1JgutflyM3vZ_ltoVecH7TUhyhaE) requires storing a session ID so that the session can be invalidated on logout.

Neither Play nor pac4j has a concept of session ID, so CiviForm [generates one using `UUID`](https://github.com/civiform/civiform/blob/1e5d63ff48e4cd4ab199f909004b7fc9fdc49509/server/app/auth/CiviFormProfileData.java#L36) and stores it in the pac4j profile.
