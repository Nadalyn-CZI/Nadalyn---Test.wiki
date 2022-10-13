# Assert keyword
([Taken from [January 2022 testing workshop video](https://drive.google.com/file/d/1DaMrRz-rLRQ6-_y0J8O3GRpVPCn0rgYs/view): go to minute 05:23)

The key to testing in Python is the [assert](https://docs.google.com/presentation/d/1RFja0o6cZ8lAalAve8heuJ-Lrb4nOSUnfdpOSEhqqNo/edit#slide=id.g107356847e4_0_22)keyword. We assert a boolean expression and create an error message for when that expression is false. 

`Assert <Boolean expression>, <error message>`

If the Boolean expression is true, code execution continues as though the assert statement doesn’t exist. If it is false, an assertion error is thrown, an exception raised, and the error message displayed. 

Here is a simple function, `get_grade_from_mark`. It takes a mark (score) from zero to 100. If the mark (score) is more than 50, the grade is Pass; if it’s less than 50, the grade is Fail.

`def get_grade_from_mark(mark):`  
>        `if mark > 50`  
>>            `return “Pass”`  
>        `else: `  
>>            `return “Fail”`  


``get_grade_from_mark`` can be tested by writing two test functions. 

## Test for Pass
When the mark is > 50, call `get_grade_from_mark` and assert that the grade is what we expect (either Pass or Fail). When testing the passing case, test that the grade is Pass. If it's not Pass, the best practice is to write a helpful error message like, `“Expected {mark} to pass but result was {grade}.”` 

`def test_get_grade_pass(mark):`  
>        `grade = get_grade_from_mark(mark):`  
>        `assert grade == “Pass”, f”Expected {mark} to pass, but result was{grade}”`  

## Test for Fail
Test the same thing for Fail to test all options. Everything is almost the same, so copy and paste and change a few words to create the second test. 

`def test_get_grade_fail(mark):`  
>       `grade = get_grade_from_mark(mark):`  
>       `assert grade == “Fail”, f”Expected {mark} to fail, but result was{grade}”`  

If we expect 65 to pass and 43 to fail and we get to this point, no exception has been raised. Print “All passing.”

`if name == “_main_”;`  
>        `test_get_grade_pass(65)`  
>        `test_get_grade_fail(43)`  
>        `print(“All passing.”)`  

In the same directory, we run `example_func.py` on the command line. 

`(plugin-quality) ddoncilapop@czimacos3399 workshop % python example_func.py`  
`All passing. `  

That all passes. If a mark of 70 is expected to fail, the test will look like this: 

`if name == “_main_”;`  
>       `test_get_grade_pass(65)`  
>        `test_get_grade_fail(70)`  
>        `print(“All passing.”)`  

If we assert that 70 fails, the assertion error, “Expected something to fail, but the result was pass.” would be thrown, which is correct. It would look like this:

`(plugin-quality) ddoncilapop@czimacos3399 workshop % python example_func.py`  
`Traceback (most recent call last):`  
>   `File “/Users/ddoncilapop/CZI/plugin-workshop/plugin-quality/workshop/example_func.py” line 20, in <module> test_get_grade_fail(70)`  
>   `File “/Users/ddoncilapop/CZI/plugin-workshop/plugin-quality/workshop/example_func.py” line 16, in <module> test_get_grade_fail`  
>   `Assert grade == “Fail”, f”Expected {mark} to fail, but result was {grade}”`  
`AssertionError: Expected 70 to fail, but result was Pass. `  

Note that when the assertion fails, traceback occurs. 

This is not particularly useful. This function has to be called explicitly to test different marks. There’s not much detail when the code is running. We just get “All passing.” and there’s no information about other tests when one of the tests fails.

Making testing more convenient is where [testing frameworks](https://docs.google.com/document/d/15dB8m-W1gJx0NOOa3BU62C6i-hsG7Fi52RXPiLs33C0/view) come in.