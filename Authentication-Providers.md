- [Getting started exercise](#getting-started-exercise)
- [Admin Authentication](#admin-authentication)
  * [Azure AD and ADFS (OIDC)](#azure-ad-and-adfs-oidc)
    + [Configure Azure AD](#configure-azure-ad)
    + [Configure CiviForm](#configure-civiform)
    + [Test admin authentication](#test-admin-authentication)
  * [Generic OIDC](#generic-oidc)
  * [Generic OIDC example: Okta](#generic-oidc-example-okta)
- [Applicant Authentication](#applicant-authentication)
  * [Oracle IDCS](#oracle-idcs)
    + [Logout](#logout)
  * [Generic OIDC (OIDC)](#generic-oidc-oidc)
    + [Identity Provider Configuration](#identity-provider-configuration)
    + [Generic OIDC example: Auth0](#generic-oidc-example-auth0)
    + [Generic OIDC example: Google Identity](#generic-oidc-example-google-identity)
  * [Login.gov (OIDC)](#logingov-oidc)
    + [Logout](#logout-1)
  * [LoginRadius (SAML)](#loginradius-saml)
    + [Service Provider Configuration](#service-provider-configuration)
    + [Identity Provider Configuration](#identity-provider-configuration-1)
  * [Via Terraform Setup](#via-terraform-setup)
- [Logout](#logout-2)
  * [Central logout](#central-logout)
  * [Enhanced OIDC logout](#enhanced-oidc-logout)
- [Authentication code structure](#authentication-code-structure)
  * [OIDC profile creators](#oidc-profile-creators)
  * [AdminAuthClient and ApplicantAuthClient](#adminauthclient-and-applicantauthclient)
  * [Provider classes](#provider-classes)
  * [Adding a new IdP](#adding-a-new-idp)
- [Authority ID](#authority-id)
  * [LoginRadius NameID](#loginradius-nameid)
- [Profile adapters](#profile-adapters)
  * [SamlCiviformProfileAdapter](#samlciviformprofileadapter)
- [Testing](#testing)
- [Debugging](#debugging)
- [Importing Applicant Phone Number](#importing-applicant-phone-number)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

CiviForm supports applicant and admin authentication via OpenID Connect (OIDC). We use [pac4j](https://www.pac4j.org/) for auth which hides most of the gritty details. But many auth providers deviate from the [OpenID specifications](https://openid.net/connect/). In those cases, we need to dig into the spec to debug and fix issues. You can find debugging tips at the end of this page.

Below, we'll go over the implementation and configuration steps for currently supported authentication providers. A CiviForm deployment should have exactly one admin authentication provider and one applicant authentication provider configured.

## Getting started exercise

To familiarize yourself with OIDC, it is useful to go through a setup using any OIDC provider. Setup across all providers roughly resemble one another. For practice purposes, use https://auth0.com. CiviForm uses it on staging instances. Steps:

1. **Get access to CiviForm auth0.com account.**  
   Ask someone on the team to add you to the account (Settings -> Tenant Members -> Add member).
2. **Create a test application.**  
    1. Create a test application on auth0.com by going to the [Applications](https://manage.auth0.com/dashboard/us/civiform-staging/applications) page and clicking "Create Application".
    1. The Domain, Client ID, and Client Secret are fixed, and will be used in your Civiform config.
    1. For Allowed Callback URLs, enter `http://localhost:9000/callback/auth0`.
    1. For Allowed Logout URLs, enter `http://localhost:9000/`. 
3. **Configure local CiviForm in [docker-compose.yml](https://github.com/civiform/civiform/blob/main/docker-compose.yml).**  
    1. Set `CIVIFORM_APPLICANT_IDP=auth0`
    1. Set `APPLICANT_OIDC_PROVIDER_NAME=generic-oidc`.
    1. Set `APPLICANT_OIDC_CLIENT_ID` to the Client ID from the auth0 config for your test application.
    1. Set `APPLICANT_OIDC_CLIENT_SECRET` to the Client Secret from the auth0 config for your test application.
    1. Set `APPLICANT_OIDC_DISCOVERY_URI=https://civiform-staging.us.auth0.com/.well-known/openid-configuration`.
    1. **Do not merge these settings --- just use them for local testing.**
4. **Run CiviForm and test log in.**  
   You should be redirected to auth0.com and go through the login process. At the end, you should be redirected back to CiviForm.
   
## Admin Authentication

Specify which authentication mechanism is supported by the Identity Provider for admininstrator access:

```
# OPTIONAL
# Identity provider to use to authenticate and authorize admins.
# Valid values are "adfs" and "generic-oidc-admin". Default is "adfs".
# export CIVIFORM_ADMIN_IDP="adfs"
```

### Azure AD and ADFS (OIDC)

Azure Active Directory (Azure AD) is an identity provider designed by Microsoft. Active Directory Federation Services (ADFS) is a companion tool for single sign on.

Below, you'll find instructions on how to use Azure AD to authenticate applicants and Program Admins in CiviForm. The high-level steps are:

1. Create an app in Azure AD
2. Create a group that contains CiviForm admins
3. Update the CiviForm server config to use the app and the group you created

These instructions are one example of how to get basic authentication working. Administrators are encouraged to adapt Azure AD to fit their needs.

#### Configure Azure AD

1. Login to [Azure Portal](https://portal.azure.com/), go to "Active Directory" => "App Registrations" and create a new app. During creation, set the `Redirect URI` to _https://your-civiform-domain.gov/callback/AdClient_ replacing the domain with your actual domain. The path `/callback/AdClient` is mandatory.
<details>
  <summary>Screenshots</summary>

  ![image](https://user-images.githubusercontent.com/252053/191863121-80b03cc5-dbfa-4929-b117-78c76142ceef.png)
   ![image](https://user-images.githubusercontent.com/252053/191863133-cb396bb2-04cf-45a1-9d3a-1b805bcbab1c.png)

</details>

2. Go to the newly created app => Authentication and enable `ID tokens`. 
<details>
  <summary>Screenshots</summary>

  ![image](https://user-images.githubusercontent.com/252053/191863376-d342092d-db5e-4111-96fa-a7fa751ed15f.png)
</details>

3. Go to the "Token configuration" section and add the following claims:
    *  Optional claims: `acct`, `email`. These determine what information about the user will be sent to CiviForm.
    *  Groups claims: `Security groups`. These allows CiviForm to authenticate via a security group.

<details>
  <summary>Screenshots</summary>

  ![image](https://user-images.githubusercontent.com/252053/191863628-6414d71b-c396-4628-8be6-6c58939f8f9b.png)
  ![image](https://user-images.githubusercontent.com/252053/191863646-3d3c5e76-0510-48d2-9b78-bf27e18659e0.png)
</details>

4. Go to "Certificates & secrets" and create a new secret that will be used by CiviForm when it talks to Azure AD. Write down the secret value somewhere temporarily. You will need to provide it to CiviForm. If you don't write it down and refresh the page, the value won't be accessible anymore, but you can always create a new secret. 

<details>
  <summary>Screenshots</summary>     

  ![image](https://user-images.githubusercontent.com/252053/191864014-83385f7a-2c1b-4d29-8bbc-4506f6fd3631.png)
</details>

5. Go to "Overview" and write down `Application (client) ID` and `OpenID Connect metadata document`. They will be used later.

<details>
  <summary>Screenshots</summary>     

  ![image](https://user-images.githubusercontent.com/252053/191864534-c79c78bd-effe-40b2-a22c-ecf6aa535698.png)
</details>

6. We are done with setting up the Azure AD app. Now go to Azure "Groups" and create a new security group. That group will contain members that have CiviForm Admin access when they log into CiviForm. Other users, who are not members of that group, will be considered Program Admins. They need to be assigned to particular programs by a CiviForm Admin to see programs, since by default they don't have access to any programs. Once you created the group, write down its ID. It will be used later.

<details>
  <summary>Screenshots</summary>     

  ![image](https://user-images.githubusercontent.com/252053/191864859-1cd54843-6469-4cf8-b698-adc8a9937bb9.png)
</details>

Below is the list of variables that we need after setting up Azure AD to integrate with CiviForm.

* `OpenID Connect metadata document` URL from step 5.
* `Application (client) ID` from step 5.
* `Client Secret` from step 4.
* `Admin Group object ID` from step 6.

#### Configure CiviForm

Now we need to update the CiviForm server to use the values we used earlier.

1. Open the `civiform_config.sh` file and set the following variables:
```sh
# Set to the "OpenID Connect metadata document" URL from step 5.
export ADFS_DISCOVERY_URI="https://login.microsoftonline.com/11111111-2222-3333-4444-555555555555/v2.0/.well-known/openid-configuration"

# Set to the group Object ID from step 6.
export ADFS_ADMIN_GROUP="4294249d-6d31-4ba1-871a-0cefc3f6327f"

# Set the following variables to these values to make it work with Azure AD. 
export ADFS_ADDITIONAL_SCOPES=""
export AD_GROUPS_ATTRIBUTE_NAME="groups"
```

2. Update `Client ID` and `Client Secret`. They are not exposed in the config and can be found in the Secrets Manager. Find secrets that end with `adfs_client_id` and `adfs_secret`. 
  * Update `adfs_client_id` to be `Application (client) ID` from step 5.
  * Update `adfs_secret` to `Client Secret` value from step 4.

3. Redeploy CiviForm to pickup the updated value. Ensure that it starts healthy.

#### Test admin authentication

To test admin authentication, try the following:

1. In Azure, add yourself to the security group you created in "Configure Azure AD" step 6. Go to the CiviForm login page and click `Admin login`. It should take you through the Microsoft login flow and redirect back to CiviForm. You should see tabs like "Programs" and "Questions" indicating that you logged in as a CiviForm Admin.
2. Logout from CiviForm. In Azure, remove yourself from the security group and try logging in as an admin again. It should take you through the Microsoft login flow and redirect back to CiviForm. You should see "Your programs" and no tabs like "Programs" or "Questions".

If authentication is not working - take a look at [Debugging tips](#debugging) below.

### Generic OIDC

You can use the generic OIDC implementation with any OIDC-based Authentication provider. 
See the full config [in code](https://github.com/civiform/civiform-deploy/blob/80bf307ba4b42640009f87a41ad10aaaf7a10d12/civiform_config.example.sh#L356-L410).

Important values in your `civiform_config.sh`:
```sh
  export CIVIFORM_ADMIN_IDP='generic-oidc-admin' # tell civiform to use the generic OIDC adaptor, enabling the `ADMIN_OIDC_` config values
  export ADMIN_OIDC_PROVIDER_NAME='provider_name' # this value will be appended to callback URLs
  export ADMIN_OIDC_DISCOVERY_URI='https://{auth_provider_hostname}/.well-known/openid-configuration'  # provided by your OIDC provider
 
  # Different modes (defaults shown):
  export ADMIN_OIDC_RESPONSE_MODE='form_post'
  export ADMIN_OIDC_RESPONSE_TYPE='id_token'
  export ADMIN_OIDC_ADDITIONAL_SCOPES=''
```

### Generic OIDC example: Okta

Here is an example of configuring the Generic OIDC mechanism for a specific provider: Okta. This example is for authenticating admins, but the same concepts hold for authenticating applicants.

**Configure Okta:**

1. Log into Okta as an (Okta) admin.

2. Under "Applications / Applications", choose "Create App Integration".
<details>
  <summary>Screenshots</summary>

  ![image](https://github.com/civiform/civiform/assets/1391583/ede876d4-9f0a-4a7f-b38e-f1730b35c626)
</details>

3. Specify the Sign-in method as OIDC, with Application Type of Web Application.
<details>
  <summary>Screenshots</summary>     
 
 ![image](https://github.com/civiform/civiform/assets/1391583/5baba755-2916-4e98-809d-adc662319897)
</details>

4A. Under "General Settings", choose a descriptive name. For Grant type, "Authorization Code" is always on. Also choose "Implicit (hybrid)".

4B. Under `Login / Sign-in redirect URIs`, add the URL(s) of your CiviForm server(s), with a path of `/callback/Okta`.

4C. Under `Login / Sign-out redirect URIs`, add the URL(s) of the home of your CiviForm server(s).

4D. Under Assignments, choose "Skip group assignment for now".

4E. Click "Save".

<details>
  <summary>Screenshots</summary>     
 
  ![image](https://github.com/civiform/civiform/assets/1391583/76e7f9e2-47de-4c3c-a4dc-318eeea8acba)

  ![image](https://github.com/civiform/civiform/assets/1391583/4562cba7-80dc-4768-952e-eb2e18a982d1)
</details>

This will display an overview of the created app integration. Do not check "Require PKCE as additional verification". The client ID and client secret will be required in subsequent steps.

<details>
  <summary>Screenshots</summary>     

  ![image](https://github.com/civiform/civiform/assets/1391583/4383021a-490a-412e-853c-2db924dc627b)
</details>

5. Under "Directory / Groups" in the sidebar, add a new group, if required, to represent the set of users authorized to administer CiviForm. (Note: [CiviForm admins](https://docs.civiform.us/user-manual/civiform-admin-guide) can create, publish, and maintain forms for programs.) Take note of the group name, as it will need to be configured within CiviForm. Add the appropriate users to this new group.

6. From the "Directory / Groups" page, click on the admin group. Click the Applications tab on this page. Click "Assign applications".

<details>
  <summary>Screenshots</summary>     

  ![image](https://github.com/civiform/civiform/assets/1391583/01f5ebd3-3db5-4a54-9193-b2aa32bfaef0)
</details>

* Assign the application created in the first step to this new group ([reference](https://help.okta.com/en-us/content/topics/users-groups-profiles/usgp-assign-app-group.htm)). 

<details>
  <summary>Screenshots</summary>     

  ![image](https://github.com/civiform/civiform/assets/1391583/3435654b-bf38-4ecb-badb-dc201784dd93)

</details>

**Configure CiviForm:**

Two special settings are required for Okta:

1. We must explicitly request the `groups` scope in order to get a "Fat token" containing the groups claim ([reference](https://support.okta.com/help/s/article/Okta-Groups-or-Attribute-Missing-from-Id-Token?language=en_US)).
2. We must use [enhanced OIDC logout](#enhanced-oidc-logout) because Okta [requires](https://developer.okta.com/docs/reference/api/oidc/#request-parameters-8) the `id_token_hint` parameter in logout requests.

If you are a CiviForm developer and want to configure your local dev instance to use Okta for admin authentication, follow these instructions:

<details>
  <summary>Configuration</summary>

Set these variables in [`docker-compose.yml`](https://github.com/civiform/civiform/blob/main/docker-compose.yml), under `civiform / environment`:

```
CIVIFORM_ADMIN_IDP=generic-oidc-admin

ADMIN_OIDC_PROVIDER_NAME=Okta
ADMIN_OIDC_DISCOVERY_URI=https://{auth_provider_hostname}/.well-known/openid-configuration  # provided by Okta
 
ADMIN_OIDC_CLIENT_ID={client id from Okta config}
ADMIN_OIDC_CLIENT_SECRET={client secret from Okta config}

ADMIN_OIDC_RESPONSE_MODE=form_post
ADMIN_OIDC_RESPONSE_TYPE=id_token
ADMIN_OIDC_USE_CSRF=true
ADMIN_OIDC_ADDITIONAL_SCOPES=groups
ADMIN_OIDC_ADMIN_GROUP_NAME={name of CiviForm admin group created in Okta config}
ADMIN_OIDC_ENHANCED_LOGOUT_ENABLED=true
```

> [!WARNING]  
> Do not push these changes to GitHub, as they contain secret information.

</details>

If you are deploying a CiviForm instance, follow these instructions:

<details>
  <summary>Configuration</summary>

Modify `civiform_config.sh` to hold these values:

```sh
export CIVIFORM_ADMIN_IDP='generic-oidc-admin'

export ADMIN_OIDC_PROVIDER_NAME='Okta'
export ADMIN_OIDC_DISCOVERY_URI='https://{auth_provider_hostname}/.well-known/openid-configuration'  # provided by Okta
export ADMIN_OIDC_CLIENT_ID='...' # from Okta app integration config
 
export ADMIN_OIDC_RESPONSE_MODE='form_post'
export ADMIN_OIDC_RESPONSE_TYPE='id_token'
export ADMIN_OIDC_USE_CSRF='true'
export ADMIN_OIDC_ADDITIONAL_SCOPES='groups'
export ADMIN_OIDC_ADMIN_GROUP_NAME='{name of CiviForm admin group created in Okta config}'
export ADMIN_OIDC_ENHANCED_LOGOUT_ENABLED='true'
```

When you run the `bin/deploy` script, you will be prompted for the admin client secret. Enter the value from the Okta app integration config page at that time.

</details>

***

## Applicant Authentication

### Oracle IDCS 

Oracle IDCS (Identity and Cloud Service) is a cloud service for identity and access management. It provides single sign on services.

#### Logout

Logout integration for IDCS does not use the normal flow where the logout URL is read from the discovery metadata file. Instead we override the logout URL using `APPLICANT_OIDC_OVERRIDE_LOGOUT_URL` set to a hardcoded value.

### Generic OIDC (OIDC)

You can use the generic OIDC implementation with any OIDC-based Authentication provider. 
See the full config [in code](https://github.com/civiform/civiform/blob/d9ad85885b38d0176f85822fd472bd27cc398a95/server/conf/application.conf#L91-L115).

Important values in your civiform_config.sh:
```sh
  export APPLICANT_AUTH_PROTOCOL='oidc'   # this is a terraform configuration, to make sure resources are configured properly
  export CIVIFORM_APPLICANT_IDP='generic-oidc' # tell civiform to use the generic OIDC adaptor, enabling the `APPLICANT_OIDC_` config values
  export APPLICANT_OIDC_PROVIDER_NAME='provider_name' # this value will be appended to callback URLs
  export APPLICANT_OIDC_DISCOVERY_URI='https://{auth_provider_hostname}/.well-known/openid-configuration'  # provided by your OIDC provider
 
  # Different modes (defaults shown):
  export APPLICANT_OIDC_RESPONSE_MODE='form_post'
  export APPLICANT_OIDC_RESPONSE_TYPE='id_token token'
  export APPLICANT_OIDC_ADDITIONAL_SCOPES=''
```

#### Identity Provider Configuration
Most Identity providers will need these URLs:
* Login: https://{your_civiform_url}/**loginForm**
* Callback: https://{your_civiform_url}/**callback**/**${APPLICANT_OIDC_PROVIDER_NAME}**. # substitute provider name from your config.
* Logout: https://{your_civiform_url}/**logout**

#### Generic OIDC example: Auth0

Here, you'll find instructions for how to setup Auth0 authentication. It assumes that you already have an Auth0 account. General Auth0 information can be found [here](https://auth0.com/docs/)

1. In the applications tab, create an application, with the type as "Regular Web Applications"
2. In the settings section, you'll be able to find the Client ID and Client Secret, which you'll later input into AWS Secrets Manager
3. In the application URIs section, you'll add the following values (with {your_civiform_url} swapped for your site link, i.e. https://staging-aws.civiform.dev)
   * Application login URI: {your_civiform_url}/loginForm
   * Allowed callback URLs: {your_civiform_url}/callback/OidcClient
   * Allowed logout URLs: {your_civiform_url}/logout
   * Allowed web origins: {your_civiform_url}
4. In the Authentication > Social Connections section, you can optionally add social connections and enable them for your application. This will add the option to sign in with other providers (see example here)
5. Copy the values from step 2 and navigate to AWS secrets manager to replace the following values by clicking on the secret, clicking retrieve secret value and selecting edit:
   * {your_civiform_instance_name}_admin_oidc_client_id 
   * {your_civiform_instance_name}_admin_oidc_client_secret
6. In your config.sh file, set the following values, with the Auth0 tenant name set to the name of your tenant:
```
export CIVIFORM_APPLICANT_IDP="generic-oidc"
export APPLICANT_OIDC_PROVIDER_NAME="OidcClient"
export APPLICANT_OIDC_DISCOVERY_URI="https://[AUTH0_TENANT_NAME].us.auth0.com/.well-known/openid-configuration"
export APPLICANT_OIDC_RESPONSE_MODE="form_post"
export APPLICANT_OIDC_RESPONSE_TYPE="id_token token"
```
7. Run the deploy script and clicking login should redirect to the Auth0 login page

#### Generic OIDC example: Google Identity

Here, you'll find instructions for how to set up authentication with Google Identity. 

1. Follow instructions [here](https://developers.google.com/identity/openid-connect/openid-connect#getcredentials) to get the client ID and secret value
2. When setting credentials, add the following redirect URI: `{your_civiform_url}/callback/OidcClient`
3. Copy the values from step 1 and navigate to AWS secrets manager to replace the following values by clicking on the secret, clicking retrieve secret value and selecting edit:
   * {your_civiform_instance_name}_admin_oidc_client_id 
   * {your_civiform_instance_name}_admin_oidc_client_secret
4. In your config.sh file, set the following values:
```
export CIVIFORM_APPLICANT_IDP="generic-oidc"
export APPLICANT_OIDC_PROVIDER_NAME="OidcClient"
export APPLICANT_OIDC_DISCOVERY_URI="https://accounts.google.com/.well-known/openid-configuration"
export APPLICANT_OIDC_RESPONSE_MODE="form_post"
export APPLICANT_OIDC_RESPONSE_TYPE="code token id_token"
```
5. Run the deploy script and clicking login should redirect to the sign in with google page


### Login.gov (OIDC)

Here, you'll find instructions for how to setup login.gov authentication. It assumes that you have access to the [login.gov sandbox](https://developers.login.gov/testing/). First, you'll need to create an app in the sandbox and configure it to work with your CiviForm instance.

1. Create a new app. 

<details>
  <summary>Screenshots</summary>
  
  ![image](https://user-images.githubusercontent.com/252053/193155267-d97c88bf-d530-48de-b139-20fd39ea0b94.png)
</details>

2. Use the following settings:
  * Authentication Protocol - OpenID Connect PKCE.
  * Attribute bundle - email.
  * Level of service and Default Authentication Assurance Level are up to you.

<details>
  <summary>Screenshots</summary>
  
  ![image](https://user-images.githubusercontent.com/252053/193155482-22e94d3b-43f8-415e-8c44-b0b22df2c23d.png)
</details>


3. Decide on an Issuer string. It will be used later as the client_id variable. No need to upload certificates as we are not using protocols relying on private keys.

<details>
  <summary>Screenshots</summary>
  
  ![image](https://user-images.githubusercontent.com/252053/193155703-21bc2f0f-ae3d-45c6-b976-ac0e69fe3f2e.png)
</details>

4. Add redirect URIs. You should add 2 URIs: _https://your-civiform-domain.gov/callback/LoginGov_ and _https://your-civiform-domain.gov/logout_. 

<details>
  <summary>Screenshots</summary>
  
  ![image](https://user-images.githubusercontent.com/252053/193155863-9591b2e2-50a0-4348-8006-7d967239f859.png)
</details>

5. Save the app. The page might return an error on saving. Still, the data is saved (you can refresh the page to see the app you just created).

6. Update the `Client ID` variable in your CiviForm deployment. AWS deployment: that variable is not exposed in the `civiform_config.sh`. Instead it can be found in the AWS Secrets Manager. Find the secret that ends with `applicant_oidc_client_id` and set it to the Issuer string you used in step 3.

7. Update `civiform_config.sh`: 
  * Set `CIVIFORM_APPLICANT_IDP` to `"login-gov"`.
  * Set `APPLICANT_OIDC_DISCOVERY_URI` to `"https://idp.int.identitysandbox.gov/.well-known/openid-configuration"`. Mentioned [here](https://developers.login.gov/oidc/#auto-discovery). For production deployment that value will needs to be updated to `"https://secure.login.gov/.well-known/openid-configuration"`.
  * Ensure that the appropriate [enhanced logout setting](https://github.com/civiform/civiform/wiki/Authentication-Providers#enhanced-oidc-logout) is set to `false` (or unset to use the default values).

8. Redeploy CiviForm to pickup the updated value. Ensure that it starts healthy.

9. Test applicant login flow. If it is not working, take a look at [Debugging tips](#debugging) below.

#### Logout

* Login.gov requires setting the `state` parameter in the logout request, even though in the docs it specified as optional.
* Login.gov does not support the `id_token_hint` parameter in the logout request. See [enhanced logout](https://github.com/civiform/civiform/wiki/Authentication-Providers#enhanced-oidc-logout) for more information.

### LoginRadius (SAML)

SAML authentication involves an exchange between an Identity Provider or IdP (LoginRadius), and a Service Provider or SP (CiviForm). In our application, we use SP-initiated SAML authentication, which means our application signs and sends a SAML request to LoginRadius to begin the auth process.

#### Service Provider Configuration

Follow the steps below to configure LoginRadius SAML auth on the SP side for a local dev instance:

* First, create a keystore using the Java keytool with the following command. Take note of the keystore password and private key password used, and set the `LOGIN_RADIUS_PRIVATE_KEY_PASS` and `LOGIN_RADIUS_KEYSTORE_PASS` environment variables.

```bash
keytool -genkeypair -alias civiform-saml -keypass <private-key-password>  -keystore civiformSamlKeystore.jks -storepass <keystore-password>  -keyalg RSA -keysize 2048 -validity 3650
```

* Next, navigate to the [LoginRadius Dashboard](https://dashboard.loginradius.com/getting-started). Click on "Get Your API Key and Secret", copy the API key, and set the `LOGIN_RADIUS_API_KEY` environment variable to the copied value.
* Finally set the `LOGIN_RADIUS_METADATA_URI` environment variable to the link `https://<login-radius-site-url>/service/saml/idp/metadata` (e.g. `https://civiform-staging.hub.loginradius.com/service/saml/idp/metadata`).

#### Identity Provider Configuration

To configure SAML on the IDP side for LoginRadius, navigate to the "Integration" section on the left sidebar, add a SAML outbound SSO integration and follow the instructions [linked here](https://www.loginradius.com/docs/single-sign-on/tutorial/federated-sso/saml/sp-initiated/).

* When configuring the integration, make note of the `SAML App Name` field, and set the `LOGIN_RADIUS_SAML_APP_NAME` environment variable.

> ![image](https://user-images.githubusercontent.com/19631367/155665020-88d4e1ca-9dc6-41ee-a852-1ae19b080e22.png)

* For the service provider certificate field, export the locally generated public certificate, and then copy the contents of the exported file:

```bash
keytool -exportcert -alias civiform-saml  -keystore civiformSamlKeystore.jks -rfc -file test.cert
pbcopy < test.cert
```

* Set the following attributes. Each attribute should be in the format `urn:oasis:names:tc:SAML:2.0:attrname-format:unspecified`

> ![image](https://user-images.githubusercontent.com/19631367/155667111-6ca9ac96-48cc-4f15-948b-26a615d4fa50.png)

* For local testing/development, the Service Provider Details section should have the following values.

> ![image](https://user-images.githubusercontent.com/19631367/155667445-223de285-906f-4624-bbd4-ea88612fcc14.png)

### Via Terraform Setup
The Terraform setup script should walk you through each step of this process so the manual set up is less necessary. If you mess up the initial IdP set up, you just have to generate the "Generate LoginRadius' Certificate and Key" via [open ssl commands documented here](https://www.loginradius.com/docs/single-sign-on/concept/saml-miscellaneous/certificate/) -- these get stored in the Id Provider Certificate Key and the Id Provider Certificate. They don't need to be stored anywhere on the CiviForm side. 

After that, you will need to redeploy Terraform and regenerate the Service Provider certificate containing the SP public key, which is given to the Login Radius, or the IdP (this is prompted in the setup). The setup script also takes the private key portion of the cert and puts it in a storage bucket, which is mounted as a volume that the application can access. This was implemented in [PR #2007](https://github.com/civiform/civiform/pull/2007).

When we generate the Service Provider secret/public key we password encrypt it with a "saml-keystore-pass." The private key password and the keystore password are the same value. Pac4j uses this password to protect the secret value and then knows how to grab the value via the following lines: 
```
config.setKeystoreResourceFilepath(configuration.getString("login_radius.keystore_name"));
config.setKeystorePassword(configuration.getString("login_radius.keystore_password"));
config.setPrivateKeyPassword(configuration.getString("login_radius.private_key_password"));
```

## Logout

### Central logout

CiviForm by default supports central logout, meaning that when applicant logs out from CiviForm, they will be redirected to the auth provider logout page so that they can be logged out from the auth provider as well. This feature is especially important on shared computers. Logout integrations turned out to be somewhat complicated and each auth provider required special treatment. It's possible that new auth providers will need additional debugging/adjusting as well. If central logout is not working and blocking other work, it can be disabled by setting `APPLICANT_OIDC_PROVIDER_LOGOUT=false`.

There was an [investigation](https://github.com/civiform/civiform/pull/4352), never completed, into the feasibility of removing `APPLICANT_OIDC_POST_LOGOUT_REDIRECT_PARAM`.

Spec: [OpenID Connect RP-Initiated Logout](https://openid.net/specs/openid-connect-rpinitiated-1_0.html).

### Enhanced OIDC logout

The OIDC specification [recommends](https://openid.net/specs/openid-connect-rpinitiated-1_0.html#rfc.section.2) setting the `id_token_hint` parameter in logout requests. This prevents potential attackers from logging users out of their accounts, as well as providing targeted logout for users logged in from more than one browser. However, identity providers have varying levels of support for this parameter, so this behavior is controlled by environment variables and server settings:

* `ADMIN_OIDC_ENHANCED_LOGOUT_ENABLED` - set to `true` to enable this behavior for the admin identity provider
* `APPLICANT_OIDC_ENHANCED_LOGOUT_ENABLED` - set to `true` to enable this behavior for the applicant identity provider

The default value for these settings is `false`.

> [!IMPORTANT]
> Enabling this setting for an identity provider that does not support the behavior will prevent users from being able to log out.

| Identity Provider | Support for enhanced logout |
| --- | --- |
| ADFS | recommended |
| Auth0 | recommended |
| IDCS | recommended |
| Login.gov | not supported |
| Okta | required |

## Authentication code structure

### OIDC profile creators

![Screenshot 2023-10-25 at 1 44 13 PM](https://github.com/civiform/civiform/assets/473671/95798f6b-759a-4b49-93b8-3595b790f4c2)

<!---
This diagram created with nomnoml.com, paste in and edit:

[OidcProfileCreator | Provided by pac4j library] -> [CiviformOidcProfileCreator]

[CiviformOidcProfileCreator | Abstract class that defines logic for creating CiviFormProfiles] -> [ApplicantProfileCreator | Generic logic for creating CiviFormProfiles for applicants and TIs]
[CiviformOidcProfileCreator] -> [AdfsProfileCreator | ADFS-specific logic for creating CiviFormProfiles for admins]
[CiviformOidcProfileCreator] -> [admin.oidc.applicant.GenericOidcProfileCreator | Generic logic for creating CiviFormProfiles for admins]

[ApplicantProfileCreator] -> [IdcsApplicantProfileCreator | IDCS-specific logic for creating CiviFormProfiles for applicants and TIs]
[ApplicantProfileCreator] -> [auth.oidc.applicant.GenericOidcProfileCreator | Generic logic for creating CiviFormProfiles for applicants]
--->

### AdminAuthClient and ApplicantAuthClient

[AdminAuthClient](https://github.com/civiform/civiform/blob/main/server/app/auth/AdminAuthClient.java) and [ApplicantAuthClient](https://github.com/civiform/civiform/blob/main/server/app/auth/ApplicantAuthClient.java) are the two annotation interfaces, the former for admin auth and the latter for applicant. They both implement the [IndirectClient interface](http://www.pac4j.org/apidocs/pac4j/3.1.0/org/pac4j/core/client/IndirectClient.html). This is a Pac4j abstract class. [Saml2Client](https://www.pac4j.org/apidocs/pac4j/3.0.1/org/pac4j/saml/client/SAML2Client.html) and [OidcClient](https://www.pac4j.org/apidocs/pac4j/3.7.0/org/pac4j/oidc/client/OidcClient.html) extend this parent class, so the ApplicantAuthClient and AdminAuthClient can be either, based on the environment variables `CIVIFORM_APPLICANT_IDP` and `CIVIFORM_ADMIN_IDP`. The AdminAuthClient and ApplicantAuthClient are bound in [SecurityModule](https://github.com/civiform/civiform/blob/main/server/app/modules/SecurityModule.java) to Provider classes. Currently, we are only checking the environment variables for binding admin authentication, because ADFS/AD (similar Azure auth providers) are the only supported admin IdPs. To add more admin IdPs, future devs can follow the example of the `bindApplicantIdpProvider` method. That binds to either the `LoginRadiusSamlProvider` class or the `IdcsOidcProvider` class based on the `CIVIFORM_APPLICANT_IDP` environment variable.

### Provider classes

[Provider classes](https://github.com/google/guice/wiki/ProviderBindings) implement Guice's provider interface for supplying values. The auth provider classes are found in `app/auth`. There is the [LoginRadiusSamlProvider](https://github.com/civiform/civiform/blob/main/server/app/auth/saml/LoginRadiusSamlProvider.java), which is used to create and provide the `Saml2Client` which can then be bound to the `ApplicantAuthClient`. The [IdcsOidcProvider](https://github.com/civiform/civiform/blob/main/server/app/auth/oidc/IdcsOidcProvider.java) provides the OIDC client for IDCS. The [AdOidcProvider](https://github.com/civiform/civiform/blob/main/server/app/auth/oidc/AdOidcProvider.java) is used to provide the OIDC client for Azure AD, the admin IdP. The enum [AuthIdentityProviderName](https://github.com/civiform/civiform/blob/main/server/app/auth/AuthIdentityProviderName.java) defines the various IdP names. This can be used in the code base to determine which applicant and admin IdPs are being used.

### Adding a new IdP

Adding a new IdP is fairly straightforward. First, add a new enum to the [AuthIdentityProviderName](https://github.com/civiform/civiform/blob/main/server/app/auth/AuthIdentityProviderName.java). In the `app/auth` folder, add a Provider for the new IdP, either in the OIDC or SAML folder. Bind that in the [SecurityModule](https://github.com/civiform/civiform/blob/main/server/app/modules/SecurityModule.java). Finally, if needed, create a new `ProfileAdapter`, though this should be unlikely since we already support OIDC and SAML profile adapters.

## Authority ID

Users are keyed using the `authority_id`, which is unique and stable per authentication provider.

For OIDC, the `authority_id` is generated by combining the `iss` (issuer) and `sub` (subject). The issuer is fetched from the [OIDCProfile](https://www.pac4j.org/apidocs/pac4j/1.9.1/org/pac4j/oidc/profile/OidcProfile.html) using `oidcProfile.getAttribute("iss", String.class)`. The subject is fetched by `oidcProfile.getId()`. The subject identifies the specific user within the issuer. It has to be fetched this way because Pac4j treats the subject as special, and users can't just get the `sub` claim. They are combined as `iss: [issuer] sub: [subject]`.

For SAML, the `authority_id` is also generated by combining the issuer and the subject (`NameID`). The issuer is fetched from the [Saml2Profile](https://www.pac4j.org/apidocs/pac4j/3.1.0/org/pac4j/saml/profile/SAML2Profile.html) with `profile.getIssuerEntityID()` and the subject is fetched with `profile.getId()`. It is formatted as `Issuer: [issuerId] NameID: [NameID]`.

Previously we were keying users with their email addresses, but that goes against the OIDC spec.

### LoginRadius NameID

For SAML, which is the protocol format we are using with LoginRadius, the NameID (also known as the subject) follows a format. This is set in the LoginRadius console. We want the NameID to be in the persistent format. The persistent NameID is, in theory, supposed to be stable and shouldn't be something that can be linked to the user. A transient identifier is temporary and will change. Both of these NameID formats are, according to the [SAML 2.0 spec](http://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html), supposed to be private pseudonyms that protect a users' anonymity. There are a few other NameID formats that are defined by the SAML spec. The other supported formats for LoginRadius are email and an unspecified format. For some reason, no matter what NameID format is chosen, LoginRadius appears to be using email address as the NameID. This isn't something we can fix but it is something to be aware of. We have selected the persistent NameID format, but it appears that email address is being used to key the users.

## Profile adapters

### SamlCiviformProfileAdapter

The `SamlCiviformProfileAdapter` is used to augment the [CiviformProfile](https://github.com/civiform/civiform/blob/6ac723af1498edf61390507e24e7168ba272ce68/server/app/auth/CiviFormProfile.java) with information that is found in a user’s [SAML2Profile](http://www.pac4j.org/apidocs/pac4j/3.1.0/org/pac4j/saml/profile/SAML2Profile.html). The `SAML2Profile` is returned by the [SAML2Client](http://www.pac4j.org/apidocs/pac4j/3.1.0/org/pac4j/saml/client/SAML2Client.html) after a user successfully authenticates using SSO. The `SamlCiviformProfileAdapter` extends the [AuthenticatorProfileCreator](http://www.pac4j.org/apidocs/pac4j/1.9.1/org/pac4j/core/profile/creator/AuthenticatorProfileCreator.html) and therefore inherits the `create()` method, which creates a profile based on credentials. In this case, the created profile will be a `SAML2Profile`, because the user is authenticating using LoginRadius configured for SAML2. When the `SAML2Profile` is returned, we check for authority ID (used to identify each user), email, locale, first name, middle name and last name. Any information that is present is then added to the `CiviformProfile`. If the user doesn't have a corresponding `authority_id`, we should throw an exception. We then set the corresponding [Roles](https://github.com/civiform/civiform/blob/6ac723af1498edf61390507e24e7168ba272ce68/server/app/auth/Roles.java) for this user. Because LoginRadius with SAML is currently only supported for applicants, we only have to add the applicant and sometimes the trusted intermediary role, as this user will never be an admin.

## Testing

OIDC for the IDCS applicant flow can be tested locally.  Out of the box, `bin/run-dev` runs a `dev-oidc` container and CiviForm allows you to log in using it.

The logged out landing page has a Log In button that will redirect to the dev OIDC server.  Enter any user/pass you like and accept the subsequent claims page.  You'll then be redirected back to CiviForm.

Note:
* You need to set up routing for local testing: [[[Setting up routing for local testing](Getting-started#setting-up-routing-for-local-testing)]]
* You may need to disable any proxy setup in your browser if you can't access the login page when you click 'Log In'
* The Login page will ask for an artbitrary User ID and email, enter anything you like.  The User ID will be used as your Account ID.
* The second page in the login is confirming the claims. Just accept the request.

## Debugging

Debugging authentication is challenging as it involves external systems that are not often well documented, and authentication protocols have many variations and flavors. Here are a few general tips. Some of them require some familiarity with the authentication protocols.

* **Verify that CiviForm uses correct IDs and URLs**  
  In browser devtools, open the "Network" tab and go through the login flow. You'll see CiviForm redirecting to the authentication provider and back. Look at the first redirect request and make sure that it redirects to the correct provider, sending the correct client ID and secret. If they are not correct, check your `civiform_config.sh` and secrets and redeploy CiviForm.
  
* **Check authentication provider errors**  
  In the "Network" tab, check requests where the auth provider redirects back to the CiviForm. It might contain an error message explaining a configuration issue.
  
* **Use jwt.io to decode the token**  
  OIDC uses a [JSON Web Token](https://jwt.io/introduction) to send data from the auth provider to the CiviForm. It is sent as the `id_token` param in the redirect POST request from the auth provider. You can decode it using [jwt.io](https://jwt.io) to see what it contains. For example, for the ADFS flow, you'll see what groups the user belongs to.

* **Test local changes on production auth**  
Sometimes we need to test auth provider code changes that we don't have an easy way to test locally. For example, testing IDCS (Seattle) integration where we don't have access to Seattle's IDCS page and can't create our own app to test with. For cases like this, we can test by imitating the production setup locally using a proxy. Essentially, we set up the environment such that the browser thinks that it is using production CiviForm while, in fact, local CiviForm is used. Let's say we want to emulate `staging-aws.civiform.dev` auth configuration locally. Here are the steps:
  1. **Set necessary auth variables for your local CiviForm server**  
     The variables might be `applicant_generic_oidc.client_id`, `applicant_generic_oidc.discovery_uri`, and others. These variables need to be copied from the production config. Note that they are generally not sensitive. For example, `client_id` is passed as a URL param during the auth flow. If you don't know values of these variables, ask a point of contact in the corresponding deployments (Seattle, Bloomington, State of Arkansas).
  2. **Set `base_url` to the production domain**  
     In our example, it should be set to `https://staging-aws.civiform.dev`. It is required so that local CiviForm uses the production domain in redirect auth URLs.
  4. **Set up a proxy locally that redirects all traffic from the production host**  
     In our example, a proxy should redirect `https://staging-aws.civiform.dev` to `http://localhost:9000` where CiviForm is running. There are multiple proxies suited for this purpose. One example is [Charles proxy](https://www.charlesproxy.com/), which Google employees have a license for (search internally if you are one).
  5. **Start a new chrome instance that uses the proxy**  
     Example command for Mac assuming the proxy is running on port 8888: `/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --proxy-server=localhost:8888 --user-data-dir=$HOME/test_data --ignore-certificate-errors --allow-running-insecure-content`.
  6. **Go to the production URL and test**  
     In our example, the URL is `https://staging-aws.civiform.dev`. You should see your local CiviForm. Now you can test auth. To make sure the setup is correct, it's recommended to ensure that auth behavior matches production by removing all local changes to auth Java code.

## Importing Applicant Phone Number

CiviForm can import an applicant's phone number from OIDC servers that support the `phone` scope.

To enable this option you need add `phone` to the `APPLICANT_OIDC_ADDITIONAL_SCOPES` in your deployment config file.

By default CiviForm will look for the standard claim called `phone_number`. If phone number needs to come from a different claim set the `APPLICANT_OIDC_PHONE_NUMBER_ATTRIBUTE` with the alternate claim name in your deployment config file.

While OIDC servers typically use the [E.164 format](https://www.itu.int/rec/t-rec-e.164/en) for phone numbers, CiviForm will attempt to validate the phone number in other common formats. The phone number must be valid in order for it to be imported.

> [!NOTE]
> If the phone number is changed in the OIDC server, CiviForm will NOT be updated with the new number. The number will be displayed to Applicants on any program with a phone number Universal Question.



