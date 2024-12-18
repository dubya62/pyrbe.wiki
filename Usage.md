# Basic Usage
Each statement in the RBE is a "rule".
By creating a rule, you are saying that all clauses of the rule are equal.

# Basic Rule Syntax
```
"else if" eq "elif" if lang = "python"
```
* Each rule is made up of clauses separated by eq and delimited by ", followed by an optional if clause (for conditional rules)
* Variables and functions for the conditional will be supplied in a dictionary at runtime

# Metric Syntax
```
"else if":0:1 eq 
"elif":1:0 if lang = "python"
```
* You can add a metric value after each clause to help with minimizing/maximizing a metric during substitution
* Note that if the line ends in eq, the next clause can go on the next line

# Regex
```
"else \{ .*" eq "else : \\n" if lang = "python"
```
* You are allowed to use simple regex based matching to match tokens
* Any regex tokens must be escaped with \ to use that literal token
```
. - any token
+ - repeat one or more times
* - repeat zero or more times
" - delimit rules
{x, y} - repeat from x to y times
| - match multiple tokens
$ - set variable
% - get variable
\ - escape character
( - start group
) - end group
? - match opener
! - match closer
```

## Regex Examples
* `". if ."` matches any token, if, any token
* `".+ if .+"` matches one or more of any token, if , and one or more of any token
* `".* if .*"` matches any number of any token, if , and any number of any token
* `"if|else+"` matches if or else for one or more times
* `"if \( .*$1 \)"` saves the tokens matched to the .* into variable 1
* `"%1 %2 %3"` concatenates the tokens matched with variables 1, 2, and 3 (cannot match with this clause if these variables were not set
* `"if \(? .* \)!"` creates a stack and appends to it when a matches to \( happens, and pops when \) matches. \)! will match to the matching token
