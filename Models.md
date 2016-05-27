

## Excel

Use `ExcelModel` from the `rhodium.excel` package.  Rhodium will automatically connect parameters and responses to named cells in the Excel file, or an explicit mapping can be provided using the `cell` argument.  This functionality is only supported on Windows as it uses Win32 COM technology.  

```python

with ExcelModel("test.xlsx") as model:
    model.parameters = [Parameter("x", cell="A1"),
                        Parameter("y", cell="A2")]
    model.responses = [Response("z", cell="A3")]
```




```