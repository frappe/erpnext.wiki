This page is intended to make it easier for users who maintain custom apps/forks to migrate their installations to `develop` branch aka the nightly version. This page assumes that you're on `v17.x.x-dev`.

---

### Ledger DocTypes marked as submittable

The following DocTypes have been marked as submittable:

- GL Entry
- Payment Ledger Entry
- Advance Payment Ledger Entry
- Stock Ledger Entry
- Account Closing Balance

These DocTypes were submitted in earlier versions by skipping validations. Now they have been [explicitly marked as submittable](https://github.com/frappe/erpnext/pull/52921) to maintain consistency with [stricter validation in Frappe Framework](https://github.com/frappe/frappe/pull/37009).

### Employee: Preferred Contact Email "User ID" → "User Email"

Since a user's ID is no longer their email ([frappe/frappe#47933](https://github.com/frappe/frappe/pull/47933)), the **Preferred Contact Email** option "User ID" on **Employee** is renamed to "User Email" ([erpnext#70640](https://github.com/frappe/erpnext/pull/70640)). It still uses the email of the linked user, and **Preferred Email** now updates when that user's email changes. A patch moves existing Employees from "User ID" to "User Email".

Change your own code and data that use the old value. The patch doesn't touch them:

- **Custom scripts, server scripts and API calls** that read or set `prefered_contact_email` to `"User ID"` need to use `"User Email"`. Saving an Employee with "User ID" now fails validation.
- **Reports, saved filters and list views** that filter on "User ID" need to filter on "User Email".
- **Data Import:** add a Value Mapping from "User ID" to "User Email", or update the file.
