## Command Line Options for Configuring the Test Driver

_Commands can be typed in any order; all commands must have a hyphen "-" preceding them._

_**Note:** angle brackets "<>" denotes a description or list of sub-commands, the angle brackets should be left out in the actual execution of the command._


***


`-nosum`: do not print a summary of the test

`-f <filename>`: export the results summary to a specified text file, will overwrite file if file already exists.

`-fappend <filename>`: append the result summary to a specified file, will create new file if file doesn't exist.

`-prm <none, indicate, detail>`: configure the methods for indicating a test has passed.
- none: do not indicate a test has passed
- indicate: print a dot for each passed test
- detail: print a short summary for each passed test which includes the test #, its status (pass) and hint.

`-threshold <# of failed tests allowed>`: set the threshold for failed tests allowed before the test driver aborts.

`-noheader`: do not print the "Running tests:" header in the summary.