Writing and maintaining tests is hard work, so you should leverage all the tools at your disposal to make it as painless as possible. pytest offers a streamlined approach to testing which simplifies the testing process and empowers you to focus on writing high-quality tests.

Quoting Brian Okken in his 2014 book “Python Testing with Pytest“:

> Here are a few of the reasons pytest stands out above many other test frameworks:
> - Simple tests are simple to write in pytest.
> - Complex tests are still simple to write.
> - Tests are easy to read.
> - Tests are easy to read. (So important it’s listed twice.)
> - You can get started in seconds.
> - You use assert to fail a test, not things like self.assertEqual() or self.assertLessThan(). Just assert.
> - You can use pytest to run tests written for `unittest` or `nose`.

The main differences summarized:

| **Feature**      | **pytest**                             |
|------------------|----------------------------------------|
| Syntax           | Simpler, less boilerplate code         |
| Test Discovery   | Automatic discovery                    |
| Assertions       | More readable and informative messages |
| Parameterization | Easier test parameterization           |
| Scoping          | More granular control over scope       |
| Plugins          | Rich ecosystem of plugins              |

If `pytest` is so good, why did we learn `unittest`?

While `pytest` offers advantages for complex projects, `unittest` remains a valuable tool, especially for beginners or smaller projects.  Being part of the Python standard library, `unittest` is a reliable choice with a simpler structure, making it easier to learn for those new to testing. Additionally, `unittest`'s compatibility with older Python versions makes it a likely candidate for existing codebases you might encounter in professional settings.  Understanding both frameworks equips you to effectively write tests in various scenarios.

Before continuing, install `pytest` (after connecting to a virtual environment!) with
```
pip install pytest
```

