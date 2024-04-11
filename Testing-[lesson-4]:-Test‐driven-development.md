## What is Test-driven development (TDD)?

> TDD isn’t something that comes naturally. It’s a discipline, like a martial art.

-- Test-Driven development with Python by Harry J.W. Percival, 2017

**In TDD the first step is always the same: write a test.**

First we write the test; then we run it and check that it fails as expected. Only then do we go ahead and build some of our app.

This is in contrast to how most software is developed. We are used to a "develop fast and break things" approach, whereas TDD is a more thought-out method.

More concretely, the three rules of TDD proposed by Robert C. Martin are:

- You are not allowed to write any production code unless it is to make a failing unit test pass.
- You are not allowed to write any more of a unit test than is sufficient to fail, and compilation failures are failures.
- You are not allowed to write any more production code than is sufficient to pass the one failing unit test.

This way, you are assured that you have a test for every component you develop.

## Example of TDD

In TDD you need to know what to test for. So, when we do TDD we must first underst what we want to implement and why. In this scenario, we will develop an `OrderCalculator` class using a TDD approach. This class calculates the total price and any applicable taxes for an order.

Functionality:
- Add items to the order with a name, price, and quantity.
- Calculate the subtotal of the order (sum of item prices multiplied by quantity).
- Apply a sales tax based on a provided tax rate (percentage).
- Calculate the total price including tax.
- Retrieve the names of all products in the order they were added.

You will notice that when you're writing the tests, you're already thinking of how to use the object you are trying to test. This makes implementation the subsequent easier!

Let's implement and run the tests using `pytest`.

```python
# test_order_calculator.py
from order_calculator import OrderCalculator


def test_create_order_calculator():
    assert OrderCalculator() is not None
```

Run the test. It will fail immediately because of the import. You can create a new file `order_calculator` with the _minimum_ implementation to make the test pass.

```python
# order_calculator.py
class OrderCalculator:
    pass
```

**Tip:** for comfort, go ahead and split the PyCharm screen into two parts: one with `test_order_calculator.py` and the other with implementation `order_calculator.py`.

Let us continue with the tests.

```python
# test_order_calculator.py
from order_calculator import OrderCalculator


def test_create_order_calculator():
    assert OrderCalculator() is not None

    
def test_create_order_calculator_items_empty():
    assert OrderCalculator()._items == []
    
    
def test_create_order_calculator_get_items_empty():
    assert OrderCalculator().get_items() == []
```

Implement the `get_items()` method.

```python
# order_calculator.py

class OrderCalculator:
    def __init__(self):
        self._items = []

    def get_items(self) -> list:
        """Returns the list of items in the order."""
        return self._items
```

Test adding an item.

```python
# test_order_calculator.py
from order_calculator import OrderCalculator

# Other tests here

def test_add_one_item():
    # Setup object
    order_calculator = OrderCalculator()
    # Each item is a tuple of name, price, and quantity
    item = ("Apples", 2, 4)
    # Execute main method to test
    order_calculator.add_item(item)
    # Test the functionality
    assert order_calculator.get_items() == [item]


def test_add_multiple_items():
    order_calculator = OrderCalculator()
    
    item1 = ("Apples", 2, 4)
    item2 = ("Pears", 2.5, 3)
    item3 = ("Oranges", 1.2, 1)
    
    order_calculator.add_item(item1)
    order_calculator.add_item(item2)
    order_calculator.add_item(item3)
    
    assert order_calculator.get_items() == [item1, item2, item3]
```

Back to implementation.

```python
# order_calculator.py
class OrderCalculator:
    def __init__(self):
        self._items = []

    def get_items(self) -> list:
        """Returns the list of items in the order."""
        return self._items

    def add_item(self, item: tuple) -> None:
        """Adds an item to the order."""
        self._items.append(item)
```

Run the tests. So far, we should have 5 passing tests which check whether `OrderCalculator` class is instantiated and add items as we expect.

Now, test that each item in the order must have a specific format.

```python
# test_order_calculator.py
from order_calculator import OrderCalculator
import pytest

# Other tests here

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
```

**Tip:** don't hesitate to have long and descriptive test names. Also, we recommend splitting up all testing cases as much as possible (like the first, second, third cases above). Both of these recommendations lead to seeing clearer what happened once the tests fail. 

