# Third-Party Application Frontend Guide

## Overview

This documentation describes the implementation of three core functionalities that should be available to users in your application interface:

1. [Application Registration via OAuth2](#application-registration-use-case)
2. [Access Token Generation and Renewal](#token-generation-and-renewal-token-use-case)
3. [Token Validity Monitoring](#show-token-validity)

## User Interface Requirements

### Application Registration Use Case

The application registration is a one-time process that must be completed by each individual user who intends to consume the API. Each user requires their own unique registration, as credentials cannot be shared between users. This ensures proper access control and security for each user's integration.

Process is described in [Application Registration - OAuth2](./03-Application-Registration-OAuth2).

#### Registration Result

##### Successful Registration

Following successful registration, you can immediately launch a secondary interface where the user:

1. Activates the application connection
2. Selects which accounts they want to consume via the API
3. Proceeds to the [token generation process](#token-generation-and-renewal-token-use-case)

##### Failed Registration

In case of registration failure, the process must be restarted. For detailed error codes and their resolutions, please refer to the [error code documentation](./Errors-codes.md).

### Token Generation and Renewal Token Use Case

This interface serves both the generation of new tokens and their renewal after expiration (12 months). This process is closely integrated with [token validity monitoring](#show-token-validity).

Process is described in [Tokens](./04-Tokens).

#### Token Renewal

Users should have the ability to initiate token renewal without needing to re-register the application and repeat the entire process. [Token validity monitoring](#show-token-validity) helps determine the appropriate timing for renewal.

### Show Token Validity

Users' tokens are valid for 12 months. The validity period can be retrieved from the refresh token payload. The system should:

1. Actively monitor the remaining token validity
2. Alert users 15 days before expiration about the need for extension
3. Guide users to the [token renewal process](#token-renewal)

For detailed information about OAuth2 protocol implementation, please refer to [Application Registration - OAuth2](./03-Application-Registration-OAuth2.md).

For token-related specifications and implementation details, see the [Token Documentation](./04-Tokens.md).
