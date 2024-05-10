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

## Pratimai: 

* Užduotis Nr.1:
 
  Sukurkite programą virtualiai gyvūnų prieglaudai valdyti. Programoje turėtų būti naudojamos `duomenų klasės` su tipo užuominomis ir numatytosiomis 
  reikšmėmis gyvūnams ir pasiūlyti gyvūnų pridėjimo, pašalinimo, įvaikinimo ir paieškos funkcijas.

  Komponentai:

  `Animal` duomenų klasė:

   - (int, privalomas): Unikalus gyvūno identifikatorius.
   - `name` (str, privalomas): Gyvūno pavadinimas.
   - `species` (str, privaloma): Gyvūno rūšis (pvz., „Dog“, „Cat“, „Rabbit“).
   - `breed` (str, neprivaloma, numatytoji reikšmė=Ne): Gyvūno veislė (jei taikoma).
   - `age` (int, neprivaloma, numatytoji reikšmė=None): Gyvūno amžius (metais).
   - `available` (bool, neprivaloma, numatytoji reikšmė=True): Nurodo, ar gyvūnas gali būti įvaikintas.


   `Shelter` klasė:
   - Talpina `Animal` objektų sąrašą.
   
   Pateikiami šie metodai:
   - `add_animal` (self, animal: Animal): Prideda naują gyvūną į prieglaudą.
   - `remove_animal` (self, animal_id: int): Pašalina gyvūną iš prieglaudos pagal jo ID (jei nerastas, iškelia išimtį).
   - `adopt_animal` (self, animal_id: int): Pažymi gyvūną kaip įvaikintą ir pašalina jį iš turimų gyvūnų sąrašo (jei gyvūnas nerastas, iškelia išimtį 
      arba nepasiekiamas).
   - `get_available_animals` (self) -> list[Animal]: Grąžina visų šiuo metu galimų įvaikinti gyvūnų sąrašą.
   - `search_animals` (self, query: str) -> list[Animal]: Grąžina sąrašą gyvūnų, kurių vardas, rūšis arba veislė atitinka paieškos užklausą (case- 
      neryškus).

   Įdiegti funkciją, leidžiančią pridėti papildomų atributų prie `Animal` su numatytosiomis reikšmėmis, pvz., aprašymas (tuščia eilutė), specialūs 
   poreikiai (tuščia eilutė) arba įvaikinimo mokestis (0).
   Sukurkite atskirą klasę, skirtą gyvūno augintinio įvaikinimui, kurioje būtų galima stebėti įvaikintojo informaciją ir įvaikinimo datą.

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr1)

