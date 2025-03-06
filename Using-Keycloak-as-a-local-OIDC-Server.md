## Background

We currently a small custom fake OIDC server build on the nodejs oidc-provider. In many cases it serves its purpose, but it is not a full featured. There are cases, especially when testing OIDC aspects of CiviForm that it is lacking.

[Keycloak](https://www.keycloak.org/) is an open source identity and access management server. Within Keycloak multiple `realms` can be created to have fully isolated configuration and management. A default master realm exists for global configuration management.

For local development Keycloak is configured to be used as a local OIDC server for both applicant and admin. Each have completely separate realms. This mimics real world installations.

> [!TIP]
> **The dev-oidc server we currently use is still here and is the default.** That is unlikely to change anytime soon.

## Setup

One time setup step, but if you already have CiviForm running this should already be done. Must edit `/etc/hosts` and add

```
127.0.0.1 dev-oidc
```

## Running CiviForm with Keycloak

To start Civiform with Keycloak, run `bin/run-dev --keycloak`. Everything is fully configured and should just work. 

### Logging in to CiviForm

Log in with the standard login links for both admin and applicant. Do not use the links in the Dev Tools panel.

### Creating accounts on CiviForm

New applicant accounts can be created with the standard Create Account link in the application.

Adding new CiviForm Admin or Program Admin users requires going to the admin realm.

## Configuration

> [!NOTE]
> All keys/secrets/passwords are for local development environments and are safe to store.

### Master Realm

Item             | Value
-----------------|---------------------
Master realm URI | http://dev-oidc:3390
username         | admin
password         | password

### Admin Realm
Item          | Value
--------------|-------------------------------------------------------------------------
Realm Name    | admin-realm
Discovery URI | http://dev-oidc:3390/realms/admin-realm/.well-known/openid-configuration
Client ID     | admin-client
Client Secret | 6YgUE89gbd1KeCPAuCjnU1v4AmiI4IcP

### Applicant Realm
Item          | Value
--------------|-----------------------------------------------------------------------------
Realm Name    | applicant-realm
Discovery URI | http://dev-oidc:3390/realms/applicant-realm/.well-known/openid-configuration
Client ID     | applicant-client
Client Secret | 9ahHVoq5qu6Fussz1lf2AgLIzwrfLNqc

### Pre-defined User Accounts

Realm           | User Type          | User name      | Password
----------------|--------------------|----------------|---------
Admin Realm     | Civiform Admin     | civiformadmin1 | password
Admin Realm     | Program Admin      | programadmin1  | password
Applicant Realm | Standard Applicant | applicant1     | password