Update `add_item` to raise errors when input format is wrong.

```python
# order_calculator.py
class OrderCalculator:
    def __init__(self):
        self._items = []

    def get_items(self) -> list:
        """Returns the list of items in the order."""
        return self._items

    def add_item(self, item: tuple) -> None:
        """Adds an item to the order.
        
        The item is a tuple of form (name, price, quantity)
        
        Raises a ValueError if the item is not of the correct form.
        """
        if len(item) < 3:
            raise ValueError("The item consists of 3 values: name, price, and quantity")
        
        if None in item:
            raise ValueError("There must be no None in the item!")

        self._items.append(item)
```

Let's test the functionality "Calculate the subtotal of the order (sum of item prices multiplied by quantity)."

```python
# test_order_calculator.py
from order_calculator import OrderCalculator

# Other tests here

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

Implement:

```python
# order_calculator.py

# rest of the class here

    def calculate_subtotal(self) -> float:
        """Calculates the price of all items in the order without tax."""
        subtotal = 0
        for item in self._items:
            price = item[1]
            quantity = item[2]
            subtotal += price * quantity
        return subtotal
```

So on and so forth until all the requirements are satisfied - you get the idea. Finish testing and implementing this class as an exercise later. 

This new approach of writing software may feel a bit tedious. However, this approach is likely overall faster than the usual approach of "develop fast and break things". This is primarily because you don't waste time "breaking things" by the very definition of TDD.  

## Structuring tests

As you have probably noticed, there's many tests. Navigating in the file may become tedious. It may therefore be a good idea to structure your tests a bit. At the very least you could separate them with comments. For example:

```python
# test_order_calculator.py
from order_calculator import OrderCalculator

# === Testing creating OrderCalculator ===

def test_create_order_calculator():
    assert OrderCalculator() is not None

    
def test_create_order_calculator_items_empty():
    assert OrderCalculator()._items == []
    
    
def test_create_order_calculator_get_items_empty():
    assert OrderCalculator().get_items() == []

# === Testing adding item === 

# ... 

# === Testing calculating subtotal === 

# ...

# === Testing setting tax rate ===   

# ...

# === Testing calculate total ===   

# ...

# === Testing get item names ===   

# ...
```

Perhaps even better would be to separate into different files by a similar functionality:

```
project/
│
├── order_calculator/
│   ├── __init__.py
│   └── order_calculator.py
└── tests/
    ├── __init__.py
    └── order_calculator/
        ├── __init__.py
        ├── test_order_calculator_setup.py
        ├── test_order_calculator_add_item.py
        ├── test_order_calculator_calculate_subtotal.py
        ├── test_order_calculator_set_tax_rate.py
        ├── test_order_calculator_calculate_total.py
        └── test_order_calculator_get_item_names.py
```

Note that we added a few `__init__.py` files for the tests to find the module correctly. Also, the `project/order_calculator/__init__.py` file has this line:
```python
# project/order_calculator/__init__.py
from .order_calculator import OrderCalculator
```

You can then simply run all of these tests at the same time by running `pytest` or specifying the directory `pytest tests/order_calculator/`.

## Exercises

1. Write tests and implement the function using the following description:

Given a string, return the string made of its first two chars, so the String "Hello" yields "He". If the string is shorter than length 2, return whatever there is, so "X" yields "X", and the empty string "" yields the empty string "". 

2. Write tests and implement the function using the following description:

Given a string, return a "rotated left 2" version where the first 2 chars are moved to the end. The string length will be at least 2.

3. Write tests and implement the function using the following description:

Given an array of integers of length 3, figure out which is larger, the first or last element in the array, and set all the other elements to be that value. Return the changed array.

4. Write tests and implement the function using the following description:

Given 2 ints, a and b, return their sum. However, sums in the range 10..19 inclusive, are forbidden, so in that case just return 20.

5. Finish developing `OrderCalculator` by writing tests first that adhere to the requirements. Follow-up these tests with appropriate implementations.

6. Implement the [hangman game](https://github.com/p-skaisgiris/code-academy-exercises/blob/main/mini_projects.md#hangman-c) using a TDD approach.

7. Implement the first 3 stages of [the bank simulation project](https://github.com/p-skaisgiris/code-academy-exercises/blob/main/mini_projects.md#bank-simulation-c) using a TDD approach.