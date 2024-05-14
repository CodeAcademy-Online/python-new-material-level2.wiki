## Įvadas

Objektiniame programavime kiekvienas klasės atributas gali turėti tris pagrindinius metodus:

* Metodas `getter`, skirtas jo vertei gauti.
* `Setter` metodą jo reikšmei nustatyti.
* Metodas `deleter`, skirtas jam ištrinti.

Pythone savybės yra būdas kontroliuoti prieigą prie klasės atributų. Dekoratorius `@property` gali būti naudojamas apibrėžti metodui `getter`, kuris gauna atributo vertę, o dekoratorius `@propertyname.setter` gali būti naudojamas apibrėžti metodui setter, kuris nustato atributo vertę. Tai leidžia geriau kontroliuoti atributų elgseną, kartu išlaikant paprastą, lengvai naudojamą sąsają klasės naudotojui.

Štai pavyzdys, kaip naudoti dekoratorių @property, kad apibrėžtumėte getter metodą:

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
Šiame pavyzdyje apibrėšime klasę `Rectangle` su dviem atributais - `width` ir `height`. Tada naudojame dekoratorių `@property`, kad apibrėžtume geter metodą area, kuris apskaičiuoja stačiakampio plotą padaugindamas atributus `platumas` ir `aukštis`. Tada galime naudoti `r.area`, kad gautume stačiakampio plotą, neskambindami atskiru metodu.

### Kaip naudoti savybių dekoratorių (property decorator)?

Įgyvendinkime `Student` klasę taip:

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
Kaip matyti iš pirmiau pateikto kodo, panaudoję dekoratorių `@property`, galime tiesiogiai nustatyti reikšmę ir užtikrinti jos galiojimą. **Property dekoratorius** yra labai naudingas ir plačiai naudojamas mechanizmas Python klasėse. Jis padeda mums tiesiogiai kviesti `getter`, `setter` ir `deleter` metodus pagal atributą.

Dažniausiai pasitaikantis šablonas, kaip naudoti savybės dekoratorių, yra toks:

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

Pastaba: **Getter, setter ir deleter metodų pavadinimai turi būti vienodi. Geriausia naudoti atributo vardą**.

Štai dar vienas pavyzdys : 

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

 - `Person` klasė turi du atributus: Asmuo turi du atributus: `_vardas` ir `_vaikas`, kurie nustatomi `__init__` metodu.
 - `Vardas` ir `Vaikas` metoduose `setter` yra tipo patikros ir papildomas patvirtinimas.
 - Metodai `deleter`, skirti `name` ir `age`, spausdina pranešimą ir nustato atributų reikšmę `None`.
 - Šis metodas užtikrina, kad savybės būtų pasiekiamos ir keičiamos kontroliuojamu būdu, laikantis nurodytų tipų ir patvirtinimo taisyklių.

#### Apibrėžkite tik skaitymui skirtą atributą

Kaip žinome, yra trys metodai (`getter`, `setter` ir `deleter`), kuriuos galime apibrėžti naudodami savybės dekoratorių. Jei vienas iš šių trijų metodų nėra apibrėžtas, **to metodo negalime naudoti**. Todėl galime sumaniai naudoti savybės dekoratorių _apibrėžti tik skaitymui skirtą atributą_. 
Pavyzdžiui:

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
Kaip parodyta pirmiau pateiktame pavyzdyje, neapibrėžiame `score` metodo `setter` , todėl `score` **negali būti nustatytas.** Kitaip tariant, tai yra `tik skaitymui skirtas` atributas. **Tai svarbus savybės dekoratoriaus** naudojimo scenarijus.

## Pratimai: 

* Užduotis Nr.1:  
  Parašykite `Temperatūros klasę`, kuri turi `celcijaus` ir `fahrenheito` savybes. Savybė `celsius` saugo temperatūrą `Celsijaus` laipsniais, o 
  savybė fahrenheit saugo temperatūrą `Fahrenheit`. Savybė `fahrenheit` turėtų būti apskaičiuota savybė, kuri konvertuoja `Celsius` temperatūrą. 
  į `Fahrenheito` temperatūrą.

  [Atsakymas](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-1-5) 

* Užduotis Nr.2 :
  Parašykite `Vartotojo` klasę, turinčią savybę `paslaptažodis`. Savybė `password` turėtų būti apskaičiuota savybė, kuri tikrina, ar slaptažodis yra stiprus. 
  slaptažodis yra pakankamas. Slaptažodis `password` laikomas stipriu, jei jį sudaro ne mažiau kaip 8 simboliai, bent viena didžioji raidė, viena mažoji raidė ir viena 
  skaičius.

  [Atsakymas](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-2-4) 

* Užduotis Nr.3 :
  Įgyvendinti `BankAccount` klasę su savybių dekoratoriais
  Sukurkite `BankAccount` klasę, kurioje būtų šios savybės:

   Atributai:

   - `account_number` (`string`): Tik skaitymui skirtas atributas, kurio negalima keisti po inicializacijos.
   - `owner` (`string`): Sąskaitos savininko vardas. Tai turi būti `string` ir negali būti tuščias.
   - `balance` (`float`): Sąskaitos likutis. Jis turi būti `float` ir negali būti neigiamas.
   
   Metodai:

   -`deposit`: Į likutį įskaičiuojama nurodyta suma. Suma turi būti teigiama.
   -`withdraw`: Jei yra pakankamai lėšų, iš likučio išskaičiuojama nurodyta suma. Suma turi būti teigiama ir mažesnė arba lygi 
     dabartiniam likučiui.


   Savybės:

   - savininkas`: `Getter` turi grąžinti savininko vardą ir pavardę. Funkcija `setter` turėtų patvirtinti vardą (ne tuščia eilutė). `deleter` turėtų spausdinti pranešimą 
      ir nustatyti savininko vardą į `Nežinomas`.
   - `balansas`: `Getter` turėtų grąžinti esamą likutį. Funkcija `setter` turėtų patvirtinti likutį (ne neigiamą kintamąjį skaičių). `deleter` turėtų spausdinti 
      pranešimą ir nustatyti balansą į `0,0`.

   [Atsakymas](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-3-4) 
 
## 🌐 Papildomas skaitymas (arba žiūrėjimas 📺 ):

* [Visas OOP kursas - „Youtube“](https://www.youtube.com/watch?v=Ej_02ICOIgs)
* [Real Python](https://realpython.com/python-property/)
***



