# Command Line Options for Configuring the Test Driver

_Commands can be typed in any order; all commands must have a hyphen "-" preceding them._

_**Note:** angle brackets "<>" denotes a description or list of sub-commands, the angle brackets should be left out in the actual execution of the command._


***

TODO: Place the information in two sections: the existing info in the "overview" section; add an "Examples" section showing distinct example uses. In the overview section, show the complete command-line pattern and then describe each command. Use a realistic executable file name such as `array-test.exe` in examples. For each example, show representative results produced.

## Overview

`-s <yes, no>`: print or do not print a summary at the end of the test. The default is to print a summary.

`-f <filename>` or `-fo <filename>`: write all output to the specified file: create the file if it doesn't exist; overwrite the file if it already exists. The default is to print test results to the standard output device (which is often the console/screen).

`-fa <filename>`: write all output to the specified file: create the file if it doesn't exist; append to the file if it already exists. If `<filename>` is `$exe<.ext>`, the file name used will be the same as the name of the executable file, except the filename extension will be `<.ext>`. If no extension is provided, the default filename extension is `.out`. The default is to print test results to the standard output device (which is often the console/screen).

`-p <none, indicate, detail>`: configure the methods for indicating a test has passed.
- none: do not indicate a test has passed
- indicate: print a dot for each passed test. This is the default pass report mode.
- detail: print a short summary for each passed test which includes the test #, its status (pass) and hint.

`-t <# of failed tests allowed>`: set the threshold for failed tests allowed before the test driver aborts.

`-h <yes, no>`: denotes if a header should be printed at the start of a test. The default is to print the header. The default text to print is `Running <exe file name>`, where `<exe file name>` is the name of the executable file.

`-ht <header text>`: the header text to print (will override the default header). The header text is always followed by a new line character so that any output is shown in the line after the line containing the header text. `-ht` is ignored if header printing is turned off using `-h no`.

## Examples