### Setup

Stata should be set up to have two spaces per tab. This ensures that do-files will align in the same way when loaded by different authors.

### Style guide

#### Variable names and labels
Variable names should be short but informative. use underscores rather than camelStyle. Use variable labels to clarify variable names if necessary.

#### Assigning values and logical operators
Use " = " for defining variables, "==" for logicals

```
xx
```


indent one tab after braces and after preserve. proper spacing improves readability


comment before code block
label variables in cleaning (to the extent possible)
use inlist() rather than var=="a" | var=="b"
Align if conditions if putting on a new line. Put &'s or |'s on the end of the prior line. 
I.e. [show a nice if condition]