* Užduotis Nr.2:

  Sukurkite programą traukinių tinklui valdyti. Programoje traukiniams, stotims ir maršrutams atvaizduoti turėtų būti naudojamos nekintančios duomenų 
  klasės . Ji turėtų pasiūlyti šių elementų pridėjimo, pašalinimo ir paieškos funkcijas.

  Komponentai:

  `Train` duomenų klasė:

  - `id` (int, privalomas): Unikalus traukinio identifikatorius.
  - `name` (str, privalomas): Traukinio pavadinimas arba modelis.
  - `capacity` (int, privaloma): Traukinio keleivių vietų skaičius.
  
  `Station` duomenų klasė:

   - `id` (int, privaloma): Unikalus stoties identifikatorius.
   - `name` (str, privaloma): Stoties pavadinimas.
   - `city` (str, privaloma): Miestas, kuriame yra stotis.

  `Route` duomenų klasė:

   - (int, privalomas): Unikalus maršruto identifikatorius.
   - `origin` (`Station` objektas, privalomas): Maršruto pradinė stotis.
   - destination (`Station` objektas, privalomas): Maršruto paskirties stotis.
   - `travel_time` (int, privalomas): Kelionės laikas tarp pradinės ir galutinės stoties (minutėmis).

  `Network` klasė:
   Turi `Train`, `Station` ir `Route` objektų sąrašus.

   Pateikiami šie metodai:
    - `add_train` - į tinklą įtraukia naują traukinį.
    - `remove_train` - Pašalina traukinį pagal jo ID (jei nerastas, iškelia išimtį).
    - `add_station` - Į tinklą įtraukia naują stotį.
    - `remove_station` - Pašalina stotį pagal jos ID (jei nerandama, sukeliama išimtis).
    - `add_route` - Į tinklą įtraukia naują maršrutą.
    - `remove_route` - Pašalina maršrutą pagal jo ID (jei nerastas, sukeliama išimtis).
    - `get_trains` - Grąžina visų tinkle esančių traukinių sąrašą.
    - `get_stations` - Grąžina visų tinklo stočių sąrašą.
    -`get_routes` - Grąžina visų tinklo maršrutų sąrašą.
    - `search_trains`: Grąžina traukinių, kurių pavadinimas atitinka paieškos užklausą, sąrašą (neskiriant didžiųjų ir mažųjų raidžių).
    - `search_stations`- Grąžina sąrašą stočių, kurių pavadinimas arba miestas atitinka paieškos užklausą (neatsižvelgiant į mažąsias ir didžiąsias 
       raides).
    - `search_routes`- Grąžinamas maršrutų, atitinkančių kilmės arba paskirties vietos paieškos užklausas, sąrašas (didžiosios ir mažosios raidžių 
       skirtumai).

   Įgyvendinti klaidų tvarkymą ir naudotojo įvesties patvirtinimą (pvz., užtikrinti, kad talpa būtų teigiama).
   Leisti pridėti daugiau atributų prie `Train`, `Station` ir `Route` (pvz., traukinio tipas, perono numeris stotyje).
   Suprojektuokite naudotojo sąsają (CLI), skirtą sąveikai su traukinių tinklu ir jo elementų valdymui.

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr2) 

* Užduotis Nr.3:
  Jūsų užduotis - sukurti Python programą, kuri imituotų ūkį su įvairių rūšių gyvūnais. Norėdami sukurti programą, vadovaukitės toliau pateiktais 
  nurodymais:
   
   Sukurkite klasę `Animal`. Ši klasė turi turėti du atributus:

   - `secies` (pagal nutylėjimą: „Unknown“)
   - `sound` (pagal nutylėjimą: „Unknown“)

   Sukurkite klasę `Farm`. Ši klasė turėtų turėti šiuos metodus ir atributus:

   - `Animal`: Sąrašas, kuriame saugomi `Animal` objektai.
   - `add_animal`: Metodas, skirtas `Gyvūno` objektui pridėti prie fermos.
   - `count_species`: Metodas, grąžinantis žodyną, kuriame yra kiekvienos gyvūnų rūšies ūkyje skaičius.
   - create_farm: Klasės metodas, kuris priima `Animal` objektų sąrašą ir grąžina naują `Farm` egzempliorių, inicializuotą šiais gyvūnais.

   Įgyvendinkite `Horse` klasę, paveldėtą iš `Animal` klasės, su nurodytomis numatytosiomis reikšmėmis.
   Modifikuokite `Farm` klasę, kad ją būtų galima inicializuoti gyvūnų sąrašu.
   Įgyvendinkite `Farm` klasės metodą `count_species()`, kaip aprašyta.
   Įgyvendinkite klasės `create_farm` metodą `Farm` klasėje, kaip aprašyta.
   Patikrinkite savo sprendimą sukurdami ūkį su keliais skirtingų rūšių gyvūnais ir išspausdinkite jų skaičių 

   [Answer](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr3) 

## 🌐 Papildomas skaitymas (arba žiūrėjimas 📺 ):

* [Visas OOP kursas - Youtube](https://www.youtube.com/watch?v=Ej_02ICOIgs)
* [Corey Schafer: Python klasės ir statiniai metodai](https://www.youtube.com/watch?v=rq8cL2XMM5M&t)
* [RealPhyton](https://realpython.com/instance-class-and-static-methods-demystified/)
***