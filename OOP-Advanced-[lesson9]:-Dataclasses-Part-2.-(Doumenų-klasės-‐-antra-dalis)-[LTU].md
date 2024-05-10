## Duomenų klasės (Tęsinys)

### Numatytosios reikšmės, `field`

Viena iš naudingų duomenų klasių savybių yra galimybė apibrėžti numatytuosius atributų ir laukų reikšmes.
Pateikiame pavyzdį, kaip apibrėžti numatytąsias laukų reikšmes doumenų klasėje:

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
Pirmiau pateiktame kode apibrėžėme `Person` duomenų klasę su trimis laukais: `name`, `age` ir `gender`. Laukų `age` ir `gender` numatytoji reikšmė yra atitinkamai `18` ir `male`. Kurdami naują `Person` klasės egzempliorių, galime nurodyti `name`, `age` ir `gender` laukų reikšmes. Jei amžiaus ir lyties laukų reikšmių nepateiksime, bus naudojamos jų numatytoji reikšmė.

Taip pat galime nurodyti **duomenų klasės laukų reikšmes naudodami vadinamasias _gamyklines_ funkcijas (default_factory methods)**. Štai pavyzdys:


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
Šiame pavyzdyje apibrėžiame funkciją `get_default_age()`, kuri grąžina numatytąją `age` reikšmę, kuri lygi `18`. Naudojame `field()` funkciją, norėdami nurodyti `age` **pavyzdį, o kaip argumentą `default_factory` perduodame `get_default_age()` funkciją. Sukūrus naują `Person` klasės egzempliorių, `age` laukas bus inicializuotas verte, kurią grąžins `get_default_age()` funkcija.

### Nekintamumas

Python kalboje `duomenų klasės` standartiškai gali kisti (muttable), t. y. jų atributai gali būti keičiami po objekto sukūrimo. Tačiau gali pasitaikyti atvejų, kai norime sukurti _nepakeičiamas duomenų klases_, kurių negalima keisti po jų sukūrimo. Nekintamos duomenų klasės **gali būti naudingos tais atvejais, kai norime užtikrinti, kad objekto būsena negalėtų pasikeisti**, pavyzdžiui, kuriant `hashable` objektus arba dirbant su nekintančiais duomenimis. 

Norėdami sukurti nekeičiamą (immutable) duomenų klasę Python kalboje, galime naudoti duomenų klasės dekoratoriaus `frozen` parametrą. Štai pavyzdys:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Person:
    name: str
    age: int

```
Pirmiau pateiktame kode apibrėžiame `Person` duomenų klasę su dviem laukais: `name` ir `age`. Nustatome duomenų klasės dekoratoriaus parametrą `frozen` į `True`, todėl duomenų klasė tampa nekintama. Sukūrus `Person` objektą,** jo atributų negalima keisti**.

Pateikiame nepakeičiamo `Person` objekto sukūrimo pavyzdį:

```python
p = Person(name='John', age=30)
print(p)  # Person(name='John', age=30)

p.age = 40  # raises an AttributeError: can't set attribute

```
Pirmiau pateiktame kode sukuriamas naujas `Person` objektas, kurio vardas yra `John`, o amžius - `30`. Kai bandome pakeisti objekto amžiaus atributą, gauname `AttributeError`, nes objektas yra **nepakeičiamas**.

Verta paminėti, kad nekeičiamų duomenų klasių kūrimas naudojant parametrą frozen** turi tam tikrų apribojimų**. Pavyzdžiui, jei duomenų klasėje yra keičiamų objektų (pavyzdžiui, sąrašų (list) ar žodynų (dict)), šie objektai vis tiek gali būti keičiami. Tokiais atvejais kūrėjas pats turi užtikrinti, kad duomenų klasė iš tikrųjų būtų nekeičiama.

### Paveldėjimas

„Python“ duomenų klasės gali būti naudojamos kaip kitų duomenų klasių bazinės klasės, todėl galime paveldėti atributus ir funkcijas. Duomenų klasių paveldėjimas veikia panašiai kaip ir įprastų klasių paveldėjimas „Python“ kalboje, tik su tam tikrais papildomais aspektais, susijusiais su duomenų klasių laukais.

Pateikiame duomenų klasės paveldėjimo naudojimo pavyzdį:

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

Pirmiau pateiktame kode apibrėžiame `Person` duomenų klasę su dviem laukais: `name` ir `age`. Tada apibrėžiame duomenų klasę `Employee`, kuri paveldi iš `Person` ir prideda du papildomus laukus: `id` ir `department`. Sukūrus `Employee` klasės egzempliorių, jame bus visi keturi laukai (`name`, `age`, `id` ir `department`).

Pateikiame pavyzdį, kaip sukurti klasės `Employee` egzempliorių:

```python
e = Employee(name='John', age=30, id='1234', department='Sales')
print(e)  # Employee(name='John', age=30, id='1234', department='Sales')

```

Pirmiau pateiktame kode sukuriamas naujas darbuotojo objektas, kurio vardas yra „John“, amžius - 30 metų, ID - „1234“, o skyrius - „Sales“.

Verta paminėti, kad paveldint iš duomenų klasės, visus pagrindinėje klasėje apibrėžtus laukus paveldės ir antrinė klasė. Tačiau jei antrinė klasė iš naujo apibrėžia lauką tokiu pačiu pavadinimu kaip ir pagrindinės klasės laukas, pirmenybė bus teikiama antrinės klasės apibrėžčiai. Be to, pagrindinėje ir antrinėje klasėse esantys to paties pavadinimo laukai turi turėti tą patį tipą ir numatytąją reikšmę.

