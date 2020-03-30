## Command Line Options for Configuring the Test Driver

_Commands can be typed in any order; all commands must have a hyphen "-" preceding them._

_**Note:** angle brackets "<>" denotes a description or list of sub-commands, the angle brackets should be left out in the actual execution of the command._


***

TODO: Place the information in two sections: the existing info in the "overview" section; add an "Examples" section showing distinct example uses. In the overview section, show the complete command-line pattern and then describe each command. Use a realistic executable file name such as `array-test.exe` in examples. For each example, show representative results produced.

`-nosum`: do not print a summary of the test

Alternative: `-s <yes or no>`: print/not a summary at end of test. The default is to print a summary.

`-f <filename>`: export the results summary to a specified text file, will overwrite file if file already exists.

Alternative: `-f <filename>` or `-fo <filename>`: write all output to the specified file: create the file if it doesn't exist; overwrite the file if it already exists.

`-fappend <filename>`: append the result summary to a specified file, will create new file if file doesn't exist.

Alternative: `-fa <filename>`: write all output to the specified file: create the file if it doesn't exist; append to the file if it already exists.

Add: If `<filename>` is `$exe<.ext>`, the file name used will be the same as the name of the executable file, except the filename extension will be `<.ext>`. The default filename extension is `.out`. For example, if the exe is in the file array-test.exe, the command `-f $exe` causes all output to be written to the file `array-test.out`.

Add: The default is to print test results to the "standard output device" (which is often the console/screen).

`-prm <none, indicate, detail>`: configure the methods for indicating a test has passed.
- none: do not indicate a test has passed
- indicate: print a dot for each passed test
- detail: print a short summary for each passed test which includes the test #, its status (pass) and hint.

Add: `indicate` is the default pass-report mode

Alternative: I wonder if `-p` suffices instead of `-prm`

`-threshold <# of failed tests allowed>`: set the threshold for failed tests allowed before the test driver aborts.

Alternative: I wonder if `-t` is better instead of `-threhsold`

`-noheader`: do not print the "Running tests:" header at start of tests.

Alternative: `-h <yes or no>` to denote if a header should be printed at start of tests. The default is to print the header

Add: `-ht <header text>`: the actual header text to print. The default is to print the text `Running <exe file name>`, where `<exe file name>` is the name of the executable file, without the filename extension or the path information. The header text is always followed by new line character so that any output is shown in the line after the line containing the header text.

`-ht` is ignored if header printing is turned off using `-h no`.