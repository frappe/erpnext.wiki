## Separating Modules from ERPNext to New Apps

Continuing last year's trend some more modules have been moved out as separate apps 

### - [TaxJar Integration](https://github.com/frappe/taxjar_integration)

**How does this change affect you?**

If you are currently not using any of these modules, this change won’t affect you.

However, if you are using any of these modules, when you upgrade to version 15, you will have to **install the relevant app** on your bench.

From the user's point of view, it won’t make any difference, there will be **no loss of functionality**.

If you want to raise any new issues or pull requests, you will have to raise them on the respective repository instead of raising them on the ERPNext repository.


### - [Serial and Batch Bundle](https://docs.erpnext.com/docs/v14/user/manual/en/stock/serial-and-batch-bundle)

Before version 15 the serial number was a Small Text field in which users were adding multiple serial numbers. The Small Text field has a data integrity issue with the serial number. To solve this issue we have added a separate doctype Serial and Batch Bundle with Serial, Batch as link field. The serial and batch bundle user has to create and link to the child table in the sales, purchase, and stock transactions.


<img width="1342" alt="Screenshot 2023-06-02 at 2 36 24 PM" src="https://github.com/frappe/erpnext/assets/8780500/b7c6c2dd-a6c8-41bd-82f8-b8a81f935e4f">



**Print format changes**

With the new design Serial No / Batch No fields have been replaced with Serial and Batch Bundle link field. With the new Serial and Batch Bundle you won't get the Serial Nos / Batch Nos from the same form. You need to fetch the data from the `Serial and Batch Bundle` by passing the Serial and Batch Bundle id. To get the information about Serial / Batch Nos in the print format from the Serial and Batch Bundle either you can use the Jinja method `get_serial_or_batch_nos(bundle_id)` or get the data using frappe.get_all method. For reference kindly check the print format `Purchase Receipt Serial and Batch Bundle Print`

# Hierarchy Chart moved to Frappe HR

Hierarchy charts were added as generic classes to visualize hierarchies for [Org Charts](https://github.com/frappe/erpnext/pull/26261). 
As it is not being used anywhere in ERPNext as of now, it has been removed in v15 and moved to the [hrms](https://github.com/frappe/hrms/pull/597) repo. `html2canvas`, a dependency added for exporting org charts to images is also removed from ERPNext. 

So if you are using these JS classes or the `html2canvas` library, you can install `hrms` or create a custom app for the functionality using these.