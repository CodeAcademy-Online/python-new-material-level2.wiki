## What is mocking?

> Try hard to make tests that run fast. If one single test needs more than a few milliseconds to run, development will be slowed down or the tests will not be run as often as is desirable. In some cases, tests can’t be fast because they need a complex data structure to work on, and this data structure must be loaded every time the test runs. Keep these heavier tests in a separate test suite that is run by some scheduled task, and run all other tests as often as needed.

-- The Hitchhiker's Guide to Python: Best Practices for Development by Kenneth Reitz, Tanya Schlusser, 2016


Mocking is a technique where you replace a part of your code with a simulated version, called a mock. This mock acts like the real object but allows you more control over its behavior during testing. This is when we exchange expensive fixtures (e.g. connecting to a database or reading a big data file) with cheap dummy variables simulating these fixtures.

Mocking is a mechanism to decouple outside dependencies (e.g. in fixtures), making it easy to create proper unit tests. If we don't do this, then we essentially have a slow integration test.

![asd](https://production-cci-com.imgix.net/blog/media/Testing_pyramid.jpg?ixlib=rb-3.2.1&auto=format&fit=max&q=60&ch=DPR%2CWidth%2CViewport-Width%2CSave-Data&w=750)

The built-in (from Python 3.3) `unittest.mock` library provides tools for creating mocks and making assertions about their usage. Remember, that `pytest` can run `unittest` tests as well!  Mock objects are sometimes called test doubles, spies, fakes, or stubs. _In this lesson we will not differentiate these but the internet has many pedantic conversations about their differences._

Here's a quick example adapted from [this](https://realpython.com/testing-third-party-apis-with-mocks/#your-first-mock) (you may need to `pip install requests`):

```python
# service.py
import requests


def get_posts_count() -> int:
    # Get posts from a website
    response = requests.get('http://jsonplaceholder.typicode.com/posts')

    # Count how many there are
    total = len(response.json())

    return total
```

Don't worry if you're not familiar with [requests](https://docs.python-requests.org/en/latest/index.html). The line `requests.get` connects to a website and downloads some data as a [JSON](https://docs.python.org/3/library/json.html) object (which is basically a python dictionary). We will try testing this functionality.

```python
# test_service.py
from service import get_posts_count


def test_get_posts_count_more_than_0():
    # Call the function, which will send a request to the website and then count how many posts are there.
    count = get_posts_count()
    
    # Test that there are more than 0 posts available on the website
    assert count > 0
```

In the above test, we are calling a function `get_posts_count` which, in turn, calls `requests.get`. In a sense, this is an integration test because our code's success does not ONLY rely on `get_posts_count` but also `requests.get`.

A mocked version of the test above, where we fake the connection to the internet, looks as follows:
```python
# test_service.py
from unittest.mock import patch
from service import get_posts_count


@patch('service.requests.get')
def test_get_posts_count_more_than_0(mock_get):
    # Configure the mock to return a response with an OK status code.
    mock_get.json.return_value = [
      {
        "userID": 1,
        "postID": 1,
        "title": "hello there",
        "content": "very nice post"
      },
      {
        "userID": 56,
        "postID": 2,
        "title": "hello to you, too",
        "content": "you also have a very nice post"
      }
    ]
  
    # Call the function, which will send a request to the website and then count how many posts are there.
    count = get_posts_count()
    
    # Test that there are more than 0 posts available on the website
    assert count > 0
```

In this case, we "manually edit" the behaviour of the return value of `requests.get` and, in particular, the return value of the `.json()` method. Now, our test can run even on a machine without internet because we don't _actually_ call `requests.get` which tries to reach a website, we _assume_ we get the response defined in the `mock_get`. 
But now we can successfully try testing the logic of the `get_posts_count` function. Note that the mocking was done ONLY in the testing file. 

_Remember that mocking is only useful for developing tests, we remove the mocked versions when running tests in the staging environment and use the integration tests which try to connect to the actual services before deploying our software to customers._ 

In a nutshell, here's why mocking is useful:
- **Develop integration tests**: as mentioned, it speeds up integration test development and allows you to focus on the essential things to test.
- **Isolate code**: It lets you test your code independently of external factors or dependencies. This makes your tests faster, and focused on what you're actually trying to test. 
  - For instance, you can mock an external API call to avoid actually interacting with the API during your test.
  - Run tests even if the API is not available
- **Control behavior**: You can define how the mock responds to calls, including the return values and side effects. This allows you to
  - Simulate different scenarios and test your code's behavior under various conditions. 
  - Create scenarios that are hard to reproduce with the real interface.
  - Create predictable scenarios for interfaces that have unpredictable results
- **Verify interactions**: You can verify how your code interacts with the mock object. This helps ensure that your code is using the external component correctly.

## Some real-world examples of mocking

The following outlines a few real-world applications where using mocking in your testing suite could be helpful.

Let's say you have a function that retrieves data from a sensor. In a real scenario, the sensor might malfunction or become unavailable. You would like to test how your application works in cases like this, but it's difficult (and potentially expensive) to force the sensor to malfunction. Mocking the sensor allows you to simulate these error conditions during testing. You can program the mock to raise exceptions or return unexpected data. This helps you test how your code handles these errors gracefully, ensuring your application remains robust in unexpected situations.

From a [blogpost](https://www.toptal.com/python/an-introduction-to-mocking-in-python) by Toptal:

> Perhaps we’re writing a social app and want to test out our new ‘Post to Facebook feature’, but don’t want to actually post to Facebook every time we run our test suite.
> 
> As a developer, you care more that your library successfully called the system function for ejecting a CD (with the correct arguments, etc.) as opposed to actually experiencing your CD tray open every time a test is run. (Or worse, multiple times, as multiple tests reference the eject code during a single unit-test run!)

From a [blogpost]((https://realpython.com/python-mock-library/)) by Real Python:

> If your code makes HTTP requests to external services, then your tests execute predictably only so far as the services are behaving as you expected. Sometimes, a temporary change in the behavior of these external services can cause intermittent failures within your test suite. 
> 
> Because of this, it would be better for you to test your code in a controlled environment. Replacing the actual request with a mock object would allow you to simulate external service outages and successful responses in a predictable way.

## How to mock?

The process of mocking is adding a `patch` function somewhere in your tests which "mocks" some objects which you specify by replacing them with the `Mock` class. While `patch` is the most important function, we need to first understand how the `Mock` class works since we will have to work with this "fake" object.

### The Mock and MagicMock classes

The following is adapted from [this blogpost](https://realpython.com/python-mock-library/#managing-a-mocks-return-value).

The `Mock` class can be used for mocking any object. A mock simulates the object it replaces. To achieve this, it creates attributes on the fly. In other words: you can access whatever methods and attributes you like, the mock object will simply create them. Let's take a look at an example.

When you substitute an object in your code, the Mock must look like the real object it is replacing. Otherwise, your code will not be able to use the Mock in place of the original object.

For example, if you are mocking the `requests.get` function and your program calls `json()`, then your Python mock object must also contain `json()`. Or if you are mocking the `datetime` library and if your program calls `datetime.datetime.today()`, then the Mock object must also have this `datetime.today()` function.

A Mock must simulate any object that it replaces. To achieve such flexibility, it creates its attributes when you access them:

```python
from unittest.mock import Mock
mock = Mock()
print(mock.hello) # "<Mock name='mock.hello' id='133333400843408'>"
print(mock.shout_into_the_void()) # <Mock name='mock.shout_into_the_void()' id='133333389814352'>
```

We instantiated a `Mock` class and accessed random attributes and functions on it and they were created dynamically. This allows us to use the `Mock` object to imitate any object it replaces and is thus very useful for testing to imitate expensive operations.

Consider the following code:

```python
# mocking_datetime.py
import datetime


def is_weekday():
    today = datetime.datetime.today()
    # .weekday() returns an integer: 0 is Monday, 6 is Sunday
    return 0 <= today.weekday() < 5


assert is_weekday() 
```

Since you’re testing if today is a weekday, the result depends on the day (in real life) when you run the test:
```python
python mocking_datetime.py
```

If this test passes - hooray! You're doing this on a weekday. Unfortunately, if you run the command on a weekend, your test will fail; make sure you don't overwork!

**Remember that the most important thing here is to check the logic of your your `is_weekday` function.** But it's difficult to check this logic now as the result of your function differs based on when you call it! When writing tests, it is important to ensure that the results are predictable. Only then you know that your code works at all times.  

You can use `Mock` to eliminate uncertainty from your code during testing. In this case, you can mock `datetime` and set the `.return_value` for `.today()` to a day that you choose:

```python
# mocking_datetime.py
import datetime
from unittest.mock import Mock

# Save a couple of test days
tuesday = datetime.datetime(year=2019, month=1, day=1)
saturday = datetime.datetime(year=2019, month=1, day=5)

# Mock datetime to control today's date
datetime = Mock()


def is_weekday():
    today = datetime.datetime.today()
    # .weekday() returns an integer: 0 is Monday, 6 is Sunday
    return 0 <= today.weekday() < 5


# Set .today() to return Tuesday
datetime.datetime.today.return_value = tuesday
# Test Tuesday is a weekday
assert is_weekday()

# Mock .today() to return Saturday
datetime.datetime.today.return_value = saturday
# Test Saturday is not a weekday
assert not is_weekday()
```

- The first mention of datetime here is the Mock object.
- The second mention of datetime (i.e. datetime.datetime) is a fake attribute created dynamically.
- The today (datetime.datetime.today) is another fake attribute which we  make into a fake function by specifying its return value (datetime.datetime.today.return_value) to necessarily be tuesday

In the example, `.today()` is a mocked method. You’ve removed the uncertainty by assigning a specific day to the mock’s `.return_value`. That way, when you call `.today()`, it returns the `datetime` that value you specified (in our case, the `tuesday` and then `saturday` variables).

With the first `assert`, you ensure tuesday is a weekday. With the second `assert`, you verify that saturday is not a weekday. Currently, it doesn’t matter what day (in real life) you run your tests on because you’ve mocked `datetime` and have control over the object’s behavior.

**Now, you test your application's logic without worrying about the changing dynamics of the dependencies you call.**

The `MagicMock` class is just like `Mock` but equipped with magic methods such as `__len__`, `__str__`, etc. It could be useful when testing string representations, length functions, comparisons of your objects.

### Patch

Now that we understand what we can do with the `Mock` and `MagicMock` classes, let's move on to the most important part of mocking and how it applies to tests.

This part is adopted from a [blog post](https://alpopkes.com/posts/python/mocking/) by Anna-Lenna Popkes.

The `patch()` function looks up an object in a given module and replaces it with another object. By default, the object is replaced with a new `MagicMock`. When you want to use `patch` you have to use the syntax `patch(‘package.module.target’)`. Consider the following files: 

```python
# database_ops.py
import time


def filter_db_by() -> list:
    # Simulate an expensive database operation 
    time.sleep(20)
    data = [
      { "name": "apples", "price": 10.34 },
      { "name": "oranges", "price": 55.55 },
      { "name": "grapes", "price": 6.1 },
    ]
    return data
```

The function here is basically doing a connection to a database and then maybe filtering - something that takes a long time, and at the end returns some data in a dictionary in list form. For this example, it will serve as the dependency function similar as `requests.get()` and `datetime.datetime.today()` did in the previous examples.

```python
# using_database_ops.py
from database_ops import filter_db_by


def sum_price_products() -> int:
    # Get data
    some_data = filter_db_by()
    
    # Perform computation
    prices = [product["price"] for product in some_data]
    return sum(prices)
```

In our tests, we want to test the `sum_price_products()` function above.

```python
# test_using_database_ops.py
from unittest.mock import patch
from using_database_ops import sum_price_products


@patch('using_database_ops.filter_db_by')
def test_sum_price_products(mock_write):
   mock_write.return_value = [
      { "name": "stuff", "price": 12.45 },
      { "name": "more_stuff", "price": 16.6 },
    ]
   result = sum_price_products()
   assert result == 12.45 + 16.6
```

Run this test with and without the `@patch` to compare that the mocked version does not take additional 20 seconds!

What is happening when using patching like this? In simple terms, the call to `filter_db_by()` is replaced with a call to `MagicMock()`:

```python
def sum_price_products() -> int:
    # Get data
    some_data = MagicMock()
    
    # Perform computation
    prices = [product["price"] for product in some_data]
    return sum(prices)
```

And so, the `mock_write.return_value` part in `test_sum_price_products()` fakes the connection and assumes that some data was retrieved - makes developing tests much quicker! No need to wait 20 seconds (try without mocking!).

We have used the patch as a decorator on our test function so far. We can also use it as a context manager:

```python
# test_using_database_ops.py
from unittest.mock import patch
from using_database_ops import sum_price_products


def test_foo():
    with patch('using_database_ops.filter_db_by', return_value=[
      { "name": "stuff", "price": 12.45 },
      { "name": "more_stuff", "price": 16.6 },
    ]):
        result = sum_price_products()
        assert result == 12.45 + 16.6

    # Note! When calling sum_price_products here, filter_db_by 
    # won't be mocked and will take a long time again
    result2 = sum_price_products() 
```

## Auto-speccing

For ensuring that your tests use the mocked objects in the same way as if they were the real thing, you can use auto-speccing. Auto-speccing creates mock objects that have the same attributes and methods as the objects they are replacing, and any functions and methods (including constructors) have the same call signature as the real object.

This ensures that your mocks will fail in the same way as your production code if they are used incorrectly:

```python
# calculator.py

class Calculator:
    def add(self, x, y):
        return x + y
```

Now, we try to test a method that does not exist in the above class:

```python
# test_calculator.py
from unittest.mock import patch


def test_calculator():
    with patch("calculator.Calculator") as calculator:
        # Instantiate mocked Calculator class
        calc = calculator()
        # multiply does not exist in Calculator
        calc.multiply.return_value = 8
        assert calc.multiply(3, 5) == 8
```

This test passes, even though it does not make sense! Our original class does not even have a `multiply()` method, so it's incorrect to try to test for something that does not exist and will clearly fail staging tests which do not use mocks. We can easily fix it:

```python
# test_calculator.py
from unittest.mock import patch


def test_calculator():
    with patch("calculator.Calculator", autospec=True) as calculator:
        # Instantiate mocked Calculator class
        calc = calculator()
        # multiply does not exist in Calculator
        calc.multiply.return_value = 8
        assert calc.multiply(3, 5) == 8
```

Now this test correctly fails because it does not allow us to test for something that does not exist.

## Don't run mocks in production

We want to re-iterate again that **mocking is specifically used for development and testing purposes, not for production deployment**.

If an external dependency changes its interface, your Python mock objects will become invalid. If this happens (and the interface change is a breaking one), your tests will pass because your mock objects have masked the change, but your production code will fail. You have to keep this in mind and adjust your tests (and mocks) accordingly.

**Mocks in Production are unnecessary and Potentially Risky.** In production, your code needs to interact with real external components like databases and APIs. Using mocks in production would prevent these interactions, causing your code to malfunction. Additionally, mocks might have unintended side effects that wouldn't be caught during testing with mocks.

## Exercises

### Mocking Class Methods

In this exercise, we will practice mocking classes. Consider the code:

```python
class OrderProcessor:
    def __init__(self):
      self._processed_orders = []
  
    def get_processed_orders(self) -> list:
        return self._processed_orders
        
    def process_order(self, item_name: str, quantity: int, unit_price: float) -> float:
        self._processed_orders.append(item_name)
        total_price = quantity * unit_price
        return total_price
```

1. Write a test which tests the `process_order` function. Now, mock the function to return a fixed value such as 50.0.
2. Write a test which tests the same thing as above but mock the whole class instead. Use `autospec=True`.
3. Write a test that verifies `get_processed_orders` returns the names of the orders it processed. Mock this function to return a fixed value.
4. Write a test which tests the `get_processed_orders` again but mock the whole class instead. Use `autospec=True`.

### Mocking lidar readings

Imagine you're developing a robot that uses a Lidar sensor to navigate its environment. You have a function `get_obstacle_data` that communicates with the Lidar sensor and retrieves distance readings to nearby obstacles. However, you don't have a physical robot or Lidar sensor for testing purposes.

Your goal is to write a unit test using mocks to simulate Lidar sensor readings and test the robot's ability to interpret the data. Consider the following starting code:

```python
# lidar_readings.py

def get_lidar_readings() -> list:
    """Placeholder function. To be mocked in tests
    
    Expected return format: [(1,2), (4,5), ...]
    """
    pass
```

```python
# parse_lidar_readings.py
from lidar_readings import get_lidar_readings


def get_obstacle_data():
    """Refer to previous example docstring"""
    readings = get_lidar_readings()
    if readings is not None:
        angles, distances = parse_lidar_data(readings)
        return {'angles': angles, 'distances': distances}
    else:
        return None


def parse_lidar_data(data) -> tuple:
    angles = [d[0] for d in data]
    distances = [d[1] for d in data]
    return angles, distances
```

Steps:
1. Look at the `get_obstacle_data` function implementation. What could be tested here? Write a unit test for `get_obstacle_data`.
2. Try to run your tests. It should fail because `get_lidar_readings` is not implemented. 
3. Patch the internal `get_lidar_readings` call in the file `parse_lidar_readings`.
4. Configure the mock object to return a list of simulated distance readings to obstacles at different angles (e.g., `[(11, 100), (12, 50), (123, 150)]`).
5. Call the `get_obstacle_data` function.
6. Verify that the mock `get_lidar_readings` function was called.
7. Verify that the distances and angles were parsed correctly (look at the implementation of `parse_lidar_data`.
8. Write a new test in which the mock object for `get_lidar_readings` returns `None`.

### Rewrite integration tests with mocking

In the previous lesson, we learned about integration testing. Rewrite the exercises from that lesson using mocks. In the previous lesson we used many instantiations of classes. For this exercise, treat the instantiations as expensive operations and mock those classes and/or their methods instead. Do so similarly as in the `Calculator` example and use `autospec=True`.

### Mocked File Input/Output

You have a function `write_log_message` that writes a message to a log file. The goal is to write a unit test using a mock to verify the function writes the correct message to the log file.

Steps:
- Define a function `write_log_message` that takes a message as input and writes it to a file named "log.txt".
- Write a unit test for `write_log_message` using `unittest.mock`. 
- In your test, create a mock object using `MagicMock` to represent the `open` function. 
- Patch the built-in `open` function with your mock. 
- Call the `write_log_message` function with a test message.
- Verify that the mock open function was called with the correct arguments (filename "log.txt" and write mode "w"). You can do this with `assert_called_with`, check the documentation [here](https://docs.python.org/3.9//library/unittest.mock.html#unittest.mock.Mock.assert_called_with). 
- Verify that the mock object's `write` method was called with the test message.
- Bonus: Modify the test to simulate an error scenario where opening the file fails. Use `assertRaises` (or the pytest equivalent) to ensure the function raises the appropriate exception.

### Mocking a MongoDB database

Pre-requisites: `pymongo` and working with simple databases. 

- Create a simple MongoDB database and write the four usual CRUD (Create, Read, Update, Delete) functions. 
- Write tests for these CRUD operations. As you will see, you will have to connect to the database in a fixture (or something similar) to test these database operations.
- Duplicate your test file and keep the original as integration tests. 
- Update the other file to create tests to mock the database connection.

