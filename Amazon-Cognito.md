# Setup for Amazon Cognito

## Create User Pool
![01 Create User Pool](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/24f8b786-69a5-4972-be07-eced655d0e6d)

### Step 1
![02 Create User Pool Step 1](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/e5280ad9-f622-4248-a59a-e6e5c550182b)

### Step 2
![03 Create User Pool Step 2](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/3b0d2627-e932-4b59-abe7-b0f2a4f3c240)

### Step 3
![04 Create User Pool-3](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/3becf223-9b58-44a8-85f7-3bf17b07bd24)

### Step 4
![05 Create User Pool-4](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/7ac689a0-3cec-4f2d-9cf3-83ebd0f294fe)

### Step 5
![06 Create User Pool-5](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/ce22fa90-2d91-4034-a273-05b617d9669c)

### Step 6
![07 Create User Pool-6a](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/5605de13-cb4b-4f47-b3b4-a3bd5a41fe5f)

![08 Create User Pool-6b](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/9810d423-4f3c-4ff6-8af9-2f5408d985c1)

![09 Create User Pool-6c](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/82406b52-08b8-4752-a3d8-18f2e48000db)

## App Client
### Copy Client ID and Client Secret
![10 Copy App Client Information](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/2891251a-ee3f-489b-a46e-a6350508b672)

### Edit App Client Hosted UI. OpenID Connect scopes - select Profile
![11 App Client Hosted UI](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/aacb01b8-26e0-458c-9c8c-895fde5bdedd)

## Create User
![12 Create User](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/319dab1e-bc03-4fee-a83f-13191e20f025)

## iDempiere SSO Configuration
### Application Discovery URI format - https://cognito-idp.[region].amazonaws.com/[userPoolId]/.well-known/openid-configuration
![13 iDempiere SSO Configuration](https://github.com/hengsin/com.trekglobal.sso.oidc/assets/152246/54c7641c-4918-4382-a44f-8bcde554f324)

## Caveat
* Need to close browser to login with different Amazon Cognito user pool account
