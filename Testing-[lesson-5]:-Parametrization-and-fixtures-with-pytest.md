## What is parametrization in pytest?

Parametrization in pytest is a technique for running the same test with different sets of data. It allows you to write concise and reusable tests that can be executed multiple times with various inputs.

Benefits:
- **Reduced Code Duplication**: Write a single test function and parametrize it to avoid duplicating test logic for different scenarios.
- **Improved Test Coverage**: Easily explore different edge cases and variations in your tests by providing a range of input values.
- **Cleaner and More Readable Tests**: Focus on the core test logic instead of repeating boilerplate code for each data set.


## Example of parametrization in code

Consider the extended pytest code for testing `reverse_string`:
```python
from funcs import reverse_string_bad as reverse_string
import pytest


def test_reverse_string_letters():
    assert reverse_string("abc") == "cba", "abc reversed is cba"


def test_reverse_string_numbers():
    assert reverse_string("12345") == "54321", "12345 reversed is 54321"


def test_reverse_string_mixed():
    assert reverse_string("12abc45") == "54cba21", "12abc45 reversed is 54cba21"


def test_reverse_string_one_letter():
    assert reverse_string("a") == "a"
    
    
def test_reverse_string_two_letters():
    assert reverse_string("ab") == "ba"

    
def test_reverse_string_two_numbers_different():
    assert reverse_string("15") == "51"


def test_reverse_string_two_numbers_same():
    assert reverse_string("77") == "77"
    

def test_reverse_string_int():
    with pytest.raises(TypeError):
        reverse_string(123)


def test_reverse_string_list():
    with pytest.raises(TypeError):
        reverse_string([1, 2, 3])


def test_reverse_string_set():
    with pytest.raises(TypeError):
        reverse_string({1, 2, 3})


def test_reverse_string_dict():
    with pytest.raises(TypeError):
        reverse_string({1: "a", 2: "b", 3: "c"})
```

That's a lot of lines and a lot of repetition here. All of these tests take either of the shapes:

```python
def test_reverse_string_<for some correct input>():
    assert reverse_string("<some string>")

    
def test_reverse_string_<on some bad input>():
    with pytest.raises(TypeError):
        reverse_string(<some bad input>)
```

With `pytest` parametrization we can rewrite our original code as follows:
```python
# test_reverse_string_parametrized.py
import pytest

@pytest.mark.parametrize("input_text, expected_output", [
    ("abc", "cba"),
    ("12345", "54321"),
    ("12abc45", "54cba21"),
    ("a", "a"),
    ("ab", "ba"),
    ("15", "51"),
    ("77", "77"),
])
def test_reverse_string_correct(input_text, expected_output):
    assert reverse_string(input_text) == expected_output 

    
@pytest.mark.parametrize("bad_input", [
    123,
    [1, 2, 3],
    {1, 2, 3},
    {1: "a", 2: "b", 3: "c"}
])
def test_reverse_string_raises_type_error(bad_input):
    with pytest.raises(TypeError):
        reverse_string(bad_input)
```

You can use parametrization to separate the test data from the test behavior so that it’s clear what the test is testing, and also to make the different test cases easier to read and maintain.

## What are fixtures in pytest?

In pytest, fixtures are a mechanism for managing test dependencies and providing shared state between tests. They help you write cleaner, more maintainable, and reusable tests.

What are Fixtures?
- Fixtures are Python functions decorated with `@pytest.fixture` and have a return value. These functions are executed before each test that requests them.
- They are responsible for setting up test environments, providing test data, or performing any necessary pre-test or post-test operations.
- By encapsulating this logic in fixtures, you avoid code duplication and ensure a consistent setup for your tests. 

Quick small example before fixtures:
```python
import pytest
from shapes import Rectangle


def test_negative_case(): 
    empty_rectangle = Rectangle(0, 0)
    empty_rectangle.set_width(-1)
    empty_rectangle.set_height(2)
    assert empty_rectangle.get_area() == -1

    
def test_empty_rectangle_correct(empty_rectangle):
    empty_rectangle = Rectangle(0, 0)
    assert empty_rectangle.get_area() == 0
```

After fixtures:
```python
import pytest
from shapes import Rectangle


@pytest.fixture
def empty_rectangle():
    return Rectangle(0, 0)
 

def test_negative_case(empty_rectangle): 
    empty_rectangle.set_width(-1)
    empty_rectangle.set_height(2)
    assert empty_rectangle.get_area() == -1, "incorrect negative output"

    
def test_empty_rectangle_correct(empty_rectangle): 
    assert empty_rectangle.get_area() == 0
```

Note that, this `empty_rectangle` can be shared across functions. 

Benefits of Using Fixtures:
- **Reduced Boilerplate Code**: Eliminate the need to repeat setup and teardown logic within each test.
- **Improved Reusability**: Share common test data or resources across multiple tests.
- **Enhanced Readability**: Keep tests focused on the core assertions, making them easier to understand.
- **Simplified Teardown**: Fixtures can handle cleaning up resources or database connections after tests have run.

## Example of fixtures in code

