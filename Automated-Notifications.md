AuthJanitor's Automation tools will dispatch notifications to administrator users when a Rekeying Task has been created for them to approve. This is achieved by an instance of `INotificationProvider` which handles delivery of these notifications. By default, the Automation tools use `EmailNotificationProvider`, which uses SendGrid to send e-mails.

## Creating a new Notification Provider
Creating a new Secure Storage Provider is accomplished by extending the `INotificationProvider` interface:

```csharp
/// <summary>
/// Dispatch a notification that an Administrator's approval is required for a new Rekeying Task
/// </summary>
/// <param name="toAddresses">Target users</param>
/// <param name="task">Task which created this notification</param>
Task DispatchNotification_AdminApprovalRequiredTaskCreated(
    string[] toAddresses,
    RekeyingTask task);

/// <summary>
/// Dispatch a notification that an automatic Rekeying Task was created (using Agent Identity)
/// </summary>
/// <param name="toAddresses">Target users</param>
/// <param name="task">Task which created this notification</param>
Task DispatchNotification_AutoRekeyingTaskCreated(
    string[] toAddresses,
    RekeyingTask task);

/// <summary>
/// Dispatch a notification that a sanity test on a Resource failed
/// </summary>
/// <param name="toAddresses">Target users</param>
/// <param name="resource">Resource which created this notification</param>
Task DispatchNotification_SanityTestFailed(
    string[] toAddresses,
    Resource resource);

/// <summary>
/// Dispatch a notification that a Managed Secret has expired
/// </summary>
/// <param name="toAddresses">Target users</param>
/// <param name="secret">Secret which created this notification</param>
Task DispatchNotification_ManagedSecretExpired(
    string[] toAddresses,
    ManagedSecret secret);
```