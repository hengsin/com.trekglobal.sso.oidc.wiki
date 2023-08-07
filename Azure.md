# Setup for Microsoft Azure Active Directory
## https://portal.azure.com/ > Azure Active Directory > Add > App registration
![02 Register Application](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/36aea9e4-27bd-4f76-a970-0d92af677f6a)

## App Registrations > Overview > Endpoints
![03 Application Client ID and Endpoints](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/faa5f8d0-f433-4129-b649-ce8c2b537357)

### Copy OpenID Connect metadata document URI for Application Discovery URI and Application (client) ID for Application Client ID.
![04 OpenID Connect metadata document URL](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/cd81d871-84b8-40a3-a2a8-d5b917e19fa9)

## App Registrations > Authentication > Redirect URIs
![05 Redirect URIs](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/9b5c4309-6554-4dff-a2cc-d715fae45be3)

## App Registrations > Overview > Client credentials > Add a certificate or secret
![06 Create client secret](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/1216d828-9f4f-4f69-bf5f-3c2c2e0deb64)

### Copy client value (not client secret) for Application Secret Key
![07 Copy Client Secret Value](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/43a063ff-ea0e-47bf-9eb3-5d2aa21ad0b4)

## iDempiere SSO Configuration
![08 iDempiere SSO Configuration](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/a028eada-a665-44d6-8844-b3af41e54563)

## Note
### For testing, you can join https://developer.microsoft.com/en-us/microsoft-365/dev-program