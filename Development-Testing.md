
Below are ways to locally evaluate how the system works with external resources.

These assume you're running a local dev server using `bin/run-dev`.

Many of these will assume you have the referenced host name in your /etc/hosts file and any browser proxies turned off as it blocks the /etc/hosts routes.

## Authentication

We run a local fake OIDC that you can use to log in with fake credentials.

1. Click the `Log In` button
1. Enter any username and password to make a new account or re-use a previous one, then click `Sign In`
1. Click `Continue` on the scopes Authorization page

You should now be logged in as a named Applicant.  You can re-login as that applicant to see previous submissions and otherwise exercise flow that require a non-guest applicant.

### Scopes

By default the fake OIDC is asked for data from the scopes `openid`, `profile`, and `email`.

Optionally, you can also include the `phone` scope to get back a phone number. To do this either set the environment variable `APPLICANT_OIDC_ADDITIONAL_SCOPES` or `applicant_generic_oidc.additional_scopes` in one of the [conf files](https://github.com/civiform/civiform/blob/main/server/conf/helper/auth.conf#L69-L70) for the environment you need.

## Email

Sent emails can be viewed at: http://localhost:4566/_aws/ses/

To view the output nicer you can use the [JSON Formatter](https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa?hl=en) extension

You can also get the emails from `bin/localstack/get-emails`, and clear them with `bin/localstack/delete-emails`

## File Upload

Make sure to add `localstack` and `azurite` to `/etc/hosts` prior to trying file upload within the dev stack. See [these docs](Getting-started#setting-up-routing-for-local-testing) for details.

## Maps Questions

Enable the maps question feature flag by including `MAP_QUESTION_ENABLED=true` in your `docker-compose.dev.yml` file:

```
  civiform:
    build: .
    volumes: *sbt-volumes
    stdin_open: true # docker run -i
    tty: true # docker run -t
    restart: always
+    environment:
+      - MAP_QUESTION_ENABLED=true
    ports:
      - 9000:9000
      - 8457:8457
      - 50000:50000
```

Use the mock-web-services [GeoJSON Endpoint](https://github.com/civiform/civiform/wiki/Mock-Web-Services#geojson-endpoint) when creating a new map question:

```
http://mock-web-services:8000/geojson/data
```

## Run locally with the production image

Since we build the production image differently from the dev image, sometimes bugs only show up in staging/prod and not dev. In order to run the dev environment, but with the production image, run `bin/run-dev --prod`. Note that since we only build the prod image for linux/amd64, this will run in emulation on M1 Macs and you may see things run slowly.

## Deploy a branch to staging

Some changes are difficult to test confidently in dev or hermetic testing environments. Usually these changes involve integrations with 3rd party services such as identity providers, ArcGIS servers, etc (note that cloud provider integrations can and should be tested locally using emulators). In cases where a developer is making such changes, they should build a prod image based on the branch they're working from and deploy it to a staging environment where they can exercise the integration with the relevant external service.

To build a prod image from your development branch:

1. Push your changes to a branch on github
1. Run [this workflow](https://github.com/civiform/civiform/actions/workflows/build-push-image-from-branch.yml) using your branch name for "The name of the branch to build from" (use the default `main` branch for "Use workflow from").
1. When the workflow succeeds, there will be an image on [Docker hub](https://hub.docker.com/r/civiform/civiform/tags) tagged with `:DEV-[some hash]-[your branch name]`.
1. Push a branch to https://github.com/civiform/civiform-staging-deploy that updates the [`CIVIFORM_VERSION`](https://github.com/civiform/civiform-staging-deploy/blob/main/aws_staging_civiform_config.sh#L37) variable to the tag name (not including the `:` prefix).
1. Run the [staging deploy workflow](https://github.com/civiform/civiform-staging-deploy/actions/workflows/aws_deploy.yaml) specifying the name of your branch with the updated `CIVIFORM_VERSION` value