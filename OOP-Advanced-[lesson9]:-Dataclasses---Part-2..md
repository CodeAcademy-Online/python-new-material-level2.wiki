## Dataclasses (Continue)

### Default values, `field`
 One of the useful features of dataclasses is the ability to define default values for attributes and fields.

Here is an example of defining default values for fields in a `dataclass`:

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int = 18
    gender: str = 'male'

p1 = Person('John')
print(p1)  # Person(name='John', age=18, gender='male')

p2 = Person('Jane', 25, 'female')
print(p2)  # Person(name='Jane', age=25, gender='female')

```
In the above code, we defined a `Person` dataclass with three fields: `name`, `age`, and `gender`. The `age` and `gender` fields have default values of `18` and `male`, respectively. When we create a new instance of the `Person` class, we can provide values for the `name`, `age`, and `gender` fields. If we don't provide a value for age and gender, their default values will be used.

We can also specify **default values for fields using factory functions**. Here's an example:

```python
from dataclasses import dataclass, field

def get_default_age():
    return 18

@dataclass
class Person:
    name: str
    age: int = field(default_factory=get_default_age)
    gender: str = 'male'

p1 = Person('John')
print(p1)  # Person(name='John', age=18, gender='male')

p2 = Person('Jane', gender='female')
print(p2)  # Person(name='Jane', age=18, gender='female')

```
In this example, we define a `get_default_age()` function that returns the default `age` value of `18`. We use the `field()` function to specify the `default value` for the `age` **field**, passing in the `get_default_age()` function as the `default_factory` argument. When we create a new instance of the `Person` class, the `age` field will be initialized with the value returned by the `get_default_age()` function.

### Immutability

In Python, `dataclasses` are mutable **by default**, meaning that their attributes can be modified after the object is created. However, there may be cases where we want to create _immutable dataclasses_, which cannot be modified after they are created. Immutable dataclasses **can be useful in scenarios where we want to ensure that the state of an object cannot change**, such as when creating hashable objects or when working with concurrency. 

To create an immutable dataclass in Python, we can use the `frozen` parameter of the dataclass decorator. Here is an example:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Person:
    name: str
    age: int

```
In the above code, we define a `Person` dataclass with two fields: `name` and `age`. We set the `frozen` parameter of the dataclass decorator to `True`, which makes the `dataclass immutable`. Once a `Person` object is created,** its attributes cannot be modified**.

Here is an example of creating an immutable `Person` object:

```python
p = Person(name='John', age=30)
print(p)  # Person(name='John', age=30)

p.age = 40  # raises an AttributeError: can't set attribute

```
In the above code, we create a new `Person` object with a name of `John` and an age of `30`. When we try to modify the age attribute of the object, we get an `AttributeError` because the object is **immutable**.

It's worth noting that creating immutable dataclasses using the frozen parameter** has some limitations**. For example, if the dataclass contains mutable objects (such as lists or dictionaries), those objects can still be modified. In these cases, it's up to the developer to ensure that the dataclass is truly immutable.

### Inheritance

In Python, dataclasses can be used as base classes for other dataclasses, allowing us to inherit attributes and functionality. Dataclass inheritance works similarly to regular class inheritance in Python, with some additional considerations for dataclass fields.

Here is an example of using dataclass inheritance:

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int

@dataclass
class Employee(Person):
    id: str
    department: str

```
In the above code, we define a `Person` dataclass with two fields: name and age. We then define an Employee dataclass that inherits from Person and adds two additional fields: id and department. When we create an instance of the Employee class, it will have all four fields (name, age, id, and department).

Here is an example of creating an instance of the Employee class:

```python
e = Employee(name='John', age=30, id='1234', department='Sales')
print(e)  # Employee(name='John', age=30, id='1234', department='Sales')

