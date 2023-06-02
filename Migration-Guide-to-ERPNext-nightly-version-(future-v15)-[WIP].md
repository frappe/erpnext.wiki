## Separating Modules from ERPNext to New Apps

Continuing last year's trend some more modules have been moved out as separate apps 

### - [TaxJar Integration](https://github.com/frappe/taxjar_integration)

**How does this change affect you?**

If you are currently not using any of these modules, this change won’t affect you.

However, if you are using any of these modules, when you upgrade to version 15, you will have to **install the relevant app** on your bench.

From the user's point of view, it won’t make any difference, there will be **no loss of functionality**.

If you want to raise any new issues or pull requests, you will have to raise them on the respective repository instead of raising them on the ERPNext repository.


### - Serial and Batch Bundle

Before version 15 the serial number was a Small Text field in which users were adding multiple serial numbers. The Small Text field has data integrity issue with the serial number. To solve this issue we have added separate doctype Serial and Batch Bundle with Serial, Batch as link field. The serial and batch bundle user has to create and link to child table in the sales, purchase and stock transactions.

<img width="1342" alt="Screenshot 2023-06-02 at 2 36 24 PM" src="https://github.com/frappe/erpnext/assets/8780500/b7c6c2dd-a6c8-41bd-82f8-b8a81f935e4f">



**Print format changes**

With the new design Serial No / Batch No fields has been replaced with Serial and Batch Bundle link field. If you have to get the information about Serial / Batch No in the print format, you need to get the data from the Serial and Batch Bundle and show as per your requirement in the print format. To fetch data from the serial and batch bundle in the print format user can use the Jinja method `get_serial_or_batch_nos(bundle_id)`. For the reference kindly check the print format `Purchase Receipt Serial and Batch Bundle Print`


 