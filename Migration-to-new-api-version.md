# Migration guide

Migration guide to the new api version (<https://developers.kb.cz>).

<details><summary> Instructions for API business suite (ADAA - Account direct Access API)</summary>

## 1. Login into the new API portal

- Login to <https://developers.kb.cz> - you can use the username and password from the old API portal.

## 2. New Software statements v2

> **IF YOU HAVE ALREADY REGISTERED YOUR APP IN THE OLD API PORTAL, YOU DON'T NEED TO REGISTER IT AGAIN IN THE NEW API PORTAL.** \
> You can safely skip step 2.

- URL has changed: <https://client-registration.api-gateway.kb.cz/v3>.
- v2 will be operational until 31.10.2024.

## 3. _Client_ Application registration

> **IF YOU ALREADY HAVE A _CLIENT_ REGISTRATION (`client_id` and `client_secret`) FOR YOUR USER, YOU DON'T NEED TO RE-REGISTER THEM AGAIN.** \
> You can safely skip step 3.

- URL has changed: <https://api-gateway.kb.cz/client-registration-ui/v1/saml/>

## 4. Authenticate your requests via the new Oauth2 v2 API

- URL has changed: <https://api-gateway.kb.cz/oauth2/v3>.
- v2 will be operational until 31.10.2024.

## 5. Account direct access v1

- URL has changed: <https://api-gateway.kb.cz/adaa/v3>.

</details>

<br />

<details><summary>Instructions for other APIs (Exchange Rates, Branches and ATMs, Contact Requests, etc.)</summary>

## 1. Login into the new API portal

- Login to <https://developers.kb.cz> - you can use the username and password from the old API portal.

## 2. Open the API page and create a new apiKey

## 3. Replace the apiKey in your app

## 4. Replace the old URL with the new one

![atm](./img/atm-detail.min.png)
</details>
