# Contractor access for Azure DevOps with Entra ID

Contractor access that starts on the hire date and ends on the contract end date, using Microsoft Entra ID Governance. I built and tested it in my own tenant.

Contractor accounts are easy to create and easy to forget. Here the dates on the account control the access, so nobody has to remember to remove it.

## How access is given

```mermaid
flowchart LR
  A[Contractor account<br/>hire and leave dates] --> B[Joiner workflow]
  B --> C[Assigned Entra group]
  C --> D[Azure DevOps group]
  D --> E[Repo access]
  A --> F[Leaver workflow]
  F -->|disable account,<br/>remove from group| C
```

Two Entra groups are involved:

- **An assigned group** gives the access. It is a member of an Azure DevOps group, and that group has permission on the repo.
- **A dynamic group** collects all active contractors. It doesn't give any access.

## What the leaver workflow does

1. Disables the account
2. Removes it from assigned groups, which removes the repo access
3. Removes it from Teams
4. Removes licenses
5. Revokes refresh tokens

## The problem I hit

After the leaver workflow ran, the test user was still in the dynamic group. Lifecycle workflows can't remove someone from a dynamic group, because the rule decides who is in it.

The fix was to add the account status to the rule:

```
(user.userType -eq "Guest") and (user.department -eq "Engineering") and (user.accountEnabled -eq true)
```

When the workflow disables the account, the user stops matching the rule and drops out.

## Setting the dates

I couldn't set the leave date in the Entra portal, and Graph Explorer returned errors, so I used Microsoft Graph PowerShell. Setting the leave date this way needs the Global Administrator role:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All", "User-LifeCycleInfo.ReadWrite.All"

Update-MgUser -UserId "<object-id>" `
  -EmployeeHireDate (Get-Date "2026-01-31") `
  -EmployeeLeaveDateTime (Get-Date "2026-02-03")
```

## What I tested

I ran the leaver workflow on demand with a test contractor. The account was disabled and it lost its assigned group. After the rule change it also dropped out of the dynamic group.

Next I want to add an access package, so contractors can request access with an approval, and regular access reviews.

## Related

- [entra-lifecycle-workflows](https://github.com/arashfariv/entra-lifecycle-workflows): the employee version, with joiner, mover and leaver

## Author

Arash Farivarmoheb, IAM and DevSecOps engineer. [LinkedIn](https://www.linkedin.com/in/arash-farivarmoheb-72a0b383)

MIT license.
