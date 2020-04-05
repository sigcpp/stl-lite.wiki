# Command-line interface for the test driver

*Authors: Nicholas DeMarco, Sean Murthy*

## Overview

The following figure shows an example output the test driver generates. The 
annotations call out the different parts the driver outputs. 

![Image](example-test-driver-output.png?raw=true)

## Options

Options may be specified in any order. Each option begins with a hyphen (`-`),
followed by the option specifier, and then followed by the option's value.
The option specifier and the option's value are separated by a space. A space
also separates options, if multiple options are specified.

If an option's specifier is used, its value should also be supplied, even if the 
default value is desired for that option. That is, if the default value
is desired for an option, it is better to leave out that option from the
command line.

In this section, angle brackets `<>` are used to denote an option's possible 
value, the form of option value, or a list of permitted option values. 
Angle brackets should be left out in actual usage.
    
* `-h <yes, no>`: specify if a header should be printed at the start of a 
test. The default is to print the header. That is, it is **not** necessary 
to use the option `ht yes`.

* `-ht <header text>`: specify the header text to print, overriding the 
default text. This option is ignored if header printing is turned off using 
`-h no`.

   The header text contains the "macro" `$exe`, that macro is replaced with 
   the name of the executable file, without the filename extension or path 
   information. For example, if the executable's path is 
   `C:\stl-lite\array-test.exe`, the macro `$exe` is replaced with the 
   text `array-test`.

   The default header text is `Running $exe` (when the `-ht` option is not 
   used).

   The header text is always followed by a new line so that any output after 
   the header starts on the the line after the line containing the header.

* `-p <detail, indicate, none, auto>`: set "pass-report mode", or how passed 
tests are denoted in the output. The value should be one of the following:

    * `detail`: print the test number, the word `Pass`, and a "hint" that 
      identifies the actual test. Test number is just a sequence number, and
      "hint" is the text associated with the test. The hint is always enclosed
      in parentheses.

    * `indicate`: print a dot for each passed test. Consecutive dots in the
      output denote consecutive passing tests. This is the default pass-report 
      mode if `-f`, `-fo`, or `-fa` option is **not** used.

    * `none`: do not output anything for passed tests. This value is useful
      if test results are written to a file, possibly in a "continuous 
      integration" setting. This is the default pass-report mode if `-f`, `-fo`, 
      or `-fa` option is also used.

    * `auto`: Use `none` as pass-report mode if `-f`, `-fo`, or `-fa` option 
      is also used. Otherwise, use `indicate` as the pass-report mode. 

    **Note:** A failed test is always reported in detail. Unlike passed tests, 
    there is no option to suppress a failed test from being reported.

* `-s <yes, no>`: denote if a summary of tests should or should not printed 
when testing ends. The default action is to print a summary.

* `-t <# of failed tests to tolerate>`: set the number of failed tests 
the test driver treats as acceptable ("tolerates") before stopping tests. 
The default threshold is 0. That is, by default, the driver stops when the 
first test fails.

* `-f <filename>` or `-fo <filename>`: write all output to the specified 
file, instead of writing it to the standard output device: create the file if 
it does not exist; overwrite the file if it already exists. 

    * `<filename>` may contain the macro `$exe`, which is replaced with 
    the exeutable file's name as described in the `-ht` option.

    * The default filename extension is `.out` (used if no extension is 
    included in `<filename>`). 

* `-fa <filename>`: write all output to the specified file just as in the 
`-f` option, except append output to the file if the file already exists.


## Examples

This section illustrates the use of the different options the test driver supports.
A sample output from the driver is included with each example. 

The dots shown in the results for Examples 1 through 3 are due to `-p indicate`
being the default pass-report mode. Examples 4 through 6 illustrate different
pass-report modes.

For simplicity, all examples use `array-test.exe` as the executable file. 
In practice, substitute `array-text.exe` with the actual name and path of 
your executable.

