---
title: Spending notifications
subtitle: Get alerts when your organization's Neon spending approaches a threshold you set
summary: >-
  Neon emails organization admins at 80% and 100% of a monthly spending limit.
  Learn how to check whether the limit suspends eligible services and how to
  keep email alerts without suspension.
redirectFrom:
  - /docs/introduction/spending-limit
enableTableOfContents: true
updatedOn: '2026-12-14T15:44:40.984Z'
---

<InfoBlock>
<DocsList title="What you will learn:">
<p>What spending notifications do</p>
<p>Who can set them up</p>
<p>How to enable, edit, and disable notifications in the Console</p>
<p>How to manage notification thresholds with the Neon CLI or Management API</p>
<p>What happens when the threshold is reached</p>
</DocsList>

<DocsList title="Related topics" theme="docs">
<a href="/docs/introduction/manage-billing">Manage billing</a>
<a href="/docs/introduction/monitor-usage">Monitor billing and usage</a>
<a href="/docs/introduction/cost-optimization">Cost optimization</a>
<a href="/docs/manage/api-keys#create-a-personal-api-key">Neon API keys</a>
</DocsList>
</InfoBlock>

## About spending notifications

Spending notifications help you keep track of your organization's Neon spending. When charges approach the threshold you set, organization admins receive email alerts so they can take action before the bill grows further.

You can manage spending notifications from the **Billing** page in the Neon Console, with the [Neon CLI](#manage-spending-notifications-with-the-neon-cli), or with the [Neon Management API](#manage-spending-notifications-with-the-neon-api).

<Admonition type="important" title="Check the suspension setting">
Where service suspension is available, new spending limits enable it by default. For email alerts only, set `spending_limit_enabled` to `false` with the [Neon API](#manage-spending-notifications-with-the-neon-api).
</Admonition>

## Who can set up spending notifications

Only organization admins can enable, edit, or disable spending notifications. Other members see the notification threshold in read-only form on the **Billing** page.

## Alert thresholds

When a spending notification is configured, Neon sends email alerts to organization admins at two thresholds:

- When spending reaches 80% of the threshold
- When spending reaches 100% of the threshold

Once spending crosses a threshold, Neon sends an alert email. Reminders continue weekly until you raise the threshold or the billing cycle resets.

## Enable spending notifications

1. Navigate to the [Neon Console](https://console.neon.tech).
1. Select your organization from the profile menu in the top-right of the console.
1. Select **Billing** from the menu.
1. On the **Spending Notifications** card, select **Enable**.
1. In the **Enable Spending Notifications** dialog, enter a whole-dollar amount.
1. Select **Enable**.

The **Spending Notifications** card now shows the current spending and a progress bar toward the threshold.

## Edit the threshold

1. Navigate to the **Billing** page.
1. On the **Spending Notifications** card, select **Edit**.
1. Update the amount and select **Save**.

You can also open the edit dialog from the over-threshold banner by selecting **Manage spending notifications**. The banner appears in the Console when spending is approaching the threshold or has reached it.

## Disable spending notifications

1. Navigate to the **Billing** page.
1. On the **Spending Notifications** card, select **Disable**.
1. Confirm in the **Disable Spending Notifications** dialog.

After you disable notifications, no further email alerts are sent and the over-threshold banner no longer appears.

## What happens when the threshold is reached

When your organization's monthly charges reach the threshold:

- Admins receive a final email alert.
- A banner appears in the Neon Console showing **Threshold reached**, with a **Manage spending notifications** link that opens the edit dialog.

If suspension is enabled, Neon suspends eligible services when observed charges on the current invoice reach the limit. Usage monitoring can lag by 1-2 hours, and storage charges continue during suspension. Your bill can exceed the limit.

If suspension is disabled, services keep running. To set separate quotas for compute, storage, or data transfer on one project, see [Configure consumption limits](/docs/guides/consumption-limits).

<Admonition type="note">
A spending notification threshold applies to the organization's total monthly Neon charges across all projects in that organization. If you belong to multiple organizations, set a separate threshold for each.
</Admonition>

## Manage spending notifications with the Neon CLI

The [`neon orgs spending-limit`](/docs/cli/orgs#spending-limit) commands read, set, and remove the threshold in US dollars. The CLI sends only the amount. Changing an existing threshold preserves its suspension setting.

```bash
neon orgs spending-limit get --org-id <org_id>
neon orgs spending-limit set 500 --org-id <org_id>
neon orgs spending-limit delete --org-id <org_id>
```

## Manage spending notifications with the Neon API

You can manage spending notifications through the Management API at:

`https://console.neon.tech/api/v2/organizations/{org_id}/billing/spending_limit`

Replace `{org_id}` with your organization ID (see [Finding your org_id](/docs/manage/orgs-api#finding-your-org_id)). Authenticate with a [personal API key](/docs/manage/api-keys#create-a-personal-api-key) or another allowed credential for the Management API.

You can read and set limits on Launch V3 and Scale V3. On other paid plans, your organization needs access to the spending limit rollout. The API returns `422` for unsupported plans, including Free.

| Action                              | Method                                                                         | Who can use it                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Read the current threshold          | [GET](/docs/reference/api/organizations/get-organization-spending-limit)       | Organization members with read access                                                |
| Set or change the threshold         | [PUT](/docs/reference/api/organizations/set-organization-spending-limit)       | Organization admins                                                                  |
| Turn off suspension and keep emails | `POST` to the `/disable` subpath                                               | Admins on paid plans with spending notifications, even if enforcement is unavailable |
| Remove the threshold                | [DELETE](/docs/reference/api/organizations/delete-organization-spending-limit) | Admins on all paid plans                                                             |

Send `PUT` with a positive `spending_limit_cents` amount. For example, to email admins at $80 and $100 without suspending services, send:

```json
{ "spending_limit_cents": 10000, "spending_limit_enabled": false }
```

If you omit `spending_limit_enabled`, the API enables suspension for new limits where available and preserves the setting for existing limits.

`GET` and `PUT` return `spending_limit_cents` (`null` when unset). Check `spending_limit_enabled` for the saved setting and `enforcement_status` for progress. When usage data is pending, `current_usage_cents` and `usage_observed_at` can be `null`.

To turn off suspension and keep the current amount and emails, send `POST /organizations/{org_id}/billing/spending_limit/disable` without a body. Services recover asynchronously. To remove the limit and stop emails, send `DELETE` to the original `spending_limit` endpoint.

See the linked API reference pages for response codes, schemas, and **Try it** examples.

<NeedHelp/>
