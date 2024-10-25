# Error codes

## General

| Error code     | Message                    | Solver    | Solution                                                                                           |
| -------------- | -------------------------- | --------- | -------------------------------------------------------------------------------------------------- |
| 900900         | Invalid Credentials        | Developer | Generate an `apiKey` for the API on the developers portal <https://developers.kb.cz/manual#apikey> |
| 900901         | Invalid Credentials        | Developer | Generate an `apiKey` for the API on the developers portal <https://developers.kb.cz/manual#apikey> |
| 900908         | Resource forbidden         | Developer | Generate an `apiKey` for the API on the developers portal <https://developers.kb.cz/manual#apikey> |
| REJECTED_BY_FW | Rejected by firewall rules | Developer | email us at <api@kb.cz>                                                                            |

## Client registration

| Error code | Message             | Solver    | Solution                                                                                    |
| ---------- | ------------------- | --------- | ------------------------------------------------------------------------------------------- |
| FORBIDDEN  | Missing certificate | Developer | Check the correct certificate. Details is in [Software Statement](./02-Software-Statements) |

## OAuth2

| Error code    | Message                                                    | Solver    | Solution                                                     |
| ------------- | ---------------------------------------------------------- | --------- | ------------------------------------------------------------ |
| INVALID_GRANT | The provided access grant is invalid, expired, or revoked. | Developer | Code has validity only 2 minutes, please generate code again |

## ADAA

| Error code                | Message                                                                                             | Solver    | Solution                                                                                                 |
| ------------------------- | --------------------------------------------------------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------- |
| INVALID_TOKEN             | An error occurred while attempting to decode the Jwt: Jwt expired at datetime                       | Developer | [Generate new access token...](./04-Tokens)                                                              |
| ACCOUNT_NOT_FOUND         | Account not found for account id '%s'.                                                              | Developer |                                                                                                          |
| ACCOUNT_ACCESS_DENIED     | Client does not have access to the account.                                                         | Client    | The client who created the connection has no rights to the account. The client contacts the bank advisor |
| ACCOUNT_NOT_CONFIGURED    | Account for this client is not configured as selected.                                              | Client    | [Set up accounts in MBB](./FAQ)                                                                          |
| NO_ACCOUNTS_CONFIGURED    | No accounts configured as selected for this client.                                                 | Client    | [Set up accounts in MBB](./FAQ)                                                                          |
| DATE_IN_FUTURE            | Field '%s' with value '%s' cannot be in the future.                                                 | Developer |                                                                                                          |
| INVALID_DATE_INTERVAL     | Starting date of the interval '%s' cannot be after ending date of the interval '%s'.                | Developer |                                                                                                          |
| STATEMENT_NOT_FOUND       | Statement not found for statement id '%s'.                                                          | Developer |                                                                                                          |
| SUBSCRIPTION_NOT_FOUND    | Subscription id '%s' not found for account id '%s'.                                                 | Developer |                                                                                                          |
| REQUEST_IS_THROTTLED      | Unchanged data download limit reached. Use publish-subscribe pattern for data change notifications. | Developer | [Use Notification...](./07-Notification)                                                                 |
| EVENT_API_UNREACHABLE     | EventAPI at URL '%s' unreachable.                                                                   | Developer |                                                                                                          |
| INVALID_EVENT_API_VERSION | Invalid EventAPI version '%s' at URL '%s'. Required version '%s'.                                   | Developer |                                                                                                          |
| URL_BLOCKED_BY_KB         | URL '%s' communication temporarily not allowed by KB.                                               | KB        | email us at <api@kb.cz>                                                                                  |
| INVALID_CURRENCY          | Currency code '%s' does not exist.                                                                  | Developer |                                                                                                          |
| INVALID_ACCOUNT_ID        | Account id '%s' has invalid format.                                                                 | Developer |                                                                                                          |
| INVALID_CORRELATION_ID    | Invalid value in header 'x-correlation-id'.                                                         | Developer |                                                                                                          |
