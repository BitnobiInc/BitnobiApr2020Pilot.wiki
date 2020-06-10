## Frequently Asked Questions about Using Bitnobi


_I dragged some elements onto the Workflow Canvas Editor, but I cannot connect them with arrows. Why?_
* you need to get data into the current element and press "Apply" before you can connect to the next element.
* for example say you have the dragged the elements `Importer`, `Select` and `Result` onto your canvas. First you need to upload a CSV file to the `Importer`, press "Apply" and see the Preview Data. Now you can connect the `Importer` to the `Select` element.

***

_Is it possible to perform any kind of filtering with the canvas? Say I want to select all the female patients from an imported dataset._
* To do filtering you can use the `Select` element. It allows you to attach a "where" condition to a specific column. When matching string values you can use the "like" condition to specify a matching substring.

***

_Where can I find sample code for the `Script` workflow canvas element for reading Bitnobi input data and writing Bitnobi output data to the next cell?_
* If you press the "Sample Template" button in the Script Editor, it will paste in some sample code that reads the input data and writes to output data. There are sample templates for both Python and R.

***

_How do I read in Bitnobi input data in a `Script` element using R?_
* In R scripting, the Bitnobi input data is accessible through the `get_input()` function. For example you can print the entire input set with `print(get_input())`.

***

_How can I read in Bitnobi input data in a `Script` element into a python pandas dataframe?_
* in a python script, the input CSV filename is available as `io.input_file` and the output CSV filename is `io.output_file`:
```
import pandas as pd
df = pd.read_csv(io.input_file)
print(df)
df.to_csv(io.output_file)

```
* the output of `print()` statements are only visible in the `Script` editor. They are only for your debugging purposes and will not appear in the Bitnobi output data flow.
***