Check out the [amazing documentation](https://docs.pytest.org/en/8.0.x/how-to/index.html#how-to).

## First example

We will once again reimplement the same idea using the function  `reverse_string`, this time with `pytest`.

```python
# funcs.py
def reverse_string_bad(text: str) -> str:
    """Reverses the order of any given string.
    
    Throws a TypeError on inputs that are not strings.
    """
    return text[::-1]
```

Were you a fan of the syntax from the first lesson? Well, it’s coming back! Python drops most the clunky syntax introduced in `unittest`.

```python
# test_reverse_string_pytest.py
from funcs import reverse_string_bad as reverse_string


def test_reverse_string_letters():
    assert reverse_string("abc") == "cba", "abc reversed is cba"


def test_reverse_string_numbers():
    assert reverse_string("12345") == "54321", "12345 reversed is 54321"


def test_reverse_string_mixed():
    assert reverse_string("12abc45") == "54cba21", "12abc45 reversed is 54cba21"


def test_reverse_string_int():
    try:
        reverse_string(123)
        assert False, "Should raise TypeError on integers"
    except TypeError as e:
        pass


def test_reverse_string_list():
    try:
        reverse_string([1, 2, 3])
        assert False, "Should raise TypeError on lists"
    except TypeError as e:
        pass

    
def test_fail():
    assert reverse_string("abcd") == "abcd", "abcd reversed is abcd"
```
Quick observations:
- Note that in this version we use the "bad" version of `reverse_string` as noted in the import
- We got rid of the `if __name__ == "__main__":` part. Pytest takes care of this automatically!

You may notice that while in `unittest`, we need to invoke the test routine by a runner or calling `unittest.main()`. But in PyTest, we simply pass the file to the module. The PyTest module will collect all the functions defined with prefix test and call them one by one. And then it will verify if any exception is raised by the assert statement. It can be more convenient to allow the tests to stay with the business logic.

Now, we can simply run the file like so from the command line:
`pytest test_reverse_string_pytest.py`

```
===================== test session starts =====================
platform linux -- Python 3.11.6, pytest-8.1.1, pluggy-1.4.0
rootdir: /Pytest
collected 6 items                                             

test_reverse_string_pytest.py ....FF                    [100%]

========================== FAILURES ===========================
__________________ test_reverse_string_list ___________________

    def test_reverse_string_list():
        try:
            reverse_string([1, 2, 3])
>           assert False, "Should raise TypeError on lists"
E           AssertionError: Should raise TypeError on lists
E           assert False

test_reverse_string_pytest.py:28: AssertionError
__________________________ test_fail __________________________

    def test_fail():
>       assert reverse_string("abcd") == "abcd", "abcd reversed is abcd"
E       AssertionError: abcd reversed is abcd
E       assert 'dcba' == 'abcd'
E         
E         - abcd
E         + dcba

test_reverse_string_pytest.py:34: AssertionError
=================== short test summary info ===================
FAILED test_reverse_string_pytest.py::test_reverse_string_list - AssertionError: Should raise TypeError on lists
FAILED test_reverse_string_pytest.py::test_fail - AssertionError: abcd reversed is abcd
================= 2 failed, 4 passed in 0.02s =================
```
- Note the informative and easy-to-read report!
- The colours help navigate the eyes to problems
- Pytest, unlike like in `unittest`, runs the tests in order of appearance in the file: `....FF` means that the first 4 tests passed, but the last 2 failed
- The information for the last test makes it very clear what happened: we asked for the output "abcd" but we got "dcba" 

The manual testing from lesson 1 did not use elegant syntax for exception handling. Thankfully, pytest does. We can rewrite the exception tests above as:

```python
import pytest


def test_reverse_string_int():
    with pytest.raises(TypeError):
        reverse_string(123)


def test_reverse_string_list():
    with pytest.raises(TypeError):
        reverse_string([1, 2, 3])
```

Now, if we fix the reverse_string function or simply at the top we do 

```python
from funcs import reverse_string
```

instead of 

```python
from funcs import reverse_string_bad as reverse_string
```

and fix test_fail to expect “dcba” correctly, and re-run the test file from the command-line, we get:

```
===================== test session starts =====================
platform linux -- Python 3.11.6, pytest-8.1.1, pluggy-1.4.0
rootdir: /PyTestTesting
collected 6 items                                             

test_reverse_string_pytest.py ......                    [100%]

====================== 6 passed in 0.01s ======================
```

## Exercises

### Do all exercises from lesson 1 and 2 but in pytest

Re-implement all exercises from the previous lessons using the pytest framework. Don't forget to add _pytest to the file names to differentiate between the "manual" (first lesson), unittest (2nd lesson), and pytest (this lesson) versions.

### Testing balanced parentheses

Consider the following function:

```python
def is_balanced(expression: str) -> bool:
  """Checks if a string expression has balanced parentheses ((), [], {})."""
  stack = []
  mapping = {")": "(", "]": "[", "}": "{"}
  for char in expression:
    if char in mapping.values():
      stack.append(char)
    elif char in mapping:
      if not stack or stack.pop() != mapping[char]:
        return False

  return not stack
```

- Think about various cases how to test and break this function
- Write at least 10 tests for this function
- Think about what exceptions should be thrown in this function in order to improve its usage
- Implement tests using pytest for these exceptions

### Testing roman numeral to integer conversion

Consider the following function:

```python
def roman_to_int(roman_num: str) -> int:
  """Converts a basic Roman numeral string (I, V, X, L, C) to an integer (limited to values up to 3999)."""
  roman_map = {"I": 1, "V": 5, "X": 10, "L": 50, "C": 100, "M": 1000}
  total = 0
  prev_val = 0
  for char in roman_num:
    val = roman_map[char]
    total += val
    # Handle subtractive notation (e.g., IV, IX)
    if prev_val < val and prev_val in (1, 10, 100):
      total -= 2 * prev_val
    prev_val = val
  return total
```
- Think about various cases how to test and break this function
- Write at least 10 tests for this function
- Think about what exceptions should be thrown in this function in order to improve its usage
- Implement tests using pytest for these exceptions
