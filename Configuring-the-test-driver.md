# Command Line Options for Configuring the Test Driver

_Commands can be typed in any order; all commands must have a hyphen "-" preceding them._

_**Note:** angle brackets "<>" denotes a description or list of sub-commands, the angle brackets should be left out in the actual execution of the command._

***

## Overview

The following is an example of the kind of output the the driver generates. 
The annotations call out the different parts the driver outputs.

    ```
    Running array-test:                
    Test# 1: Pass (s.empty())
    Test# 2: Pass (s.size())
    Test# 3: FAIL (s.max_size())
    
    Tests completed: 5
    Tests passed: 5
    Tests failed: 0
    Tests stopped after 1 failure(s)
    ```


* `-s <yes, no>`: print or do not print a summary at the end of the test. The default is to print a summary.

* `-f <filename>` or `-fo <filename>`: write all output to the specified file: create the file if it doesn't exist; overwrite the file if it already exists. The default is to print test results to the standard output device (which is often the console/screen).

  `-fa <filename>`: write all output to the specified file: create the file if it doesn't exist; append to the file if it    already exists.
    
    * If `<filename>` is `$exe<.ext>`, the file name used will be the same as the name of the executable file,  except the filename extension will be `<.ext>`. If no extension is provided, the default filename extension is `.out`. The default is to print test results to the standard output device (which is often the console/screen).
 

* `-p <none, indicate, detail>`: configure the methods for indicating a test has passed.
    * none: do not indicate a test has passed
    * indicate: print a dot for each passed test. This is the default pass report mode.
    * detail: print a short summary for each passed test which includes the test #, its status (pass) and hint.

* `-t <# of failed tests allowed>`: set the threshold for failed tests allowed before the test driver aborts. Default threshold is 0. That is, by default, the driver stops when the first test fails.

* `-h <yes, no>`: denotes if a header should be printed at the start of a test. The default is to print the header. The default text to print is `Running <exe file name>`, where `<exe file name>` is the name of the executable file.

* `-ht <header text>`: the header text to print (will override the default header). The header text is always followed by a new line character so that any output is shown in the line after the line containing the header text.

    * `-ht` is ignored if header printing is turned off using `-h no`.

## Examples

* Command: `-s <yes, no>`

    * Example command: `array-test.exe -s yes`

    * Example result:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Example command: `array-test.exe -s no`

    * Example result:

    ```
    Running array-test:
    ..........
    ```

* Commands: `-f <filename>` or `-fo <filename>`

    * Example commands: `array-test.exe -f $exe` or `array-test.exe -fo $exe`
    
        * Name of output file: `array-test.out`

    * Example result:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Example commands: `array-test.exe -f array-test-results.txt` or `array-test.exe -fo array-test-results.txt`
    
        * Name of output file: `array-test-results.txt`

    * Example result:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Command: `-fa <filename>`

    * Example command: `array-test.exe -fa $exe`

        * Name of output file: `array-test.out`

   * Example result of output file before command is run:
    ```
    Running list-test:
    ..........
    Tests completed: 16
    Tests passed: 16
    Tests failed: 0
    ```

    * Example result of output file after command is run:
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

* Command: `-p <none, indicate, detail>`

    * Example command: `array-test.exe -p none`

    * Example result:
    ```
    Running array-test:
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    *Example command: `array-test.exe -p indicate`

    * Example result:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Example command: `array-test.exe -p detail`

    * Example result:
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

* Command: `-t <# of failed tests allowed>`

    * Example command: `array-test.exe -t 3`

    * Example results:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 7
    Tests failed: 3
    ```

    ```
    Running array-test:
    ..........
    Tests completed: 3
    Tests passed: 0
    Tests failed: 3
    ```

    ```
    Running array-test:
    ..........
    Tests completed: 5
    Tests passed: 2
    Tests failed: 3
    ```

* Command: `-h <yes, no>

    * Example command: `array-test.exe -h yes`

    * Example result:
    ```
    Running array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    * Example command: `array-test.exe -h no`

    * Example result:
    ```
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

* Command: -ht <header text>

    * Example command: `array-test.exe -ht "Results of array-test"` 

    * Example result:
    ```
    Results of array-test:
    ..........
    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```
    The test driver produces the same result if the command line is: `array-test.exe -ht "Results of $exe"`
