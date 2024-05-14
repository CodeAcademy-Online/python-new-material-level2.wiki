## Introduction

In object-oriented programming, each attribute of a class may have three basic methods:

* A `getter` method to get its value.
* A `setter` method to set its value.
* A `deleter` method to delete it.

In Python, properties are a way to control access to class attributes. The `@property` decorator can be used to define a `getter` method, which retrieves the value of an attribute, and the` @propertyname.setter` decorator can be used to define a setter method, which sets the value of an attribute. This allows for more control over the behavior of attributes, while still maintaining a simple, easy-to-use interface for the class user.

Here's an example of how to use the @property decorator to define a getter method:

```python3
class Rectangle:
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    @property
    def area(self) -> float:
        return self.width * self.height

r = Rectangle(3.0, 4.0)
print(r.area)  # output: 12.0

```
In this example, we define a class `Rectangle` with two attributes, `width` and `height`. We then use the `@property` decorator to define a getter method called area, which calculates the area of the rectangle by multiplying the `width` and `height` attributes. We can then use `r.area` to retrieve the area of the rectangle, without having to call a separate method.

### How to Use the Property Decorator?

Let’s implement the `Student` class like this:

```python3
class Student:
    def __init__(self):
        self._score: int = 0

    @property
    def score(self) -> int:
        return self._score

    @score.setter
    def score(self, s: int) -> None:
        if 0 <= s <= 100:
            self._score = s
        else:
            raise ValueError('The score must be between 0 ~ 100!')

    @score.deleter
    def score(self) -> None:
        del self._score

Tom = Student()
Tom.score = 999
# ValueError: The score must be between 0 ~ 100!
```

As the above code shown, after using the `@property` decorator, we can both `set` the value directly and ensure the validity of it. The **property decorator** is a very useful and widely used mechanism in Python classes. It helps us call the `getter`, `setter` and `deleter` methods directly by the attribute.

A common template for using the property decorator is:

```python3
class C(object):

    @property
    def x(self):
        return self._x

    @x.setter
    def x(self, value):
        self._x = value

    @x.deleter
    def x(self):
        del self._x
```

Note: **The names of getter, setter and deleter methods should be the same. The best choice is to use the attribute’s name.**

Here is another example : 

```python
class Person:
    def __init__(self, name: str, age: int) -> None:
        self._name = name
        self._age = age

    @property
    def name(self) -> str:
        """The name property."""
        return self._name

    @name.setter
    def name(self, value: str) -> None:
        if not isinstance(value, str):
            raise ValueError("Name must be a string.")
        self._name = value

    @name.deleter
    def name(self) -> None:
        print(f"Deleting name '{self._name}'")
        self._name = None

    @property
    def age(self) -> int:
        """The age property."""
        return self._age

    @age.setter
    def age(self, value: int) -> None:
        if not isinstance(value, int):
            raise ValueError("Age must be an integer.")
        if value < 0:
            raise ValueError("Age cannot be negative.")
        self._age = value

    @age.deleter
    def age(self) -> None:
        print(f"Deleting age '{self._age}'")
        self._age = None

# Example usage
person = Person("Alice", 30)
print(person.name)  # Output: Alice
print(person.age)   # Output: 30

person.name = "Bob"
person.age = 35
print(person.name)  # Output: Bob
print(person.age)   # Output: 35

# Attempt to delete name and age
del person.name  # Output: Deleting name 'Bob'
del person.age   # Output: Deleting age '35'

# Trying to access deleted attributes will raise an error if they are used.
try:
    print(person.name)  # This will output None since the value has been deleted.
except AttributeError as e:
    print(e)

try:
    print(person.age)  # This will output None since the value has been deleted.
except AttributeError as e:
    print(e)

```

 - The `Person` class has two attributes: `_name` and `_age`, which are set in the `__init__` method.
 - The `setter` methods for `name` and `age` include type checks and additional validation.
 - The `deleter` methods for `name` and `age` print a message and set the attributes to `None`.
 - This approach ensures that the properties are accessed and modified in a controlled manner, adhering to the specified types and validation rules.

### Define a `read-only` attribute

As we known, there are three methods (`getter`, `setter` and `deleter`) we can define by the property decorator. If one of the three methods is not defined, **we cannot use this method**. Therefore, we can skillfully use the property decorator _to define a read-only attribute_. For example:

```python3
class Student:
    def __init__(self):
        self._score = 0

    @property
    def score(self):
        return self._score

    @score.deleter
    def score(self):
        del self._score



Tom= Student()
Tom.score = 99
# AttributeError: can't set attribute
```

As the above example shown, we don’t define the `setter` method of `score` , so `score` **can’t be set.** In other words, it’s a `read-only` attribute. **This is an important usage scenario of the property decorator**.

## Exercises: 

* Task Nr.1:  
  Write a `Temperature class` that has a `celsius` property and a `fahrenheit` property. The `celsius` property stores the temperature in `Celsius`, and 
  the fahrenheit property stores the temperature in `Fahrenheit`. The `fahrenheit` property should be a computed property that converts the `Celsius` 
  temperature to `Fahrenheit`.

  [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-1-5) 


* Task Nr.2 :
  Write a `User` class that has a `password` property. The `password` property should be a computed property that checks whether the password is strong 
  enough. A `password` is considered strong if it has at least 8 characters, contains at least one uppercase letter, one lowercase letter, and one 
  number.

  [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-2-4) 

* Task Nr.3 :
  Implement a `BankAccount` Class with Property Decorators
  Create a `BankAccount` class that includes the following features:

   Attributes:

   - `account_number` (`string`): A read-only attribute that cannot be changed after initialization.
   - `owner` (`string`): The name of the account owner. It must be a `string` and cannot be empty.
   - `balance` (`float`): The balance of the account. It must be a `float` and cannot be negative.
   
   Methods:

   -`deposit`: Adds the specified amount to the balance. The amount must be positive.
   -`withdraw`: Deducts the specified amount from the balance if sufficient funds are available. The amount must be positive and less than or equal to 
     the current balance.


   Properties:

   - `owner`: The `getter` should return the owner's name. The `setter` should validate the name (non-empty string). The `deleter` should print a message 
      and set the owner's name to `Unknown`.
   - `balance`: The `getter` should return the current balance. The `setter` should validate the balance (non-negative float). The `deleter` should print 
      a message and set the balance to `0.0`.

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-3-4) 
 
## 🌐  Extra reading (or watching 📺 ):

* [Full OOP course - Youtube](https://www.youtube.com/watch?v=Ej_02ICOIgs)
* [Real Python](https://realpython.com/python-property/)
***