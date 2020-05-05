# Auth0: User authentication

## 1. Creating the Auth0 account.
* The first step is to create  the Auth0 account
  * Go to **https://auth0.com/**, and create an account.
  * Go to **Applications**
  * Click **CREATE APPLICATION**
  * Pick a name for the application
  * Select **Single Page Web Applications**
  * Click **CREATE**
  * Go to **SETTINGS**. This part will have all the necessary elements to setup Authentication.
  * Paste in 
    * **Allowed Callback URLs**: http://localhost:8081
    * **Allowed Logout URLs**: http://localhost:8081 
    * **Allowed Web Origins**: http://localhost:8081

## 2. Add Authentication credentials to the 
* From **SETTINGS** in Auth0 copy:
  * **Domain**
  * **Client ID**
* Go to **react-front-end/src/components/auth0-context.js**
* Update lines **17, 18**, with the **domain** and **client_id**, that you copied from *SETTINGS**.  