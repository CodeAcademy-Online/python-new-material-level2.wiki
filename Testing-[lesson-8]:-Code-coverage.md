## What is code-coverage?

We've so far learned the main methods for testing code. However, if our project is huge, it is hard to keep track of which files, and which part of the files have been tested. Code-coverage reports help with this.

Code coverage is a metric used in software testing to measure the degree to which the source code of a program is executed when the automated tests are run. It indicates the percentage of code lines, branches, or paths that are executed by the test suite. Code coverage helps developers understand how thoroughly their code is being exercised by the tests and can be used to identify areas of code that are not adequately covered by the tests.

Here is an example of a code-coverage report we will learn to generate:

```
--------------------------------- coverage: ... ------------------------------
Name                                                       Stmts   Miss  Cover
------------------------------------------------------------------------------
order_calculator/__init__.py                                   1      0   100%
order_calculator/order_calculator.py                          18      0   100%
tests/__init__.py                                              0      0   100%
tests/order_calculator/__init__.py                             0      0   100%
tests/order_calculator/conftest.py                            21      0   100%
tests/order_calculator/test_order_calculator.py                8      0   100%
tests/order_calculator/test_order_calculator_add_item.py      37      0   100%
------------------------------------------------------------------------------
TOTAL                                                         85      0   100%
```

Why is Code Coverage Needed?
- **Quality Assessment**: Code coverage helps in assessing the quality of the test suite by indicating the parts of the code that are not tested.
- **Risk Identification**: Uncovered code may contain defects that go undetected, leading to potential bugs in the software.
- **Debugging Aid**: It assists in identifying areas of the codebase that may need further testing or debugging.
- **Guidance for Test Improvement**: Code coverage data can guide developers in improving the effectiveness of their test cases.

**Note! It is possible to reach 100% code-coverage with 0 integration tests. In such a case all of your code will work individually but there are no guarantees that all of the necessary components together will work.**

##  How to generate a code coverage report?

First, we must install code coverage which is an extension for pytest:
```
pip install pytest-cov
```

Recall the `OrderCalculator` project from a previous lesson:

```
order_calc_project
└── order_calculator/
    ├── __init__.py
    └── order_calculator.py
```

For convenience, we will paste the contents of these files:

```python
# order_calculator/__init__.py
from .order_calculator import OrderCalculator
```

```python
# order_calculator/order_calculator.py
class OrderCalculator:
    def __init__(self):
        self._items = []

    def get_items(self) -> list:
        """Returns the list of items in the order."""
        return self._items

    def add_item(self, item: tuple) -> None:
        """Adds an item to the order."""
        if len(item) < 3:
            raise ValueError("The item consists of 3 values: name, price, and quantity")

        if None in item:
            raise ValueError("There must be no None in the item!")

        self._items.append(item)

    def calculate_subtotal(self) -> float:
        """Calculates the price of all items in the order without tax."""
        subtotal = 0
        for item in self._items:
            price = item[1]
            quantity = item[2]
            subtotal += price * quantity
        return subtotal
```

Let us generate a code coverage report for this project:
```
pytest --cov-report term-missing --cov=.
```

Where `--cov=` specifies for which module to generate the report. Since we want to generate the report for the whole project, we specify a dot (meaning we want the report for the whole current directory). 

And `--cov-report=` specifies the type of report to generate. Here, we specify `term-missing` because we want to see which specific lines are not covered by tests, it generates the column `Missing` in the report:

```
-------------- coverage: ... ---------------
Name                  Stmts   Miss  Cover   Missing
---------------------------------------------------
__init__.py               1      1     0%   1
order_calculator.py      18     18     0%   1-26
---------------------------------------------------
TOTAL                    19     19     0%
```

As we see, none of the files are covered by tests. That is, there are no tests which run the lines specified in the `Missing` column.

We can also generate this report in a visually nicer HTML format:
```
pytest --cov-report html --cov=.
```

which will generate a directory `htmlcov` and you can simply open the file `htmlcov/index.html` to view the code coverage report in your browser:

![img.png](code-cov.png)

Let's add some tests:
```
order_calc_project
├── order_calculator
│   ├── __init__.py
│   └── order_calculator.py
└── tests
    ├── __init__.py
    └── order_calculator
        ├── conftest.py
        ├── __init__.py
        └── test_order_calculator.py
```

