# Command Line Options for Configuring the Test Driver

## Overview

_Commands can be typed in any order; all commands must have a hyphen "-" 
preceding them._

_**Note:** angle brackets "<>" denotes a description or list of 
sub-commands, the angle brackets should be left out in the actual execution 
of the command._


The following is an example of the kind of output the the driver generates. 
The annotations call out the different parts the driver outputs. 
`array-test.exe` will be used as the example executable file for all
command examples.

*********EXAMPLE PICTURE HERE***********
    
* `-s <yes, no>`: print or do not print a summary at the end of the test. 
The default is to print a summary.

* `-f <filename>` or `-fo <filename>`: write all output to the specified 
file: create the file if it doesn't exist; overwrite the file if it already
 exists. The default is to print test results to the standard output device
 (which is often the console/screen).

  `-fa <filename>`: write all output to the specified file: create the 
file if it doesn't exist; append to the file if it    already exists.
    
    * If `<filename>` is `$exe<.ext>`, the file name used will be the 
    same as the name of the executable file,  except the filename 
    extension will be `<.ext>`. If no extension is provided, the default 
filename extension is `.out`. The default is to print test results to the 
standard output device (which is often the console/screen).
 

* `-p <none, indicate, detail>`: configure the methods for indicating a 
test has passed.
    * none: do not indicate a test has passed
    * indicate: print a dot for each passed test. This is the default pass 
    report mode.
    * detail: print a short summary for each passed test which includes the
     test #, its status (pass) and hint.

* `-t <# of failed tests allowed>`: set the threshold for failed tests 
allowed before the test driver aborts on next failure. Default threshold 
is 0. That is, by default, the driver stops when the first test fails.

* `-h <yes, no>`: denotes if a header should be printed at the start of a 
test. The default is to print the header. The default text to print is 
`Running <exe file name>`, where `<exe file name>` is the name of the 
executable file.

* `-ht <header text>`: the header text to print 
(will override the default header). The header text is always followed by a
new line character so that any output is shown in the line after the line 
containing the header text.

    * `-ht` is ignored if header printing is turned off using `-h no`.

## Examples

_Examples provided will show the command as it should be written on the
command line given the example executable `array-test.exe`, followed by the an
example result. In practice, substitute `array-text.exe` with the name of
your executable._

* Control how passed tests are indicated: `-p <detail, indicate, none>`

    * Command line: `array-test.exe -p detail`

    ```
    Running array-test:
    Test# 1: Pass (s.empty())
    Test# 2: Pass (s.size())
    Test# 3: Pass (s.max_size())
    Test# 4: Pass (p.empty())
    Test# 5: Pass (p.size())
    
    Tests completed: 5
    Tests passed: 5
    Tests failed: 0
    ```

    * Command line: `array-test.exe -p indicate`

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Command line: `array-test.exe -p none`

    ```
    Running array-test:

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Control summary output: `-s <yes, no>`

    * Command line: `array-test.exe -s yes`

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Command line: `array-test.exe -s no`

    ```
    Running array-test:
    ..........
    ```

* Write output to a specified file: `-f <filename>` or `-fo <filename>`

    * Command line: `array-test.exe -f $exe` or `array-test.exe 
    -fo $exe`
    
        * Name of output file: `array-test.out`

    * Command line: `array-test.exe -f array-test-results.txt` 
   
       or `array-test.exe -fo array-test-results.txt`
    
        * Name of output file: `array-test-results.txt`


* Control # of failed tests allowed before program aborts on next failure: 
`-t <# of failed tests allowed>`

    * Command line: `array-test.exe` <-- uses default threshold of 0
    
    ```
    Running array-test:
    ...
    Test# 4: FAIL (p.size())

    Tests completed: 4
    Tests passed: 3
    Tests failed: 1
    Tests stopped after 1 failure(s)

    * Command line: `array-test.exe -t 3`

    ```
    Running array-test:
    ...
    Test# 4: FAIL (p.size())
    Test# 5: FAIL (s.size())
    ...
    Test# 9: FAIL (p[0])
    Test# 10: FAIL (p[1]

    Tests completed: 10
    Tests passed: 6
    Tests failed: 4
    Tests stopped after 4 failure(s)
    ```

* Turn header on or off: `-h <yes, no>

    * Command line: `array-test.exe -h yes`

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Command line: `array-test.exe -h no`

    ```
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Control the text of the header: `-ht <header text>`

    * Command line: `array-test.exe -ht "Results of array-test"` 
    
    or `array-test.exe -ht "Results of $exe"`

    * Example result:
    ```
    Results of array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Append output to a specified file: `-fa <filename>`

    * Command line: `array-test.exe -fa $exe`

        * Name of output file: `array-test.out`

   * Output file before command is run:
    ```
    Running list-test:
    ..........

    Tests completed: 16
    Tests passed: 16
    Tests failed: 0
    ```

    * Output file after command is run:
    ```
    Running list-test:
    ................

    Tests completed: 16
    Tests passed: 16
    Tests failed: 0
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Write output to a specified file: `-f <filename>` or `-fo <filename>`

    * Command line: `array-test.exe -f $exe` or `array-test.exe 
    -fo $exe`
    
        * Name of output file: `array-test.out`

    * Command line: `array-test.exe -f array-test-results.txt` 
   
       or `array-test.exe -fo array-test-results.txt`
    
        * Name of output file: `array-test-results.txt`
