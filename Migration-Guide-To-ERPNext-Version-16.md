### Timesheet billing via API

If you create **Sales Invoices** via API, you sometimes want to fetch unbilled timesheets from the linked project. So far, this was the default behavior. Now you'll need to make an additional API call: `PUT /api/v2/document/Sales%20Invoice/SINV-0001/method/add_timesheet_data`

### New Party Bank Account via API

The whitelisted method `erpnext.accounts.doctype.bank_account.bank_account.make_bank_account` used to return a new **Bank Account** linked to a specific party. This has been removed because it is no longer needed by ERPNext. Instead, we use `frappe.new_doc` in the frontend directly. ([Removal PR](https://github.com/frappe/erpnext/pull/49001/files))