```
In the above code, we create a new Employee object with a name of 'John', an age of 30, an id of '1234', and a department of 'Sales'.

It's worth noting that when inheriting from a dataclass, any fields defined in the parent class will be inherited by the child class. However, if the child class redefines a field with the same name as a field in the parent class, the child class's definition will take precedence. Additionally, fields with the same name in both the parent and child classes must have the same type and default value.


## Exercises: 

* Task Nr.1:
 
  Create a program to manage a virtual animal shelter. The program should use `dataclasses` with type hints and default values to represent animals and 
  offer functionalities for adding, removing, adopting, and searching for animals.

  Components:

   `Animal` dataclass:

   - `id` (int, required): Unique identifier for the animal.
   - `name` (str, required): Name of the animal.
   - `species` (str, required): Species of the animal (e.g., "Dog", "Cat", "Rabbit").
   - `breed` (str, optional, default=None): Breed of the animal (if applicable).
   - `age` (int, optional, default=None): Age of the animal (in years).
   - `available` (bool, optional, default=True): Indicates if the animal is available for adoption.


   `Shelter` class:
   - Holds a list of `Animal` objects.
   
   Provides methods for:
   - `add_animal` (self, animal: Animal): Adds a new Animal to the shelter.
   - `remove_animal` (self, animal_id: int): Removes an animal by its ID from the shelter (raises an exception if not found).
   - `adopt_animal` (self, animal_id: int): Marks an animal as adopted and removes it from the available list (raises an exception if not found or 
     unavailable).
   - `get_available_animals` (self) -> list[Animal]: Returns a list of all currently available animals for adoption.
   - `search_animals` (self, query: str) -> list[Animal]: Returns a list of animals that match the search query in their name, species, or breed (case- 
      insensitive).

   Implement functionality to add additional attributes to `Animal` with default values, such as description (empty string), special needs (empty 
   string), or adoption fee (0).
   Create a separate class for adopting a pet, potentially tracking adopter information and the adoption date.

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr1) 


* Task Nr.2:

  Create a program to manage a train network. The program should use dataclasses with frozen=True to represent trains, stations, and routes. It should 
  offer functionalities for adding, removing, and searching for these elements.

  Components:

  `Train` dataclass (frozen=True):

  - `id` (int, required): Unique identifier for the train.
  - `name` (str, required): Name or model of the train.
  - `capacity` (int, required): Passenger capacity of the train.
  
  `Station` dataclass (frozen=True):

   - `id` (int, required): Unique identifier for the station.
   - `name` (str, required): Name of the station.
   - `city` (str, required): City where the station is located.
   
  `Route` dataclass (frozen=True):

   - `id` (int, required): Unique identifier for the route.
   - `origin` (`Station` object, required): Origin station of the route.
   - destination (`Station` object, required): Destination station of the route.
   - `travel_time` (int, required): Travel time between origin and destination (in minutes).

  `Network` class:
   Holds lists of `Train`, `Station`, and `Route` objects.

   Provides methods for:
    - `add_train` -  Adds a new Train to the network.
    - `remove_train` - Removes a train by its ID (raises an exception if not found).
    - `add_station` - Adds a new Station to the network.
    - `remove_station` - Removes a station by its ID (raises an exception if not found).
    - `add_route` -  Adds a new Route to the network.
    - `remove_route` -  Removes a route by its ID (raises an exception if not found).
    - `get_trains` - Returns a list of all trains in the network.
    - `get_stations` - Returns a list of all stations in the network.
    -`get_routes` - Returns a list of all routes in the network.
    -  `search_trains`(self, query: str) -> list[Train]: Returns a list of trains that match the search query in their name (case-insensitive).
    - `search_stations`- Returns a list of stations that match the search query in their name or city (case- insensitive).
    - `search_routes`- Returns a list of routes that match the origin or destination search queries (case-insensitive).

   Implement error handling and validation for user input (e.g., ensuring capacity is positive).
   Allow adding more attributes to `Train`, `Station`, and `Route` (e.g., train type, platform number at a station).
   Design a user interface (CLI) to interact with the train network and manage its elements.

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr2) 

* Task Nr.3:
  Your task is to create a Python program that simulates a farm with different types of animals. Follow the instructions below to complete the program:
   
   Create a class called `Animal`. This class should have two attributes:
   - `species` (default: "Unknown")
   - `sound` (default: "Unknown")

   Create a class called `Farm`. This class should have the following methods and attributes:
   - `animals`: A list to store `Animal` objects.
   - `add_animal`: A method to add an `Animal` object to the farm.
   - `count_species()`: A method that returns a dictionary containing the count of each species of animals on the farm.
   - create_farm(): A class method that takes a list of `Animal` objects and returns a new `Farm` instance initialized with these animals.

   Implement the `Horse` class inheriting from the `Animal` class with the specified default values.
   Modify the `Farm` class to allow initialization with a list of animals.
   Implement the `count_species() method in the `Farm` class as described.
   Implement the create_farm() class method in the `Farm` class as described.
   Test your solution by creating a farm with several animals of different species and print out the count 

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr3) 




## 🌐  Extra reading (or watching 📺 ):

* [Full OOP course - Youtube](https://www.youtube.com/watch?v=Ej_02ICOIgs)
* [Corey Schafer: Python class and static methods](https://www.youtube.com/watch?v=rq8cL2XMM5M&t)
* [RealPhyton](https://realpython.com/instance-class-and-static-methods-demystified/)
***