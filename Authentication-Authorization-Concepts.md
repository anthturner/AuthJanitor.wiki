# AuthJanitor Authentication/Authorization Concepts

To promote the most possible flexibility while still allowing for a high-security, high-observability model, AuthJanitor allows for multiple modes of confirming a rekeying operation.

## Administrator Signs Off Just-in-Time
In this mode, an Administrator user authenticates to the AuthJanitor Administrator application and manually reviews the tasks and risks associated with each. The Administrator approves the action and as a part of the approval request, an On-Behalf-Of Token is used to perform actions against the Azure subscription as the Administrator.

### Advantages
- Traceability of the Administrator user approving the Rekeying Task
- Administrator presented with a list of risks and high-level actions which are performed, providing visibility into the inner workings of what the automation will execute
- AuthJanitor Agent identity does not require write access to Azure subscription

### Disadvantages
- Administrator must log in to perform the action when it's needed, which means there's no possibility for scheduling rotation for off-hours
- On-behalf-of actions don't work with B2C tenants and require admin consent

## Administrator Caches Sign-Off Token
In this mode, an Administrator authenticates to the AuthJanitor Administrator application, manually reviews the tasks and risks, and stores an access token with the appropriate rights to a secure storage (preferably Key Vault). This token must have a valid period such that at the time a Managed Secret can be rekeyed, that token will be used to perform the actions and subsequently shredded.

### Advantages
- All of the same advantages as Administrator Signs Off Just-in-Time
- Rekeying tasks can be performed semi-automatically; as long as an Administrator logs in within the window of time prior to expiry, these tasks can be run at any time within the expiry window of the access token.

### Disadvantages
- Access token must be stored in a way which is readable for some amount of time between when the Administrator generates the token and when it is used. There is a risk of compromise of the access token from this storage media.
- On-behalf-of actions don't work with B2C tenants and require admin consent.

## AuthJanitor Agent Rekeys Just-in-Time
In this mode, the AuthJanitor Agent Functions application uses its Managed Identity/Service Principal to perform actions to rekey a service or object and manage the consuming application's lifecycle. The rekeying operation is performed moments before the Managed Secret expires.

### Advantages
- Administrators can be completely hands-off the operation, as it is all run under the context of the AuthJanitor Agent.

### Disadvantages
- Requires that the AuthJanitor Agent have broad permissions over the Azure subscription. While every effort is made to mitigate issues, including limiting inputs to the Agent application, a compromise of the Agent or its credentials would permit an attacker to have as much management-level access as the Agent's identity.

## AuthJanitor Agent Rekeys on an Availability Schedule
In this mode, the AuthJanitor Agent Functions application uses its Managed Identity/Service Principal to perform actions to rekey a service or object and manage the consuming application's lifecycle. The rekeying operation is performed based on Administrator-defined windows of time as close as possible to when the Managed Secret expires.

### Advantages
- Same as AuthJanitor Agent Rekeys Just-in-Time.
- Managed Secrets can be rekeyed on a schedule based on to business continuity needs and/or service availability.

### Disadvantages
- Same as AuthJanitor Agent Rekeys Just-in-Time.

## AuthJanitor Agent Rekeys When Prompted by an External Signal
In this mode, the AuthJanitor Agent can receive HTTP requests from resources which can access the Agent's VNET. When a request is made, it sends the Managed Secret ID and what the application believes is the current nonce. If the nonce is invalid (i.e. the secret has been rekeyed, so the application is using an out-of-date key) the Agent HTTP response will indicate either that the secret has been rekeyed already, or that the rekeying is in progress, and so the application will need to make subsequent requests until the operation completes. The AuthJanitor Agent does not send Managed Secret details; it is merely a means to validate the known version of a Managed Secret.

### Advantages
- Provides more granular control over the lifecycle of an application's secrets by a generic HTTP validation URL
- Some degree of app-side control without having to write an entire Provider

### Disadvantages
- Requires that the AuthJanitor Agent have broad permissions over the Azure subscription. While every effort is made to mitigate issues, including limiting inputs to the Agent application, a compromise of the Agent or its credentials would permit an attacker to have as much management-level access as the Agent's identity.