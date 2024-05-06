Testing is a fundamental practice in Python that involves creating small programs to
verify the correctness of your code. These tests act like safety nets, catching errors
and unexpected behavior before they cause problems in your main application.

## Why test code?

Remember doing math back in school, completing different arithmetic procedures before
combining them to get the correct answer? Imagine how you would check to ensure that the
calculations done at each step were correct, and you didn’t make any careless mistakes
or miswrote anything.

Now, extend that idea to code! We wouldn’t want to have to constantly look through our
code to statically verify its correctness, so how would you create a test to ensure that
the following piece of code actually returns the area of the rectangle?

For a specific example, imagine you work at NASA. Your job is to write software that
will be installed on computers in rockets, so it's very important that your is correct,
otherwise, you may be responsible for an expensive mistake!

One day, your boss asked you to
implement [the following function](https://codingbat.com/prob/p100958):
"Given two int values, a and b, return True if either one is 6. Or if their sum or
difference is 6."

Your implementation:

```python
def love6(a: int, b: int) -> bool:
    return a == 6 or b == 6 or a + b == 6 or a - b == 5
```

You claim to your boss that the function is correct. Without thoroughly studying the
code and its logic, however, we wouldn't know! Not everyone has the time or programming
knowledge to do that.

If you uploaded the code and claimed this is correct, your boss would eventually run
into your office blaming you for the exploded rocket - your incorrect function was used
by other developers (without them knowing it was incorrect) and caused a problem.

How can we prevent these issues?

- **Debugging** could help but is very slow - you would have to run each function
  configuration yourself and check the outputs, much like we did with `print` above.
- **Documentation** helps with understanding how something should be implemented, but
  does not _ensure_ that the implementation is correct.
- **Colleagues checking your code** is a very good practice but is often slow and not
  everyone can understand your code.

Instead, we recommend automated testing:



- **Increased Reliability**: Tests help identify bugs and ensure your code functions as
  intended under various conditions.
- **Tests act as a safety net for pinpointing errors**. Imagine debugging a large project that throws a cryptic error message after running the entire codebase. With tests in place, you can isolate specific sections of code and run them independently. This targeted approach allows you to identify the exact piece of code responsible for the error, saving you valuable time and frustration.
- **Improved Maintainability**: Well-tested code is easier to understand and modify in
  the future, as tests can confirm that changes haven't broken existing functionality.
- **Running tests is fast**: After changing a function, you can just re-run the already
  written tests to see if it fits the requirement. No need to ask your colleague to
  check it.
- **Clearer Code**: The process of writing tests often clarifies your own thinking about
  how the code should behave, leading to cleaner and more concise code.

## Writing your first test

We do not want to make such silly mistakes again as we did with the `love6` function.
Let's learn how to write tests to find such mistakes quickly.

You probably have done _manual testing_ of your code in the past using `print`
statements. Let's implement them for `love6`:

```python
print(love6(1, 2))  # Outputs False
print(love6(5, 6))  # Outputs True
print(love6(1, 5))  # Outputs True
print(love6(12, 12))  # Outputs False
```

Testing with `print` requires us to check the output in the console, though. To make
this more automatic, we use Python's keyword `assert`:

```python
assert love6(1, 2) == False, "Must be False: neither arg is 6, nor is the sum or subtraction equal to 6"
assert love6(5, 6) == True, "Must be True: second arg is 6"
assert love6(1, 5) == True, "Must be True: 1 + 5 = 6"
assert love6(12, 12) == False, "Must be False: neither arg is 6, nor is the sum or subtraction equal to 6"
```

Here, we check if the function call returns the expected output and we write a message  for the cases when that doesn't happen.

Alright, the function seems to work fine! We even tested it with 4 examples. Can we `git push` now?

That would be unwise. The problem is, we didn't test enough, we did not check the corner
cases of our program's requirements.

Currently, `love6` works for the few examples, but in reality it does not fit the whole
requirement description, specifically the part "return True if the difference between a
and b is 6".

If we write a test for this part:

```python
assert love6(13, 7) == True, "Must be True, because 13 - 7 = 6"
```

The test does not pass! Notice that we no longer have to manually check the console to
figure out if the function is wrong. Because we wrote an informative assertion error
message, it points us to the fault:

```
assert love6(13, 7) == True, "Must be True, because 13 - 7 = 6"
       ^^^^^^^^^^^^^^^^^^^^
AssertionError: Must be True, because 13 - 7 = 6
```

We see the place where the assertion failed, and we can direct our attention to
investigate it. It should now be easier to find the bug.

## Automating testing

_Exploratory testing_, like the first attempt above, is a form of testing that is done
without a plan. In an exploratory test, you’re just trying out new things and exploring
the program. That is why it was insufficient to "hand in" the program after the first
four print statements - we would have missed one crucial part of the requirement.

For a thorough manual testing approach, you'd ideally create a list of all your
application's features, the various inputs it can handle, and the anticipated outputs.
However, with each code change, meticulously going through every single item on that
list becomes tedious.

This is where automated testing comes in. Automated testing is the execution of your
test plan (the parts of your application you want to test, the order in which you want
to test them, and the expected responses) by a script instead of a human. In the
previous section we saw a transition from manual to automating testing.

However, the example we saw as limited, it was difficult to follow which parts of the
testing plan were already achieved or not.

Next, we introduce some best practices for testing and in the next lessons we will
employ Python libraries to help us even more.

## A more structured example

An important question to think about when writing tests is "what can go wrong when
calling this function?".
Alternatively - how can I break this? (In order to prevent it from breaking!)

**The structure of a test should loosely follow this workflow:**
1. Create your inputs
2. Execute the code being tested using the input, capturing the output
3. Compare the output with an expected result

Consider the following function without its implementation:

```python
# funcs.py
def reverse_string(text: str) -> str:
    """Reverses the order of any given string.
    
    Throws a TypeError on inputs that are not strings.
    """
    # Some implementation here
```

**The function name, function descriptions (docstrings), and type hints are quite
essential in designing tests as they define what the function does and how you can
expect it to behave. These three components give you clues what you should test for.
Ideally, you should not even have to look into the implementation of a function to test
it.**

Judging only from the function name, description, input and output type hints, let's
think how to answer the question "What can go wrong when calling this function?"

- If I give it a string, does the function reverse it correctly?
- If I give it a string of numbers, does the function reverse it correctly?
- If I give it a string of a mix of letters and numbers, does the function reverse it
  correctly?
- What if I call the function with an argument that is not a string, does it indeed fail
  gracefully (output an appropriate error like `TypeError`)?

Now, consider the function with its implementation.

```python
# funcs.py
def reverse_string(text: str) -> str:
    """Reverses the order of any given string.
    
    Throws a TypeError on inputs that are not strings.
    """
    return text[::-1]
```

Let's write tests for it. First, let's create a new file `test_reverse_string.py` to
store all tests in.

Now, let's implement tests for each of our questions raised above in separate functions
and give them a descriptive title to know which of them we are testing.

```python
# test_reverse_string.py
from funcs import reverse_string


def test_reverse_string_letters():
    assert reverse_string("abc") == "cba", "abc reversed is cba"


def test_reverse_string_numbers():
    assert reverse_string("12345") == "54321", "12345 reversed is 54321"


def test_reverse_string_mixed():
    assert reverse_string("12abc45") == "54cba21", "12abc45 reversed is 54cba21"


if __name__ == "__main__":
    test_reverse_string_letters()
    test_reverse_string_numbers()
    test_reverse_string_mixed()
    print("Tests passed")
```

If we run this test file, we get "Tests passed". So far so good. Try it yourself.

Now, let's implement our last test case where we try to call the same function with
different argument types than `str`.

```python
# # test_reverse_string.py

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


if __name__ == "__main__":
    test_reverse_string_letters()
    test_reverse_string_numbers()
    test_reverse_string_mixed()
    test_reverse_string_int()
    test_reverse_string_list()
    print("Tests passed")
```

If we run this, the integer test will indeed pass. However, we will get
an `AssertionError` as `reverse_string` works on lists when it shouldn't, the function
description promised to throw a type error on inputs that are not strings. We have found
a bug.

Let us fix the incorrect code.

```python
# funcs.py
def reverse_string(text: str) -> str:
    """Reverses the order of any given string.
    
    Throws a TypeError on inputs that are not strings.
    """
    if not isinstance(text, str):
        raise TypeError("Input must be string")

    return text[::-1]
```

Rerun the test file again, the five tests now pass! Our tests covered the main things we
can expect from the `reverse_string` as outlined in the function description, so we can
be reasonably sure about its correctness.

While we can always brainstorm additional input scenarios to test our software, time
constraints often prevent us from doing that. **Ideally, each line of code within the
function should be executed by at least one test case, thus showing that each line of
the function works as intended.**

## Exercises

In the following exercises, we highly recommend to follow the approach as
in [a more structured example](#a-more-structured-example).

1. Consider the following function

```python
def sum_of_three_ints(a: int, b: int, c: int) -> int:
    return a + b + c
```

Write tests for this function and consider the following cases:

- All negative inputs
- `a` positive, `b` negative, `c` negative
- `a` negative, `b` positive, `c` negative
- `a` negative, `b` negative, `c` positive
- `a` negative, `b` positive, `c` positive
- `a` positive, `b` negative, `c` positive
- `a` positive, `b` positive, `c` negative
- All positive inputs

2. Consider the following function

```python
def find_largest_number(numbers: list) -> float:
    """Finds the largest number in a list of numbers."""
    if not numbers:
        return None
    largest = numbers[0]
    for num in numbers:
        if num > largest:
            largest = num
    return largest
```

Write tests for this function and consider the cases:

- List with positive integers
- List with positive floats
- List with negative integers
- List with negative floats
- List with positive and negative numbers
- Empty list
- List with duplicate values

3.

```python
def sum_numbers(list_of_numbers: list) -> float:
    """Sum all numbers in a list."""
    return sum(list_of_numbers[:-1])
```

- Write 5 tests for it.
- After running your tests, do you notice a bug in the function?
- Fix the function and re-run your tests.
- Write tests for making sure that the function raises `ValueError` if not all elements
  in the argument are numbers

4. Consider the following function:

```python
def calculate(num1: float, num2: float, operator: str) -> float:
    """Performs basic arithmetic operations on two numbers using operators (+, -, *, /).
    """
    if operator == "+":
        return num1 + num2
    elif operator == "-":
        return num1 - num2
    elif operator == "*":
        return num1 * num2
    elif operator == "/":
        if num2 == 0:
            raise ZeroDivisionError("Division by zero")
        return num1 / num2
    else:
        raise ValueError("Invalid operator")
```

- Think of ways how you could break this code - call the function in a way that adheres
  to the function description but the answer is incorrect.
- Write 10 tests for it checking all possibilities for each argument.
- The function description lacks details about when and what errors the function throws.
  Add the correct description.
- Implement tests reflecting the errors if you haven't already.

5.

We can also test classes. To test a class, first instantiate an object,
e.g. `Rectangle(2, 3)` and then call its methods to test it.
Write at least 2 tests for each method for the class `Rectangle`.

```python
class Rectangle:
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def get_area(self) -> float:
        return self.width * self.height

    def set_width(self, width: float) -> None:
        self.width = width

    def set_height(self, height: float) -> None:
        self.height = height
```

6.

- Write a function `calculate_grade(score)` that takes a numerical score (0-100) and
  returns the corresponding letter grade (A, B, C, D, F) along with any bonus points
  awarded.
- Invent the logic for numerical score to grade letter conversion yourself and document
  it in a docstring for the function.
- Write tests for valid scores, negative scores, scores above 100, scores hitting grade
  boundaries (e.g., 89.9 vs 90), and how bonus points are awarded and reflected in the
  grade.

7.

- Implement a solution to [this problem](https://codingbat.com/prob/p181624).
- Submit your solution via "Go", look at the output of the website's tests and implement
  the same ones in Python.
- Change your solution a bit (break it)
- Make sure that your solution passes as many tests in the website as it does in your
  Python approach. That is, implement a way to go to the next test even if one failed
  and print which tests failed and which didn't.
