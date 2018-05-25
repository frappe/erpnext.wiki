# Coding Standards

1. **Translated Strings:** All user facing strings / text must be wrapped in the `__("")` function in javascript and `_("")` function in Python, so that it is shown as translated to the user.
1. **Deprecated API:** The API used in the pull request must be the latest recommended methods and usage of globals like `cur_frm` must be avoided.
1. **Whitespace and indentation:** The ERPNext and Frappe Project uses tabs (I know and we are sorry, but its too much effort to change it now and we don't want to lose the history). The indentation must be consistent whether you are writing Javascript or Python. Multi-line strings or expressions must also be consistently indented, not hanging like a bee hive at the end of the line. We just think the code looks a lot more stable that way.
1. **SQL Injections:** If you are writing direct SQL query, don't use `.format` to replace strings. Example `frappe.db.sql('select age from tabUser where name='{}'.format(user))` is wrong. It should be `frappe.db.sql('select age from tabUser where name=%s', user)`
1. **Complex Conditions:** Code must be easy to read, so don't try clubbing multiple conditions in one line and make it complex. If you have a line that has multiple AND or OR, break it up into multiple conditions.
1. **Function Sequence:** If you have multiple functions in a file, the most significant function should be on the top and the inner functions should be below. Check the example below:
  ```
  def fa():
    fb()
    fc()

  def fb():
    pass

  def fc():
    pass
  ```
