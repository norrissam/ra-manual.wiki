### Setup

Stata should be set up to have two spaces per tab. This ensures that do-files will align in the same way when loaded by different authors.

### Style guide

#### Variable names and labels
Variable names should be short but informative. use underscores rather than camelStyle. Use variable labels to clarify variable names if necessary. To the extent possible, variables should be labelled in cleaning files rather than analysis files.

#### Assigning values and logical operators
Use " = " for defining variables, "==" for logicals. This improves readability by making it immediately claer whether an expression is part of a logical operator or an assignment.

For example:
```
g black = race=="B" if race!=""
```

#### Indentation

Indent one tab (two spaces) after braces and after preserves. This improves code readability by making it clear when and at what level an operation is happening at. For example:
```
eststo clear
foreach y in wages employment {
  forv t = 1(1)4 {
    eststo: reg `y'_y`t' incar    
  }
}
```

#### Commenting and spacing

Comments should succinctly describe what the following code is doing. Spacing can make it clear which code a comment pertains to:
```
// calculate time to next case
bys id (date_filed): g time_to_next = date_filed[_n+1] - date_filed if id==id[_n+1]
label var time_to_next "Time to next case"

// make indicator for next case within x days
forv j in 180 365 {
  g next_case_within`j' = time_to_next<=`j'
  label var next_case_within`j' "Next case within `j' days"
}
```

Spacing should also be used to improve readability when you are doing similar operations. For example:
```
label var n_prev_cases "Number of previous cases"
label var fel_case     "Case includes felony felony charges" 
```
is much clearer than
```
label var n_prev_cases "Number of previous cases"
label var fel_case "Case includes felony felony charges" 
```

#### Spacing and logical operations
Long logical conditions (three or more ifs or ors) should be split across multiple lines. Operators should go before the line break, and the logical conditions should be aligned with spaces.

For example,
```
keep if reason_desc=="SHOCK INCARC/YOA BOOT" | ///
	reason_desc=="YOA TERM SATISFIED" | ///
	status_desc=="YOA PAROLE - CONDITIONAL" | ///
        status_desc=="INTENSIVE SUPERVISION" 
```
if much easier to read than if it was all on one line. Even better is 
```
keep if inlist(reason_desc,"SHOCK INCARC/YOA BOOT","YOA TERM SATISFIED") | ///
	inlist(status_desc=,"YOA PAROLE - CONDITIONAL","INTENSIVE SUPERVISION")
```
which simplifies and streamlines the logical operation.




#### Commenting and spacing

use inlist() rather than var=="a" | var=="b"
Align if conditions if putting on a new line. Put &'s or |'s on the end of the prior line. 
I.e. [show a nice if condition]