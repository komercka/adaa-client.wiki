# Error codes

## Client registration

| Error code               | Message                                                                                               | Solver             |
|-------------------------|----------------------------------------------------------------------------------------------------|----------------------|
|         |                                                            |                |

## OAuth2

| Error code               | Message                                                                                               | Solver             |
|-------------------------|----------------------------------------------------------------------------------------------------|----------------------|
|        |                                                       |                |

## ADAA

| Error code               | Message                                                                                               | Solver             |
|-------------------------|----------------------------------------------------------------------------------------------------|----------------------|
| ACCOUNT_NOT_FOUND        | Account not found for account id '%s'.                                                             | Developer               |
| ACCOUNT_ACCESS_DENIED    | Client does not have access to the account.                                                        | Client              |
| ACCOUNT_NOT_CONFIGURED   | Account for this client is not configured as selected.                                             | Client         |
| NO_ACCOUNTS_CONFIGURED   | No accounts configured as selected for this client.                                                | Client         |
| DATE_IN_FUTURE           | Field '%s' with value '%s' cannot be in the future.                                                | Developer            |
| INVALID_DATE_INTERVAL    | Starting date of the interval '%s' cannot be after ending date of the interval '%s'.               | Developer            |
| STATEMENT_NOT_FOUND      | Statement not found for statement id '%s'.                                                         | Developer               |
| SUBSCRIPTION_NOT_FOUND   | Subscription id '%s' not found for account id '%s'.                                                | Developer               |
| REQUEST_IS_THROTTLED     | Unchanged data download limit reached. Use publish-subscribe pattern for data change notifications. | Developer    |
| EVENT_API_UNREACHABLE    | EventAPI at URL '%s' unreachable.                                                                  | Developer              |
| INVALID_EVENT_API_VERSION| Invalid EventAPI version '%s' at URL '%s'. Required version '%s'.                                  | Developer              |
| URL_BLOCKED_BY_KB        | URL '%s' communication temporarily not allowed by KB.                                              | KB     |
| INVALID_CURRENCY         | Currency code '%s' does not exist.                                                                 | Developer            |
| INVALID_ACCOUNT_ID       | Account id '%s' has invalid format.                                                                | Developer            |
| INVALID_CORRELATION_ID   | Invalid value in header 'x-correlation-id'.                                                        | Developer            |

### Example

```js
{
    "errors": [
        {
            "additionalInfo": {
                "parameterName": "toDate",
                "rejectedValue": "2025-05-23"
            },
            "code": "DATE_IN_FUTURE",
            "message": "Field 'toDate' with value '2025-05-23' cannot be in the future."
        }
    ]
}
```
