# Testing [lesson 2]: unittest

In this lesson we will be learning how to use a Python library to help us run our test
suites (collections of tests). We will first consider `unittest` as it's the oldest
Python testing library out there, is prevalent in many projects, and is built into
Python - no need to install anything!

Why do we need unit testing frameworks since Python, as we have seen in the previous
lesson, offers the `assert` keyword? Unit testing frameworks help
- Find all test files in the project and run them with a single command
- Allow us to run multiple tests on the same function with different parameters
- Check for expected exceptions
- Offers more information about which tests passed and which didn't
- Offer more information why the tests failed
- etc.

## First example

Recall the first version of the function `reverse_string` from the last lesson.

```python
# funcs.py
def reverse_string(text: str) -> str:
    """Reverses the order of any given string.
    
    Throws a TypeError on inputs that are not strings.
    """
    return text[::-1]
```

We will write equivalent tests as we did in the previous lesson, but this time
using `unittest`.

`unittest` requires that:
- You use a series of special assertion methods in the `unittest.TestCase` class instead
  of the built-in `assert` statement
- You put your tests into classes as methods

Create a new file `test_reverse_string_unittest.py` and write the tests:

```python
# test_reverse_string_unittest.py
import unittest
from funcs import reverse_string


class TestReverseString(unittest.TestCase):
    def test_reverse_string_letters(self):
        self.assertEqual(reverse_string("abc"), "cba", "abc reversed is cba")

    def test_reverse_string_numbers(self):
        self.assertEqual(reverse_string("12345"), "54321", "12345 reversed is 54321")

    def test_reverse_string_mixed(self):
        self.assertEqual(reverse_string("12abc45"), "54cba21",
                         "12abc45 reversed is 54cba21")


if __name__ == "__main__":
    unittest.main()
```

Without running the code yet, let's compare the above code with what we learned in the previous lesson:
- Need to import `unittest`
- Need to create a testing class which inherits from `unittest.TestCase`
- Need to write methods (`self` is needed as argument) inside this testing class instead
  of functions