1. **Turn header off:** `array-test.exe -h no`

    ```
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

2. **Turn header on:** `array-test.exe -h yes` (recall that `-h yes` is the 
default)

    Note that the result for Example 1 does not contain the header text seen 
    in the result for this example.

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

3. **Set custom header text:** `array-test.exe -ht "Results of array-test"` 

    ```
    Results of array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

    Alternative command-line for this example: `array-test.exe -ht "Results of $exe"`

4. **Show details for passed tests:** `array-test.exe -p detail`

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

5. **Indicate each passed test with a dot:** `array-test.exe -p indicate`
 (recall that `-p indicate` is the default if `-f`, `-fo`, `-fa` options are 
not used)

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

6. **Do not indicate passed tests:** `array-test.exe -p none`

    The result from this command-line is the same as that for Example 5,
    except the dots seen in the result for Example 5 are missing here.
 
    ```
    Running array-test:

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

5. **Set header text and show details for passed tests:** 
    
    `array-test.exe -ht "Results of $exe" -p detail`

    This example combines Examples 3 and 4, illustrating the use of multiple
    options.

    ```
    Results of array-test:
    Test# 1: Pass (s.empty())
    Test# 2: Pass (s.size())
    Test# 3: Pass (s.max_size())
    Test# 4: Pass (p.empty())
    Test# 5: Pass (p.size())
    
    Tests completed: 5
    Tests passed: 5
    Tests failed: 0
    ```

8. **Do not print test summary:** `array-test.exe -s no`

    The result from this command-line is the same as that for Example 5,
    except the test summary seen in the result for Example 5 is missing.

    ```
    Running array-test:
    ..........
    ```

9. **Print test summary:** `array-test.exe -s yes` (recall that `-s yes` 
is the default)

    ```
    Running array-test:
    ..........

    Tests completed: 10
    Tests passed: 10
    Tests failed: 0
    ```

10. **Tolerate three failed tests:** `array-test.exe -t 3`

    ```
    Running array-test:
    ...
    Test# 4: FAIL (p.size())
    Test# 5: FAIL (s.size())
    ...
    Test# 9: FAIL (p[0])
    Test# 10: FAIL (p[1])

    Tests completed: 10
    Tests passed: 6
    Tests failed: 4
    Tests stopped after 4 failure(s)
    ```

11. **Do not tolerate any failed test:** `array-test.exe -t 0` (recall that 
`-t 0` is the default)

    Comparing the result from this command-line to that from Example 10,
    it is seen that, here, testing stops after the first failure.

    ```
    Running array-test:
    ...
    Test# 4: FAIL (p.size())

    Tests completed: 4
    Tests passed: 3
    Tests failed: 1
    Tests stopped after 1 failure(s)
    ```

12. **Write output to a file:** `array-test.exe -f $exe`

    The output is the same as in Example 11, except the output is written 
    to the file `array-test.out`. The output file is created if it does not
    exist; it is overwritten if it already exists.

    Alternative command-line for this example: `array-test.exe -fo $exe`

13. **Write output to a file:** `array-test.exe -f test-results.txt`

    The effect is the same as Example 12, except the output is written 
    to the file `test-results.txt`.

14. **Append output to a file:** `array-test.exe -fa $exe`

    The output is the same as in Example 11, except the output is written 
    to the file `array-test.out`, and the file is appended to if if it 
    already exists.

15. **Append output to a file:** `array-test.exe -fa test-results.txt`

    The effect is the same as Example 14, except the output is written 
    to the file `test-results.txt`.

16. **Omit header, omit pass reports, and omit summary:** 
    
    `array-test.exe -h no -p none -s no`

    If all tests pass, this command-line does not produce any output, and thus
    this combination of options is generally not recommended. Nevertheless,
    this combination can be helpful if the test driver is to be "silent" when
    all tests pass.

    The following is a possible result from this command-line if a test fails:

    ```
    Test# 4: FAIL (p.size())
    ```