Both `tests/__init__.py` and `tests/order_calculator/__init__.py` files are empty and necessary only to make the directories packages and for the tests' imports to work. 

```python
# tests/order_calculator/conftest.py
import pytest
from order_calculator import OrderCalculator


@pytest.fixture
def new_order_calculator() -> OrderCalculator:
    return OrderCalculator()


@pytest.fixture
def order_calculator_with_one_item() -> OrderCalculator:
    calc = OrderCalculator()
    item1 = ("Apples", 2, 4)
    calc.add_item(item1)
    return calc


@pytest.fixture
def order_calculator_with_multiple_items() -> OrderCalculator:
    calc = OrderCalculator()
    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)
    calc.add_item(item1)
    calc.add_item(item2)
    calc.add_item(item3)
    return calc
```

```python
# tests/order_calculator/test_order_calculator.py
from order_calculator import OrderCalculator


def test_create_order_calculator():
    assert OrderCalculator() is not None


def test_create_order_calculator_items_empty():
    assert OrderCalculator()._items == []


def test_create_order_calculator_get_items_empty():
    assert OrderCalculator().get_items() == []
```

Let's generate the code coverage report:
```
------------------- coverage: ... -------------------
Name                                              Stmts   Miss  Cover   Missing
-------------------------------------------------------------------------------
order_calculator/__init__.py                          1      0   100%
order_calculator/order_calculator.py                 18     11    39%   11-17, 21-26
tests/__init__.py                                     0      0   100%
tests/order_calculator/__init__.py                    0      0   100%
tests/order_calculator/conftest.py                   21     13    38%   7, 12-15, 20-27
tests/order_calculator/test_order_calculator.py       8      0   100%
-------------------------------------------------------------------------------
TOTAL                                                48     24    50%
```

The results are better! In total we cover 50% of all the code. 

We cover the only line of code in `order_calculator/__init__.py` because we do `from order_calculator import OrderCalculator` in our test file.

The `order_calculator/order_calculator.py` file is 39% covered because our tests currently test for the instantiation of the class and the `get_items()` function.  

In preparation for the tests, we added the `conftest.py` file which also has some part uncovered. But we will add another test now which makes use of those fixtures.

```python
# tests/order_calculator/test_order_calculator_add_item.py
from order_calculator import OrderCalculator
import pytest


def test_add_one_item_correct(new_order_calculator):
    # Each item is a tuple of name, price, and quantity
    item = ("Apples", 2, 4)
    # Execute main method to test
    new_order_calculator.add_item(item)
    # Test the functionality
    assert new_order_calculator.get_items() == [item]


def test_add_multiple_items_correct(new_order_calculator):
    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)
    new_order_calculator.add_item(item1)
    new_order_calculator.add_item(item2)
    new_order_calculator.add_item(item3)
    assert new_order_calculator.get_items() == [item1, item2, item3]


def test_calculate_subtotal_one_item(order_calculator_with_one_item):
    res = order_calculator_with_one_item.calculate_subtotal()
    # Execute main method to test and test the functionality
    assert res == 8


def test_calculate_subtotal_multiple_items(order_calculator_with_multiple_items):
    res = order_calculator_with_multiple_items.calculate_subtotal()
    assert res == 16.7
```

The new test file investigates many possible ways to work with `OrderCalculator`. Let's see the code coverage report:

```
------------------- coverage: ... -------------------
Name                                                       Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------------------
order_calculator/__init__.py                                   1      0   100%
order_calculator/order_calculator.py                          18      2    89%   12, 15
tests/__init__.py                                              0      0   100%
tests/order_calculator/__init__.py                             0      0   100%
tests/order_calculator/conftest.py                            21      0   100%
tests/order_calculator/test_order_calculator.py                8      0   100%
tests/order_calculator/test_order_calculator_add_item.py      20      0   100%
----------------------------------------------------------------------------------------
TOTAL                                                         68      2    97%
```

Almost there! We still miss lines 12 and 15 to be called in the tests. If we take a look at `OrderCalculator` again, those lines are the times when the `ValueError` is called. Let's add tests which raise these conditions:

