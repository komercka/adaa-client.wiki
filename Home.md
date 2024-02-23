# Product

The Account Direct Access API (ADAA) service provides secure access to information about:

- Client’s transaction history
- Bank account balance
- Information about transaction history is provided in connection with current accounts of a client of Komerční banka.

You can find more details on the [Direct Account Access API](https://www.kb.cz/cs/kbapi/sluzby-kb-api/primy-pristup-k-uctu)

## Enviroments

For testing and debugging your requests we recommend to use the [Postman](https://www.postman.com) app.
We have prepared collections of example requests to use in Postman, download them from the links below.

### Sandbox

- Postman [Sandbox](./postman/KB-API-Sandbox-API-Business-suite.postman_collection.json) collection

### Production

- Postman [Production](./postman/KB-API-Production-API-Business-suite.postman_collection.json) collection

## How to start

- [swagger](https://github.com/komercka/adaa-client/blob/master/api/src/main/resources/openapi/adaa-api-v1.json)
- [demo app](https://api.kb.cz/adaa-flow/)

### Actors

- User - Client KB - User who give access to his account via API in Komercni banka
- Developer - Developer who create app
- KB - Komercni banka

### Process

![Process flow](./img/flow.min.png)

<details><summary>Process overview</summary>

```mermaid
sequenceDiagram
# participants
    participant Developer as Developer
    participant KB_Client as KB Client
    participant App as Developer's App
    participant Client_Browser as Client Browser
    participant KB_Interface as KB's Interface
    participant KB_API as KB API

# flow
    Developer-->>Developer : Register qualified certificate
    App->>KB_API: 3. Register on KB API portal - client-registration/software-statements 
    KB_API-->>App: software statements (valid 12 months)
    KB_Client->>App : Register App to KB
    App->>Client_Browser: 4. Construct URL for App Registration
    Client_Browser->>KB_Interface: Redirect to KB
    KB_Interface->>KB_Client:  5.Client of KB registers app connection + Accounts selection
    KB_Client-->>KB_Interface : Confirm connection    
    
 
    KB_Interface->>Client_Browser: Redirect back with app registration info
    Client_Browser-->>App : Send data encryptedData to registrationBackUri
    App->>App: 6. Decrypt app registration info
    KB_Client->>App : Connect app to KB
    App->>Client_Browser: 7. Construct URL for Authorization code Token
    Client_Browser->>KB_Interface: Visit URL for auth code
    KB_Interface->>KB_Client: 8. Client of KB confirms app scopes inside KB's interface
    KB_Client-->>KB_Interface : Confirm connection + Accounts selection    
    KB_Interface->>Client_Browser: Redirect back with auth code 
    Client_Browser-->>App : Send data auth_code to redirectUris   
    App->>KB_API: 9. Obtain token 
    KB_API-->>App : Tokens 
    App->>KB_API : 10. /balance  using access_token
```

</details>

<details><summary>Process v2</summary>

```mermaid
sequenceDiagram
# participants
    participant Developer as Developer
    participant API_Portal as API Portal
    participant KB_Client as KB Client
    participant App as Developer's App
    participant Client_Registration_API as Client Registration API
    participant Client_Browser as Client's Browser
    participant KB_Interface as KB's Interface
    participant OAuth2_API as OAuth2 API
    participant Adaa_API as ADAA API

# flow
    Developer->>+API_Portal: 1. Register on KB API portal
    Developer->>+API_Portal: 2. Create API keys
    API_Portal-->>Developer: apiKey
    Developer-->>Developer : Register qualified certificate
    App->>Client_Registration_API: 3. Register application
    Client_Registration_API-->>App: software statements (valid 12 months)
    KB_Client->>App : Register App to KB
    App->>Client_Browser: 4. Construct URL for App Registration
    Client_Browser->>KB_Interface: Redirect to KB
    KB_Interface->>KB_Client: 5.Client of KB registers app connection + Accounts selection
    KB_Client-->>KB_Interface : Confirm connection + Accounts selection
    KB_Interface->>Client_Browser: Redirect back with app registration info
    Client_Browser-->>App : Send data encryptedData to registrationBackUri
    App->>App: 6. Decrypt app registration info
    KB_Client->>App : Connect app to KB
    App->>Client_Browser: 7. Construct URL for Authorization code Token
    Client_Browser->>KB_Interface: Visit URL for auth code
    KB_Interface->>KB_Client: 8. Client of KB confirms app scopes inside KB's interface
    KB_Client-->>KB_Interface : Confirm connection + Accounts selection    
    KB_Interface->>Client_Browser: Redirect back with auth code 
    Client_Browser-->>App : Send data auth_code to redirectUris   
    App->>OAuth2_API: 9. Obtain Refresh token (grant_type=authorization_code)
    OAuth2_API-->>App : refresh_token (valid 12 months)
    App->>OAuth2_API: 9. Obtain Access token (grant_type=refresh_token)
    OAuth2_API-->>App : access_token (valid 3 minutes)
    App->>Adaa_API : 10. /accounts  using access_token
    Adaa_API-->>App : List of accounts (accountId)
    App->>App : Store accountId
    App->>Adaa_API : 10. /balance  using access_token
```

</details>

#### 1. Register on KB API portal

To use any of our API's you (the _Developer_) will need to be registred on our API portal. Though the API portal you will be able to subscribe to the API's you want to use and generate API keys.

- Register on the [API Portal](https://developers.kb.cz)

#### 2. Create API keys for the API's you will be using

- Subcribe to an API (Client Registration, OAuth2, Account direct access API)
- create an API key for it (apiKey) - [How create API key (apiKey)](https://developers.kb.cz/manual#apikey)

Each API needs its own API key. You can create multiple API keys for each API. You can also create multiple API keys for the same API.

#### 3. Register your application via the Client Registration API

Create a Software statement for your application and register it via the Client Registration API. You will need to use the API key you created in the previous step.

- [Software Statement](./Software-Statements) with qualified certificate issued by a trusted certification authority (I.CA, PostSignum). For more information about certificate see [How to get a I.CA qualified certificate](https://github.com/komercka/adaa-client/wiki/How-to-get-a-I.CA-qualified-certificate).

#### 4. Construct a URL to the Application Registration endpoint and visit it in the _Client_'s browser

- [Contruct a URL](./Application-Registration-OAuth2)
- Visit the constructed URL in the _Client_'s browser.
- Browser redirects to _KB_ for an authorization of a _Client of KB_. ([example page](https://api.kb.cz/adaa-flow/disclaimer.html))

#### 5. _Client of KB_ registers an app connection inside _KB_'s interface

- _Client of KB_ continues to login to _KB_. ([example page](https://api.kb.cz/adaa-flow/login.html))
- _Client of KB_ confirms authorization via an authorization app (KB Klíč). ([example page](https://api.kb.cz/adaa-flow/klic-aplikace.html))
- _Client of KB_ chooses accounts to be authorized with the API. ([example page](https://api.kb.cz/adaa-flow/vyber-uctu.html))
- _KB_ redirects back to a callback url provided in the software statement and that way transfers control back to the app.

#### 6. Decrypt the application registration information

You, the _Developer_, needs to process the information included in the callback URL.

- [Decrypt](./Application-Registration-OAuth2#decrypt-response) the parameters on the redirect_uri
- obtain the `client_id`, `client_secret`, and other [application registration](./Application-Registration-OAuth2) information from the decrypted data.

You will need the `client_id`, `client_secret` in the next steps.

#### 7. Construct a URL to get the [Authorization code Token](./Tokens#authorization-code) and visit it in the _Client_'s browser

Using the client_id obtained in the previous step, construct a URL to get the authorization code token.

- Construct a URL as described in the [Tokens - Authorization code wiki page](./Tokens#authorization-code).
- Visit the constructed URL in the _Client_'s browser.
- Browser redirects to _KB_ for an authorization of a _Client of KB_.

#### 8. _Client of KB_ confirms app scopes inside _KB_'s interface

- _Client of KB_ continues to login to _KB_. ([example page](https://api.kb.cz/adaa-flow/login2.html))
- _Client of KB_ confirms scopes ([example page]((https://api.kb.cz/adaa-flow/klic-ucty.html)))
- _KB_ redirects back to a callback url provided in the request URL parameter and that way transfers control back to the app.

#### 9. Obtain Refresh token and Access Token using the Authorization code

- Get the Authorization code from the callback URL's parameters
- Use the Authorization code , `client_id` and `client_secret` to get the [Refresh token and Access Token](./Tokens#response-authorization-code)

#### 10. Call the ADAA API using the Access token provided

- First, you will probably want to get the _Client_'s [Accounts](./Accounts) available. The `accountId` is needed for other endpoints.

[Account Balances](./Balances) \
[Transactions](./Transactions) \
[Notification of changes to your account (webhook)](./Notification) \
[Account Statements - PDF](./Statements-PDF)

## Recommendations for the user interface

- Make a flow to create an Application Registration by the user (step 4) - each user needs only 1 application
- Make a flow for Refresh token acquisition and renewal (step 7) - once every 12 months or sooner. Refresh token is valid for 12 months.
- Check out our [demo app](https://api.kb.cz/adaa-flow/)
