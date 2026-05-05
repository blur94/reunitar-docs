# User Management

User management is accessible to Overseers under **Users** in the sidebar.

## Inviting a staff member

Click **Invite User** and fill in:

| Field | Required | Notes |
|---|---|---|
| Name | Yes | Full display name |
| Email | Yes | Must be unique. The invitation is sent here. |
| Role | Yes | See [Roles & Permissions](../concepts/roles.md) |
| Counter assignment | Yes | Which counter this person primarily works |

When you submit, Reunitar sends the new staff member an email with a link to set their password. Until they follow that link and set a password, their account shows as **Awaiting Activation**.

Once they set their password and log in for the first time, their account becomes **Active**.

## Account statuses

| Status | Meaning |
|---|---|
| Awaiting Activation | Account created; invitation email sent but password not yet set |
| Active | Staff member can log in and access the system |
| Inactive | Account suspended. The staff member cannot log in. |

## Assigning staff to conventions

A staff member can work multiple conventions with different roles in each. From the user detail page you can:

- Add the person to a convention with a specific role
- Remove an existing convention assignment

## Changing a role

On the user detail page, use the **Role** field to update their role within the current convention. The change takes effect on their next request.

## Forcing a logout

On the user detail page, click **Force Logout** to immediately end all active sessions for that account. Use this if a session needs to be revoked immediately — for example, if a device is lost or an account is suspected of being compromised.

## Deactivating a staff member

Set the account status to **Inactive**. This immediately ends all their active sessions and blocks any further logins. Their past activity and records are preserved in full.

Accounts are never deleted — only deactivated — to keep the audit trail intact.

## Related

- [Roles & Permissions](../concepts/roles.md)
- [Convention Setup](convention-setup.md)
