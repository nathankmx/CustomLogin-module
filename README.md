# CustomLogin

A login page with an optional SSO button and a forgot password flow. It needs no anonymous user or role.
Built with Mendix 11.12.1, React client.

![Login page with the SSO button](screenshots/login.png)

| Forgot password | Choose a new password | Phone |
| --- | --- | --- |
| ![Forgot password](screenshots/forgot-password.png) | ![Choose a new password](screenshots/reset-password.png) | ![Login page on a phone](screenshots/login-phone.png) |

## Files

- `CustomLogin.mpk`: the Mendix module package
- `login.html`: the login page, to copy into `theme/web`
- `screenshots/`: the images above

## Status

The package imports into a blank Mendix 11.12.1 project with 0 errors. A full password reset with a real email has
not been tested yet, so try one before you go live.

## Install in another project

1. Install these from the Marketplace first: Community Commons, Encryption, Mx Model Reflection, Email Connector.
   The Administration module must be present too (new projects have it).
2. Import `CustomLogin.mpk`: right-click the app in the App Explorer > Import module package.
3. If Studio Pro reports "The definition of this widget has changed", right-click one and choose Update all widgets.
4. Copy `login.html` from this repository over `theme/web/login.html`. Mendix only uses a login page from
   `theme/web`, so a module package cannot do this step. Keep a copy of your old page if you changed it.
5. App > Settings > Runtime > After startup: choose `CustomLogin.ASU_RegisterLoginHandler`. If the project already
   has an after startup microflow, call this one from it.
6. App > Security: give your administrator user role these module roles: `CustomLogin.Administrator`,
   `Email_Connector.EmailConnectorAdmin`, `MxModelReflection.ModelAdministrator`, `Encryption.User`.
   Leave anonymous users off.
7. Navigation: add `CustomLogin.LoginConfig_Edit`, `CustomLogin.UserEmail_Overview` and `Email_Connector.Email_Connector_Overview` for administrators.
8. Set the constant `Encryption.EncryptionKey` for each environment. Never commit the real key.
9. Set the application root URL to the public https address. Reset links are built from it.
10. Start the app, add one outgoing mail account on the email page, and set your options on the login settings page.
11. Add an email address for each user on the User emails page. Users without one cannot reset their password.

SSO needs its own module (OIDC SSO or SAML). This module only shows the button that starts it.

## Not in the package

Settings, mail accounts and passwords are data, so they stay in each project's own database.

## Who can reset a password

Active, unblocked, local accounts. Administrators cannot unless you allow it on the settings page. An administrator
is anyone with a user role named "Administrator" or a role that may manage other users.

## Change the look

Texts and shapes: `theme/web/login.html`. Logo: `theme/web/logo.png`. Colours: `--cl-blue` and `--cl-ink` in
`themesource/customlogin/web/main.scss`.
