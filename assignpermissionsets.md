---
title: "Assign Permission Sets"
description: "Assign the correct Shipper TMS permission sets to users, administrators, and integration accounts."
---

# Assign permission sets

After the app is installed and licenses are assigned, give users access to Shipper TMS by assigning the correct permission sets in Business Central.

These sets are for direct use of TMS features. A user who only operates on standard Sales, Purchase, or Transfer documents does not need a Shipper TMS license or a named TMS permission set solely because the source document has linked TR/TO. Normal Business Central permissions are still required; automatic transport maintenance uses service access. See [operations on linked source documents](source-documents.md#automatic-processing-without-a-shipper-tms-license).

![Add Shipper TMS permission sets on the user card](resources/assignpermissionset/screenshot-permissions-user-permission-sets.png)

## Which permission set to use

| Use this when | Permission set caption | Permission set name |
|---|---|---|
| Daily planning and execution | **Shipper TMS - User** | `Shipper TMS User` |
| Setup and administration | **Shipper TMS - Administrator** | `Shipper TMS Admin` |
| API integration | **Shipper TMS - API** | `Shipper TMS API` |
| Telematics API access | **Shipper TMS - Tel. API** | `TMAS Telematics API` |
| Telematics admin API access | **Shipper TMS - Tel. Admin API** | `TMAS Tel. Admin API` |

## Recommended assignment pattern

- Planners and dispatchers: **Shipper TMS - User**
- System administrators: **Shipper TMS - User** and **Shipper TMS - Administrator**
- Integration/service accounts: **Shipper TMS - API**
- Telematics-specific integrations: add the telematics API permission sets as needed

Use the smallest permission set that fits the job. Do not give telematics admin API access to normal planner users or broad service accounts.

## Assign a permission set

1. Open **Users** in Business Central.
2. Open the user card.
3. In **User Permission Sets**, add a new line.
4. In **Permission Set**, select the required Shipper TMS permission set.
5. Repeat for any additional roles the user needs.

## Verify

Use these quick checks:

- Planner: search for **Transport Requests**
- Administrator: search for **Shipper TMS Setup**
- API account: test the relevant API endpoint

In the target company, open **Shipper TMS License**. **Named Permission Sets** shows which TMS roles are assigned to you globally or for this company. **Effective Access** shows which transport pages you can open and whether you have write access to Transport Orders. A custom role can provide access to a page. After a role change, choose **Refresh** on the diagnostic card and reopen the source document to refresh its actions. [License and permission diagnostics](setup.md#check-your-license-and-permissions)

## Common access problems

| Problem | What to check |
|---|---|
| User needs to work directly in TMS but cannot open its pages | Search for **Shipper TMS License**, then check the required TMS license and permission sets. Ordinary source-document operations alone do not require these assignments. |
| User can plan but cannot change setup | Add **Shipper TMS - Administrator** only for setup/admin users. |
| API returns 403 Forbidden | Assign the relevant API permission set to the integration account. |
| Telematics admin action fails | Add **Shipper TMS - Tel. Admin API** only to the account that performs provider administration. |

## Related

- [Installation](installation.md)
- [Buy licenses](buylicenses.md)
- [TMS Setup](setup.md)
