## What are unit and integration tests?

> [Integration] tests should help you build an application with the right
functionality, and guarantee you never accidentally break it. Unit
tests should help you to write code that’s clean and bug free.

-- Test-Driven development with Python by Harry J.W. Percival, 2017

So far, you’ve been learning mainly about unit testing. An example of unit testing is testing a single function or class. It is great way to build predictable and stable code. But at the end of the day, your _application_ needs to work when it starts!

Integration tests focus on verifying how different parts of your system work together. They ensure that these components interact seamlessly and achieve the desired functionality as a whole. Integration testing might require acting like a consumer or user of the application by:
- Calling an HTTP REST API
- Calling a Python API
- Calling a web service
- Running a command line

**The basic distinction is that integration tests test the application from the outside, from the point of view of the user. Unit tests test the application from the inside, from the point of view of the programmer.**

![image](https://cdn.hashnode.com/res/hashnode/image/upload/v1657999156536/Ytz8OmTLg.png)

![image](https://cdn.hashnode.com/res/hashnode/image/upload/v1657999375702/MmE6T5xpB.png)
_Images taken from [here](https://www.ondiek-elijah.me/blog/integration-testing-with-pytest)_

Imagine you have an e-commerce application with separate modules for handling user authentication, product information, and shopping cart functionality. Unit tests would verify each module's individual behavior (e.g., user login, product data retrieval, adding items to the cart). However, integration tests would check how these modules interact when a user logs in, browses products, and adds them to their cart.

_Integration tests are sometimes called functionality tests, system tests, end-to-end tests, but in this lesson we will treat them as the same._

The main differences between unit and integration tests summarized:

|                                      Unit Testing                                     |                                                   Integration Testing                                                    |
|:-------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------------:|
| Unit tests mock interactions with external dependencies (database, IO, etc.)          |                                       Integration tests use the real dependencies                                        |
| Developers write unit tests.                                                          |                     Testers or other Quality Assurance professionals usually write integration tests                     |
| Unit tests provide precise feedback                                                   |                                     Integration tests provide less precise feedback                                      |
| It tests a unit without the need for other units to be complete                       |                                               The units must be completed.                                               |
| Developers run unit tests on their machines frequently.                               |                    Developers run integration tests on their machines less frequently, or not at all.                    |
| The CI server runs the unit test suite at each commit to the main branch or check-in. | The CI server might run integration tests less often, as they need a more involving setup process and are slower to run. |
| Unit tests are easier to write                                                        |                                          Integration tests are harder to write.                                          |
| Unit tests can be run in any order, or even simultaneously.                           |                    Integration tests usually required a strict order and can’t be run simultaneously.                    |

### Real-world analogy of unit vs integration testing

Think of how you might test the lights on a car. You would turn on the lights (known as the test step) and go outside the car or ask a friend to check that the lights are on (known as the test assertion). Testing multiple components is known as integration testing.

Think of all the things that need to work correctly in order for a simple task to give the right result. These components are like the parts to your application, all of those classes, functions, and modules you’ve written.

A major challenge with integration testing is when an integration test doesn’t give the right result. It’s very hard to diagnose the issue without being able to isolate which part of the system is failing. If the lights didn’t turn on, then maybe the bulbs are broken. Is the battery dead? What about the alternator? Is the car’s computer failing?

If you have a fancy modern car, it will tell you when your light bulbs have gone. It does this using a form of unit test.

A unit test is a smaller test, one that checks that a single component operates in the right way. A unit test helps you to isolate what is broken in your application and fix it faster.

### Integration tests with pytest

Consider the following simple user verification application:

```python
# user_verification_app.py
import uuid
import sys


class UserVerificationApp:
    def __init__(self):
        # Dictionary to store users and their verification status
        self.users = {}
        # Dictionary to store tokens associated with verified users
        self.tokens = {}  

    def _register_user(self, username: str, password: str) -> bool:
        """Register a user by putting their details in the user dictionary."""
        if username in self.users:
            return False

        self.users[username] = {'password': password, 'verified': False}
        return True

    def _verify_user(self, username: str, password: str) -> bool:
        """Verify a user by updating their verified status in the user dictionary."""
        if username in self.users and self.users[username]['password'] == password:
            self.users[username]['verified'] = True
            return True
        return False

    def _generate_token(self, username: str) -> str | None:
        """Generate a random token if the user is verified"""
        if username in self.users and self.users[username]['verified']:
            token = str(uuid.uuid4())  # Generate a unique token
            self.tokens[token] = username
            return token
        return None

    def start_app(self) -> None:
        """Start the user verification application."""
        while True:
            print("""What would you like to do?
            1. Register a new user
            2. Verify a user
            3. Get a token
            4. Exit
            """)
            choice = input("Please enter a number:\n").strip()
            if choice == "1" or choice == "1.":
                username = input("Please enter the new user's username: ")
                password = input("Please enter the new user's password: ")
                if self._register_user(username, password):
                    print(f"New user {username} was registered successfully!")
                else:
                    print(f"User {username} already exists!")
            elif choice == "2" or choice == "2.":
                username = input("Please enter a username to verify: ")
                password = input("Please enter a password to verify: ")
                if self._verify_user(username, password):
                    print(f"User {username} was verified successfully!")
                else:
                    print(f"User {username} was not verified - wrong username or "
                          f"password!")
            elif choice == "3" or choice == "3.":
                username = input("Please enter a username to generate the token for: ")
                token = self._generate_token(username)
                if token is None:
                    print(f"User {username} is not verified.")
                else:
                    print(f"Token for user {username} is: {token}")
            elif choice == "4" or choice == "4.":
                print("Exitting...")
                sys.exit(1)


if __name__ == "__main__":
    app = UserVerificationApp()
    app.start_app()
```

Go ahead and try running this app. Take note of how you work with it - what could you test here?

Integration tests in practice take on the Test-Driven Development approach - we write tests without knowing what the implementation is. Our purpose with integration tests is to test interacting with the application. This is why we recommend to first write a _User Story_:

```python
# test_token_access.py
from user_verification_app import UserVerificationApp


def test_verified_user_gets_token():
    # Initialize the application

    # The customer has the following username and password

    # The customer inputs valid username and password to register new user

    # The user verifies the newly created user

    # The user generates a token for the newly created and verified user


def test_unverified_user_does_not_get_token():
    # Initialize the application

    # The customer inputs valid username and password to register new user

    # The customer inputs valid username and password to register new user

    # (The customer forgets to verify their newly created user)

    # The customer tries to generate a token for the newly created and verified user
    # and fails
```

Now that we have some user stories - scenarios how some users may interact with the app - written, let's fill in the missing gaps with code to complete our integration tests.

```python
# test_token_access.py
from user_verification_app import UserVerificationApp


def test_verified_user_gets_token():
    # Initialize the application
    app = UserVerificationApp()

    # The customer has the following username and password
    username = "alice"
    password = "pass123"

    # The customer inputs valid username and password to register new user
    app._register_user(username, password)

    # The user verifies the newly created user
    app._verify_user(username, password)

    # The user generates a token for the newly created and verified user
    token = app._generate_token(username)
    assert token is not None


def test_unverified_user_does_not_get_token():
    # Initialize the application
    app = UserVerificationApp()

    # The customer inputs valid username and password to register new user
    username = "alice"
    password = "pass123"

    # The customer inputs valid username and password to register new user
    app._register_user(username, password)

    # (The customer forgets to verify their newly created user)

    # The customer tries to generate a token for the newly created and verified user
    # and fails
    token = app._generate_token(username)
    assert token is None
```

As you can see, each integration test can be written in the same way as a unit test, following the Input, Execute, and Assert pattern. We call many functions here and use their outputs. This is the whole point of an integration test - to test how different parts of the project interact and verify that they work correctly. 

In contrast, the unit tests for this program would look like this:

```python
# test_register_user.py
from user_verification_app import UserVerificationApp


def test_register_user_correct_length():
    app = UserVerificationApp()
    username = "alice"
    password = "pass123"

    # No users when app is new
    assert len(app._users) == 0

    app._register_user(username, password)

    # Exactly one user after registering one
    assert len(app._users) == 1


def test_register_user_correctly_registered():
    app = UserVerificationApp()

    username = "alice"
    password = "pass123"

    app._register_user(username, password)

    # User exists
    assert username in app._users
    # Password correctly added
    assert app._users[username]["password"] == password
```

## Structure of unit and integration tests

In our case we only needed to create a class every time to test it. However, integration tests usually require more fixtures to be in place, like a database, a network socket, or a configuration file.

This is why it’s good practice to separate your unit tests and your integration tests. The creation of fixtures required for an integration like a test database and the test cases themselves often take a lot longer to execute than unit tests, so you may only want to run integration tests before you push to production instead of once on every commit.

A simple way to separate unit and integration tests is simply to put them in different folders, separated by the functionality they test:

```
user_verification_app_project/
│
├── user_verification_app/
│   ├── __init__.py
│   └── user_verification_app.py
│
└── tests/
    |
    ├── unit/
    |   ├── __init__.py
    |   └── test_register_user.py
    |
    └── integration/
        ├── __init__.py
        └── test_token_access.py
```


## TDD for integration tests

As we demonstrated, both unit tests and integration tests are important to ensure our applications work correctly. Harry J. Percival outlines the ideal workflow for writing tests:  

> The TDD approach I’m following wants our application to be covered by both types of test. Our workflow will look a bit like this:
> 1. We start by writing a functional test, describing the new functionality from the user’s point of view.
> 2. Once we have a functional test that fails, we start to think about how to write code that can get it to pass (or at least to get past its current failure). We now use one or more unit tests to define how we want our code to behave—the idea is that each line of production code we write should be tested by (at least) one of our unit tests.
> 3. Once we have a failing unit test, we write the smallest amount of application code we can, just enough to get the unit test to pass. We may iterate between steps 2  and 3 a few times, until we think the functional test will get a little further.
> 4. Now we can rerun our functional tests and see if they pass, or get a little further. That may prompt us to write some new unit tests, and some new code, and so on.

-- Test-Driven development with Python by Harry J.W. Percival, 2017

This is a different and somewhat arduous procedure, however, one that entails higher quality, more correct, and safer code.

## Exercises

1. Let us continue implementing integration tests  for `UserVerificationApp` we used in the text. Write step-by-step user stories for the following scenarios:
- The user of the program tries to verify a user that does not exist. They fail. Then registers a new user and tries to verify and succeeds.
- The user of the program registers a user, verifies them, and tries to generate a token for a user that does not exist and fails, then tries again with the correct details and succeeds.
- The user of the program registers three users, verifies only the first one, tries to generate a token for the second one and fails, tries to generate a token for the first one and succeeds, then verifies the second user, tries to generate a token for the second one again and succeeds.

2. Recall `OrderCalculator` from the lesson on TDD. Think of 5 user stories and implement integration tests for it.

3. Recall the `POSSystem` from the lesson exercises on unittests. Think of 5-10 user stories and implement integration tests for it.

4. If you haven't done already, implement one of the mini-projects like the hangman game or the bank simulation project. Think of 5-10 user stories and implement integration tests for it.

5. Pre-requisite knowledge: JSON data structure, `fastapi` library or any other API creation library. Create a simple API that works as a simple calculator service. The user of this API could POST math calculation requests in the form of
```json
{
  "operation": "ADD",
  "num1": 5,
  "num2": 3
}
```
and the service would reply with a calculated result. The service would also keep a history of all successful calculations which the user could retrieve with a GET request. 

Write 5 user stories for this simple service and implement integration tests for it.

6. Pre-requisite knowledge: database libraries like `sqlalchemy` or `pymongo`. Implement a simple database and methods for handling Student information (name, surname, student id, year of birth, nationality, faculty) with the usual CRUD (create, read, update, delete) operations. 

Write 10 user stores for this simple database and its CRUD operations and implement integration tests for it.