- Instead of `assert` use `self.assertEqual` with necessary arguments. Check the [list of all assert methods](https://docs.python.org/3/library/unittest.html#assert-methods). 
- Some space is saved (by PEP8 standards) because spaces within two functions is two
  lines, but spaces within two methods is one line
- There are no separate function calls within `if __name__ == "__main__":`, we simply
  have `unittest.main()`
- We got rid of `print("Tests passed")` because `unittest` will write that anyway

Let us now run the test file. You can run it via Pycharm (Pycharm has a nice UI for
testing) or from the command line `python test_reverse_string_unittest.py`. We will
assume that you run the tests from the command line.
We get:

```
...
----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
```

The information we get is:

- Three tests passed, indicated by `...`, a dot for each passed test
- `Ran 3 tests in 0.000s` - quick information about how many in total were run and how
  long it took
- `OK` at the end means that all tests passed

Let us add two methods testing exceptions from last lesson:

```python
# test_reverse_string_unittest.py
import unittest
from funcs import reverse_string


class TestReverseString(unittest.TestCase):
    def test_reverse_string_letters(self):
        self.assertEqual(reverse_string("abc"), "cba", "abc reversed is cba")

    def test_reverse_string_numbers(self):
        self.assertEqual(reverse_string("12345"), "54321", "12345 reversed is 54321")

    def test_reverse_string_mixed(self):
        self.assertEqual(reverse_string("12abc45"), "54cba21",
                         "12abc45 reversed is 54cba21")

    def test_reverse_string_int(self):
        with self.assertRaises(TypeError, msg="Should raise TypeError on integers"):
            reverse_string(123)

    def test_reverse_string_list(self):
        with self.assertRaises(TypeError, msg="Should raise TypeError on lists"):
            reverse_string([1, 2, 3])


if __name__ == "__main__":
    unittest.main()
```

Quick observations:

- The `with` and `self.assertRaises` is a much more elegant treatment of checking for
  raised exceptions
- We didn't have to add any extra function calls in `if __name__ == "__main__":`

Let us now run the test file. As in the previous lesson, we now have one test that
fails:

```
..F..
======================================================================
FAIL: test_reverse_string_list (__main__.TestReverseString.test_reverse_string_list)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "test_reverse_string_unittest.py", line 22, in test_reverse_string_list
    with self.assertRaises(TypeError, msg="Should raise TypeError on lists"):
AssertionError: TypeError not raised : Should raise TypeError on lists

----------------------------------------------------------------------
Ran 5 tests in 0.000s

FAILED (failures=1)
```

- First line `..F..` shows that the first two tests passed, then one failed, and then
  two tests passed again
- The failed tests output more information about why it failed or not which should help
  us debug the issue

Again, we see that our function `reverse_string` should throw a `TypeError` if the input
is not a string. Let's fix that.

Now, add yet another (wrong) test `test_fail` which fails but not because of exceptions:

```python
# test_reverse_string_unittest.py
import unittest
from funcs import reverse_string


class TestReverseString(unittest.TestCase):
    def test_reverse_string_letters(self):
        self.assertEqual(reverse_string("abc"), "cba", "abc reversed is cba")

    def test_reverse_string_numbers(self):
        self.assertEqual(reverse_string("12345"), "54321", "12345 reversed is 54321")

    def test_reverse_string_mixed(self):
        self.assertEqual(reverse_string("12abc45"), "54cba21",
                         "12abc45 reversed is 54cba21")

    def test_reverse_string_int(self):
        with self.assertRaises(TypeError, msg="Should raise TypeError on integers"):
            reverse_string(123)

    def test_reverse_string_list(self):
        with self.assertRaises(TypeError, msg="Should raise TypeError on lists"):
            reverse_string([1, 2, 3])

    def test_fail(self):
        self.assertEqual(reverse_string("abcd"), "abcd", "abcd reversed is abcd")


if __name__ == "__main__":
    unittest.main()
```

And after we run this file:

```
F.....
======================================================================
FAIL: test_fail (__main__.TestReverseString.test_fail)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/paulius/personal/pycharm-projects/CodeAcademyPythonMaterial/test_reverse_string_unittest.py", line 26, in test_fail
    self.assertEqual(reverse_string("abcd"), "abcd", "abcd reversed is abcd")
AssertionError: 'dcba' != 'abcd'
- dcba
+ abcd
 : abcd reversed is abcd

----------------------------------------------------------------------
Ran 6 tests in 0.001s

FAILED (failures=1)
```

The testing framework `unittest` nicely shows us why our test failed: we expected `abcd`
but we got `dcba`. We made a typo in writing the test! Clearly, this helps immensely
when testing the actual functionality of your code as we see what the function returned
and what we expected.

## Exercises

1. Reimplement all exercises from the previous lesson using the `unittest` framework.
   Don't forget to add `_unittest` to the file names to differentiate between the "
   manual" (first lesson) and `unittest` (this lesson) versions.
2. Consider the following function:

```python
def is_prime(num: int) -> bool:
    """Checks if a number is prime (greater than 1 and only divisible by 1 and itself)."""
    if num <= 1:
        return False
    if num <= 3:
        return True
    if num % 2 == 0 or num % 3 == 0:
        return False
    i = 5
    while i * i <= num:
        if num % i == 0 or num % (i + 2) == 0:
            return False
        i += 6
    return True
```

- Read on Wikipedia about primal numbers to get ideas what to test for
- Think about various cases how to test and break this function
- Write at least 10 tests for this function
- Think about what exceptions should be thrown in this function
- Implement tests using `unittest` for these exceptions

3. Consider the following classes:

```python
from dataclasses import dataclass


@dataclass
class Product:
    """
    A simple Product class to store product information.
    """
    product_id: int
    name: str
    price: float


class POSSystem:
    """
    A simple Point of Sale (POS) system to manage products and sales.
    """

    def __init__(self):
        # Dictionary to store products (product_id: Product object)
        self.products = {}
        # List to hold items in the current shopping cart
        self.current_cart = []

    @classmethod
    def get_all_products(cls) -> dict:
        """
        Class method to retrieve a dictionary of all products.
        """
        # Return a copy to avoid modifying original data
        return dict(cls().products)

    def add_product(self, product_id: int, name: str, price: float) -> Product | None:
        """
        Adds a new product to the system and returns the product object.
        """
        if product_id in self.products:
            print(f"Error: Product ID {product_id} already exists.")
            return None
        self.products[product_id] = Product(product_id, name, price)
        return self.products[product_id]

    def remove_product(self, product_id: int) -> Product | None:
        """
        Removes a product from the system and returns the removed product object (or None if not found).
        """
        if product_id not in self.products:
            print(f"Error: Product ID {product_id} not found.")
            return None
        removed_product = self.products.pop(product_id)
        return removed_product

    def add_to_cart(self, product_id, quantity) -> str:
        """
        Adds a product to the current shopping cart and returns a success message (or error message).
        """
        if product_id not in self.products:
            return f"Error: Product ID {product_id} not found."
        if quantity <= 0:
            return f"Error: Invalid quantity. Please enter a positive number."
        self.current_cart.append((product_id, quantity))
        return "Product added to cart successfully."

    def remove_from_cart(self, product_id: int, quantity: int) -> str:
        """
        Removes a product from the current shopping cart and returns a success message (or error message).
        """
        if not self.current_cart:
            return "Error: Cart is empty."
        for i, (cart_id, cart_quantity) in enumerate(self.current_cart):
            if cart_id == product_id:
                if quantity > cart_quantity:
                    return f"Error: Requested quantity ({quantity}) exceeds cart quantity ({cart_quantity})"
                self.current_cart.pop(i)
                if quantity < cart_quantity:
                    self.current_cart[i] = (cart_id, cart_quantity - quantity)
                return "Product removed from cart successfully."
        return f"Error: Product ID {product_id} not found in cart."

    def view_cart(self) -> float:
        """
        Displays the items in the current shopping cart and their total price, returning the total price as a float.
        """
        if not self.current_cart:
            print("Cart is empty.")
            return 0.0
        total_price = 0
        print("Shopping Cart:")
        for product_id, quantity in self.current_cart:
            product = self.products[product_id]
            price = product.price * quantity
            total_price += price
            print(
                f"\t- {quantity}x {product.name} (${product.price:.2f}) - ${price:.2f}")
        print(f"Total: ${total_price:.2f}")
        return total_price

    def checkout(self) -> float:
        """
        Finalizes the current sale, clears the cart, and returns the total price.
        """
        if not self.current_cart:
            print("Cart is empty.")
            return 0.0
        # Call view_cart to calculate total before clearing
        total_price = self.view_cart()
        print("Checkout Successful!")
        self.current_cart = []
        return total_price
```
- Write 3 tests to test the creation of `Product` instance
- Write at least 3 tests for each of the methods for `POSSystem`
- (Optional) think about the methods above. What made them difficult to test? What
  recommendations would you give to the developers who implemented  `add_to_cart`
  and `remove_from_cart` methods? How would you change these methods so that they would
  be easier to test and use by other Python programmers?

4.

This exercise will practice your ability to understand what to expect from a function
before implementing it.

- Before implementing the function, first write at least 7 tests for it.
- Then, try to run them. Clearly, they will fail immediately.
- Start implementing the function after each step try running your tests to see if your
  implementation is correct.
- Use this approach to implement the function `make_chocolate` to solve the following
  problem:
  We want to make a package of `goal` kilos of chocolate. We have small bars (1 kilo
  each) and big bars (5 kilos each). Return the number of small bars to use, assuming we
  always use big bars before small bars. Return -1 if it can't be done.