Recall the `OrderCalculator` class we built in the previous lesson. We paste it here for convenience:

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

And its tests:

```python
# tests/order_calculator/test_order_calculator_methods.py

from order_calculator import OrderCalculator
import pytest


def test_add_one_item_correct():
    # Setup object
    order_calculator = OrderCalculator()
    # Each item is a tuple of name, price, and quantity
    item = ("Apples", 2, 4)
    # Execute main method to test
    order_calculator.add_item(item)
    # Test the functionality
    assert order_calculator.get_items() == [item]


def test_add_multiple_items_correct():
    order_calculator = OrderCalculator()

    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)

    order_calculator.add_item(item1)
    order_calculator.add_item(item2)
    order_calculator.add_item(item3)

    assert order_calculator.get_items() == [item1, item2, item3]


def test_add_item_raises_error_if_item_less_than_len_3():
    order_calculator = OrderCalculator()
    item = ("Apples", 2)

    # Execute main method to test
    with pytest.raises(ValueError):
        order_calculator.add_item(item)


def test_add_item_raises_error_if_none_first_in_item():
    order_calculator = OrderCalculator()

    item = (None, 2, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        order_calculator.add_item(item)


def test_add_item_raises_error_if_none_second_in_item():
    order_calculator = OrderCalculator()

    item = ("Apples", None, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        order_calculator.add_item(item)


def test_add_item_raises_error_if_none_third_in_item():
    order_calculator = OrderCalculator()

    item = ("Apples", 2, None)
    # Execute main method to test
    with pytest.raises(ValueError):
        order_calculator.add_item(item)


def test_calculate_subtotal_one_item():
    # Setup object
    order_calculator = OrderCalculator()
    item = ("Apples", 2, 4)
    order_calculator.add_item(item)
    # Execute main method to test
    res = order_calculator.calculate_subtotal()
    # Execute main method to test and test the functionality
    assert res == 8


def test_calculate_subtotal_multiple_items():
    order_calculator = OrderCalculator()

    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)

    order_calculator.add_item(item1)
    order_calculator.add_item(item2)
    order_calculator.add_item(item3)

    res = order_calculator.calculate_subtotal()

    assert res == 16.7
```

Similarly as in the parametrization part, we see a lot of repetition. Here, the main repetition is the various instantiations of `OrderCalculator` object before testing. Fixtures help us standardize this. We put our fixtures into the `conftest.py` file because pytest expects fixtures in this file:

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

Now, the object "setup" part of our tests can be taken away and we are left with shorter, more focused tests: 

```python
# tests/order_calculator/test_order_calculator_methods.py
from order_calculator import OrderCalculator
import pytest


def test_add_one_item_correct(new_order_calculator: OrderCalculator):
    # Each item is a tuple of name, price, and quantity
    item = ("Apples", 2, 4)
    # Execute main method to test
    new_order_calculator.add_item(item)
    # Test the functionality
    assert new_order_calculator.get_items() == [item]


def test_add_multiple_items_correct(new_order_calculator: OrderCalculator):
    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)
    new_order_calculator.add_item(item1)
    new_order_calculator.add_item(item2)
    new_order_calculator.add_item(item3)
    assert new_order_calculator.get_items() == [item1, item2, item3]


def test_add_item_raises_error_if_item_less_than_len_3(new_order_calculator: OrderCalculator):
    new_order_calculator = OrderCalculator()
    item = ("Apples", 2)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_first_in_item(new_order_calculator: OrderCalculator):
    item = (None, 2, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_second_in_item(new_order_calculator: OrderCalculator):
    item = ("Apples", None, 8)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_add_item_raises_error_if_none_third_in_item(new_order_calculator: OrderCalculator):
    item = ("Apples", 2, None)
    # Execute main method to test
    with pytest.raises(ValueError):
        new_order_calculator.add_item(item)


def test_calculate_subtotal_one_item(order_calculator_with_one_item: OrderCalculator):
    res = order_calculator_with_one_item.calculate_subtotal()
    # Execute main method to test and test the functionality
    assert res == 8


def test_calculate_subtotal_multiple_items(order_calculator_with_multiple_items: OrderCalculator):
    res = order_calculator_with_multiple_items.calculate_subtotal()
    assert res == 16.7
```

## Exercises

1. Adjust your solution to first lesson's exercises using parametrization.
2. Adjust your solution to second lesson's exercises on `is_prime` and `make_chocolate` using parametrization.
3. Adjust your solution to third lesson's exercises (balanced parentheses and roman numeral to integer conversion)
4. Write 2-3 more useful fixtures for the `OrderCalculator` used in this lesson which can then be used for tests. Implement those tests.
5. Adjust your solution to second lesson's exercise on `POSSystem` using fixtures.
6. Write a fixture for reading a csv file. In the fixture, make sure that each column is automatically converted from string to an appropriate python type. For example, the csv data
```
player_id,date,name,surname,score
57,2024-01-12,John,Doe,87.2
...
```
should return a list where each columns type is integer, datetime, string, string, float. Return this parsed CSV data from a fixture and write at least 5 tests using this fixture.