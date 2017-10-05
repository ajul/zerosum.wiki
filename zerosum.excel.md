## Installing xlwings

Several steps taken from [xlwings UDF installation instructions](http://docs.xlwings.org/en/stable/udfs.html).

`> pip install xlwings`

`> pip install pypiwin32`

`> xlwings addin install`

Then, go into Excel. Choose

`File > Options > Trust Center > Trust Center Settings... > Macro Settings`

and enable `Trust access to the VBA project object model`.

## Importing UDFs

`xlwings tab > User Defined Functions (UDFs) > UDF Modules`

Enter `zerosum.excel`.

## Shortcomings

* At current xlwings UDFs only work on Windows.
* The UDFs don't seem to work with the Undo command.