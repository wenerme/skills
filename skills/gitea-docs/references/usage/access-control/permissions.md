---
date: "2021-12-13:10:10+08:00"
aliases:
  - /en-us/permissions
  - /permissions
---

# Permissions

## Repository units

A unit is a repository feature with its own permissions. Only repository admins can access **Settings**.

| Unit | Read | Write | Admin |
| --- | --- | --- | --- |
| Code | View files, commits and branches | Push code | - |
| Issues | View issues and milestones, open issues | Label, assign and close issues | - |
| PullRequests | View, open and review pull requests | Label, assign and close pull requests | - |
| Releases | View releases and download files | Create and edit releases | - |
| Wiki | View pages and clone the wiki | Create, edit and push pages | - |
| ExternalWiki | Follow the wiki link | - | - |
| ExternalTracker | Follow the issue tracker link | - | - |
| Projects | View projects and columns | Create and edit projects, move issues between columns | - |
| [Packages](../packages/overview.md#access-restrictions) | View the repository's **Packages** tab. The package owner's visibility controls access to the packages. | Upload and delete all packages of the organization | - |
| Actions | View workflow logs | Approve, cancel and restart runs | - |
| Settings | - | - | Manage the repository |

## Personal repositories

The owner can grant collaborators **Read**, **Write** or **Admin** access.
[Branch protection](protected-branches.md) can restrict pushes.
Only the owner can delete or transfer the repository.

## Organization repositories

Organization owners and site admins can create teams.

- **Owners** manage the organization and all its repositories.
- **Admin teams** manage assigned repositories.
- **General teams** grant permissions by unit for all or selected repositories. They can also let members create repositories.

A team's visibility controls who can see its name, members, repositories and permissions.

| Visibility | Visible to |
| --- | --- |
| Private | Team members and organization owners |
| Limited | All members of the organization |
| Public | All signed-in users who can see the organization. Only organization members can see the team's members. |

The **Owners** team is always limited.

## Credentials and integrations

[Deploy keys](deploy-keys.md), webhooks, push mirrors, Actions runners and runner registration tokens belong to the repository or organization, not to the user who added them. They keep working after that user loses access or is deleted.

After you remove or demote someone with admin access:

- Reset the runner registration token first. This doesn't remove runners that are already registered.
- Then delete runners, deploy keys, webhooks and push mirrors you don't recognize.

## Repository transfers

A transfer keeps the repository's settings, including collaborators, deploy keys, webhooks, push mirrors, secrets, runners and the runner registration token. The previous owner may still have access through them. Jobs on a repository runner can also use the secrets of the new owner, including secrets that existed before the transfer.

After you receive a repository, reset the runner registration token first, then review the other settings and delete what you don't recognize.
