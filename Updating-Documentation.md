Documentation is a core requirement for any new feature, especially if it is user-facing. Documentation for both ERPNext and Frappe must be maintained separately.

ERPNext / Frappe documentation can be maintained in both markdown or HTML. See the links below to understand how the documentation is setup.

### Documentation Sources

1. Frappe: https://github.com/frappe/frappe_io/tree/master/frappe_io/www/docs/user
2. ERPNext: https://github.com/frappe/erpnext_documentation/tree/master/erpnext_documentation/www/docs/user

To update the documentation, directly send a pull request on these pages.

### Adding Images

For ERPNext:

You can add images in the `/assets/img` folder of the documentation app and use it via the path `/assets/img/` in your page.

### In-app help

ERPNext also offers in-app help, this is also served via the sources for the web documentation. Since both `frappe_io` and `erpnxt_documentation` are frappe apps, they can be setup in any bench that wants to serve local documentation.

### Adding sidebar

To add sidebar, add a file `_sidebar.json` in the folder of the page. Example:

```json
[
 {
  "route": "/search_docs", 
  "title": "Search Docs ...", 
  "type": "input"
 }, 
 {
  "route": "/docs", 
  "title": "Docs Home"
 }, 
 {
  "route": "/docs/user", 
  "title": "User Guide"
 }, 
 {
  "route": "/docs/current/api", 
  "title": "Server API"
 }, 
 {
  "route": "/docs/current/models", 
  "title": "Models (Reference)"
 }, 
 {
  "route": "https://github.com/frappe/erpnext/tree/develop/erpnext/docs", 
  "title": "Improve Docs"
 }
]
```

### Prev, Next and Index

If you want to includes links for previous/next or index, add `{index}`, `{prev}` or `{next}` in your markdown page.

### Add Breadcrumbs

To add a [breadcrumb](https://www.smashingmagazine.com/2009/03/breadcrumbs-in-web-design-examples-and-best-practices/) to your page, simply add `<!-- add breadcrumbs -->` to the top of your manual page

### Page format for ERPNext docs

The recommended Format for ERPNext docs can be [here](https://github.com/frappe/erpnext/wiki/Page-format-for-ERPNext-docs).