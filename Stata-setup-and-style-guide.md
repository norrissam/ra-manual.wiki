### Setup

Stata should be set up to have two spaces per tab. This ensures that do-files will align in the same way when loaded by different authors.

### Style guide

#### Variable names and labels
Variable names should be short but informative. use underscores rather than camelStyle. Use variable labels to clarify variable names if necessary.

#### Assigning values and logical operators
Use " = " for defining variables, "==" for logicals. This improves readability by making it immediately claer whether an expression is part of a logical operator or an assignment.

For example:
```
g black = race=="B" if race!=""
```

#### Intentation

Indent one tab (two spaces) after braces and after preserves. This improves code readability by making it clear when and at what level an operation is happening at. For example:
```
eststo clear:
foreach y in wages employment {
  forv t = 1(1)4 {
    eststo: reg `y'_y`t' incar    
  }
}
```


comment before code block
label variables in cleaning (to the extent possible)
use inlist() rather than var=="a" | var=="b"
Align if conditions if putting on a new line. Put &'s or |'s on the end of the prior line. 
I.e. [show a nice if condition]