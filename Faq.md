# FAQ

## How prolong tokens?

- after expiration refesh token, you can call [authirozation](./04-Tokens#authorization-code) to get new refresh token for next 12 months

## Where a user can add or change accounts for the API

The client can do this in Mojebanka or Mojebanka Business:

### Mojebanka

- Mojebanka - Settings - Open banking - Settings of direct access to accounts via API

![mb menu](./img/mb-menu.min.png)

![mb accounts](./img/mb-accounts.min.png)

### MojeBanka Business

- Mojebanka Business - Open banking -  Access to KB accounts - Settings of direct access to accounts via API

![mbb menu](./img/mbb.min.png)

## Error HTTP 400 Account_not_configured

- Account for this client is not configured as selected

## Unique id transactions

- use the accountServicer attribute as a unique payment identifier. This will provide you with a connection in the payment lifecycle

## Wrong API key (response error 900900, 900908)
 - i.e. `{"code":"900900","message":"Authentication Failure","description":" Authentication Failure"}` - **API key** is **not valid** for specific API service.
 - API key can by valid for different service or different version of specific API service.
 - _**Next step (needs to be done)**_ - go to developer portal ([developers.kb.cz](https://developers.kb.cz/)) and generate new API key in the detail of specific API service.
 
