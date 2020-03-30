## Command Line Options for Configuring the Test Driver

_Commands can be typed in any order, all commands must have a hyphen "-" preceding them._

_Note: "angle brackets "<>" denotes a description or list of sub-commands, the angle brackets should be ignored in the actual execution of the command._

-nosum: Do not print a summary of the test

-f \<filename>: Export the results summary to a specified text file.

-prm <none, indicate, detail>: Configure the methods for indicating a test has passed.
- none: do not indicate a test has passed
- indicate: print a dot for each passed test
- detail: print a short summary for each passed test which includes the test #, its status (pass) and hint.

-threshold <# of failed tests allowed>: Set the threshold for failed tests allowed before the test driver aborts.

-noheader: Do not print the "Running tests:" header in the summary.