```python
# tests/order_calculator/test_order_calculator_add_item.py

# ... other tests here

def test_add_item_raises_error_if_item_less_than_len_3(new_order_calculator):
    new_order_calculator = OrderCalculator()
    item = ("Apples", 2)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_first_in_item(new_order_calculator):
    item = (None, 2, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_second_in_item(new_order_calculator):
    item = ("Apples", None, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_third_in_item(new_order_calculator):
    item = ("Apples", 2, None)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)
```

Check the code coverage report again:

```
------------------- coverage: ... -------------------
Name                                                       Stmts   Miss  Cover   Missing
----------------------------------------------------------------------------------------
order_calculator/__init__.py                                   1      0   100%
order_calculator/order_calculator.py                          18      0   100%
tests/__init__.py                                              0      0   100%
tests/order_calculator/__init__.py                             0      0   100%
tests/order_calculator/conftest.py                            21      0   100%
tests/order_calculator/test_order_calculator.py                8      0   100%
tests/order_calculator/test_order_calculator_add_item.py      37      0   100%
----------------------------------------------------------------------------------------
TOTAL                                                         85      0   100%
```

Done! Every line of code in this project is executed at least once by the tests!

Bear in mind that if you use follow the test-driven development methodology, you will have 100% code coverage at all times.

**Note! 100% Code coverage means that every line is executed at least once by the tests but NOT that all the tests are necessarily correct. Don't forget to take a look at the tests manually and implement integration tests!**

## Further reading

- [great general tips for testing](https://docs.python-guide.org/writing/tests/) and its [corresponding book](https://www.amazon.com/Hitchhikers-Guide-Python-Practices-Development/dp/1491933178/ref=as_li_ss_il?ie=UTF8&linkCode=li2&tag=bookforkind-20&linkId=804806ebdacaf3b56567347f3afbdbca) 
- A few books we've been using: [Test-driven development with Python](https://www.amazon.com/Test-Driven-Development-Python-Selenium-JavaScript/dp/1491958707) and [Python testing with Pytest](https://www.amazon.com/Python-Testing-pytest-Effective-Scalable/dp/1680508601)
- [hypothesis](https://github.com/HypothesisWorks/hypothesis) - write down human-understandable definitions of properties to test and let hypothesis generate the specific examples for you.
- [hypothesis-auto](https://github.com/timothycrosley/hypothesis-auto/) - automatic generation of examples for type-hinted functions.
- [awesome-python-testing](https://github.com/cleder/awesome-python-testing) - this repo aggregates many useful resources about testing in one place.

## Exercises

### Code coverage for `is_prime`

- Recall the function `is_prime` from the exercises of lesson 2 on unittests. 
- Remove your tests for a minute and generate a code coverage report for this function.
- Now, add your test cases one-by-one whilst generating the code coverage report after each one.
- At the end, make sure that each line of this function is covered by a test. Write new tests if something is missing.

### Code coverage for `is_balanced`

- Recall the function `is_balanced` from the exercises of lesson 3 on pytest. 
- Remove your tests for a minute and generate a code coverage report for this function.
- Now, add your test cases one-by-one whilst generating the code coverage report after each one.
- At the end, make sure that each line of this function is covered by a test. Write new tests if something is missing.

### Code coverage for lidar readings

- Recall the function `get_obstacle_data` and other from the exercises of lesson 7 on mocking. 
- Remove your tests for a minute and generate a code coverage report for this function.
- Now, add your test cases one-by-one whilst generating the code coverage report after each one.
- At the end, make sure that each line of this function is covered by a test. Write new tests if something is missing.

### Code coverage for POSSystem

Generate a code-coverage report for the `POSSystem` class from exercises of lesson 2 on unittests. Make sure that each line of this class is tested by your tests. Pay attention to the many checks of the data - you have to test calling some of these methods with an empty argument.

### Code coverage for the HangmanGame

If you haven't done already, implement the [hangman game](https://github.com/p-skaisgiris/code-academy-exercises/blob/main/mini_projects.md#hangman-c). Generate a code-coverage report for this. If you choose to develop this project using the TDD approach, generate a code-coverage report after each functionality has been implemented to make sure that your tests cover exactly only the functionality you implemented.