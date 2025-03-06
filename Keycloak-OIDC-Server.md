## Add the option of using Keycloak as local applicant and admin OIDC

> [!NOTE]
> All keys/secrets/passwords are for local development environments and are safe to store.

Uses [keycloak](https://www.keycloak.org/) as a local OIDC server for both applicant and admin. Each have completely separate realms.

**The dev-oidc server we currently use is still here and is the default.** That is unlikely to change anytime soon.

### Using Keycloak

One time setup step, but if you already have CiviForm running this should already be done. Must edit `/etc/hosts` and add

```
127.0.0.1 dev-oidc
```

Then run `bin/run-dev --keycloak`. Everything should just work.

## Configuration

### Master Realm
Item | Value
-|-
Master realm URI | http://dev-oidc:3390
username | admin
password | password

### Admin Realm
Item | Value
-|-
Realm Name | admin-realm
Discovery URI | http://dev-oidc:3390/realms/admin-realm/.well-known/openid-configuration
Client ID | admin-client
Client Secret | 6YgUE89gbd1KeCPAuCjnU1v4AmiI4IcP

### Applicant Realm
Item | Value
-|-
Realm Name | applicant-realm
Discovery URI | http://dev-oidc:3390/realms/applicant-realm/.well-known/openid-configuration
Client ID | applicant-client
Client Secret | 9ahHVoq5qu6Fussz1lf2AgLIzwrfLNqc

### Pre-defined User Accounts

Realm | User Type | User name | Password
-|-|-|-
Admin Realm | Civiform Admin | civiformadmin1 | password
Admin Realm | Program Admin | programadmin1 | password
Applicant Realm | Standard Applicant | applicant1 | password
