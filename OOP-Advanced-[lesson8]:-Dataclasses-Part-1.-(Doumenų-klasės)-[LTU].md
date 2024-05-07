Python kalboje `dataclass` modulis - tai **dekoratoriumi pagrįstas metodas** kurti klases, kurios pirmiausia **naudojamos duomenims saugoti**. Jis buvo įdiegtas `Python 3.7` versijoje ir leidžia apibrėžti klases, naudojant mažiau šabloninio kodo. `Duomenų klasė` - tai klasė, kurios pagrindinę dalį sudaro duomenys ir kurioje pateikiami metodai šiems duomenims pasiekti ir jais manipuliuoti.

Štai pavyzdys, kaip naudoti duomenų klasės modulį:

```python
from dataclasses import dataclass

@dataclass
class Person:
    name: str
    age: int
    email: str
```
Šiame pavyzdyje apibrėžėme `Person` klasę naudodami dekoratorių `@dataclass`. Klasė turi tris atributus: `name`, `age` ir `email`, kiekvienas iš jų turi duomenų tipo apibrėžimą. Pagal klasėje apibrėžtus atributus `@dataclass` dekoratorius automatiškai sukuria keletą specialių metodų, tokių kaip `__init__`, `__repr__` ir `__eq__`.

Tuomet galite sukurti `Person` klasės egzempliorių ir pasiekti jo atributus taip:

```python
person = Person("John Doe", 30, "johndoe@example.com")
print(person.name) # Output: John Doe

```
Pateikiame dar vieną pavyzdį, kuriame parodoma, kaip naudojant `dataclass` modulį sukurti klasę, vaizduojančią `2D` tašką:

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: float
    y: float

    def distance_from_origin(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5

```

Šiame pavyzdyje apibrėžėme `Point` klasę su dviem atributais: `x` ir `y`, kurių kiekvienas yra `float`. Taip pat apibrėžėme metodą `distance_from_origin`, kuris apskaičiuoja taško atstumą nuo pradžios.

Tada galite sukurti `Point` klasės egzempliorių ir iškviesti jo `distance_from_origin` metodą taip:

```python
point = Point(3, 4)
print(point.distance_from_origin()) # Output: 5.0

```
Apskritai „Python“ modulis `dataclass` yra naudingas įrankis, leidžiantis kurti klases su mažiau šabloninio kodo, kurias daugiausia sudaro duomenys. Laikydamiesi geros programavimo praktikos, pavyzdžiui, naudodami doumenų tipų apibrėžimus ir vadovaudamiesi `PEP 8` stiliaus vadovu, galite rašyti švarų ir prižiūrimą kodą, kurį lengva suprasti ir keisti.


### Kodėl reikia naudoti `dataclasses`

Yra daugybė priežasčių, kodėl naudojant `@dataclass` padidėja programuotojų efektyvumas ir kodo kokybė. 
Štai reikšmingų pagrindinių patobulinimų sąrašas :
 - Duomenų patvirtinimas: `@dataclass` automatiškai sukuria metodus, skirtus klasės egzemplioriuje esančių duomenų galiojimui patikrinti. `@dataclass`
   užtikrina, kad klasės egzemplioriaus duomenys yra tinkamo formato ir atitinka visus nurodytus apribojimus.
 - Geresnis skaitomumas: `@dataclass` pagerina klasės struktūros ir paskirties supratimą, nes duomenų laukai aiškiai atskiriami nuo klasės elementų 
   elgsenos.
 - Automatinis kodo šablonų generavimas: `@dataclass` dekoratorius generuoja keletą metodų, tokių kaip `__init__`, `__repr__` ir `__eq__`, dažnai 
   reikalingų dirbant su duomenų klasėmis.
 - Geresnis našumas: `@dataclass` dekoratorius sukuria metodus, kurie yra optimizuoti našumui užtikrinti, pavyzdžiui, `__init__` metodą, kuris naudoja 
   raktinius žodžius- argumentus, kad sumažėtų reikalingų atributų paieškų skaičius.
 - Geresnis suderinamumas su nekintamomis duomenų struktūromis: Duomenų vertės tampa nekeičiamos naudojant parinktį `@dataclass frozen=TRUE`. Parodysime, 
   pateikdami pavyzdį, kaip visuotinių konstantų rinkinį paversti bendru konstantų paketu.

## Pratimai: 

1) Jūsų buvo paprašyta sukurti paprastą inventoriaus valdymo sistemą nedidelei mažmeninės prekybos parduotuvei. Jums reikia apibrėžti `Product` klasę, 
   naudojant duomenų klasę modulį, kuris atvaizduotų parduotuvės prekę. Kiekvienas `Product` turi turėti unikalų `ID`, `name`, `description`, `price` ir 
   `quantity in  stock` sandėlyje. Taip pat reikia įgyvendinti metodą `calculate_total_cost`, kuris apskaičiuoja bendrą tam tikro gaminio vienetų 
   skaičiaus kainą, atsižvelgiant į visas galimas nuolaidas.
   [Atsakymas](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-1-4) 

2) Sukurkite duomenų klasių rinkinį internetinio knygyno valdymo sistemai modeliuoti. Klasės turėtų apimti `Author`, `Book`, `Customer`ir `Order`. Jūsų 
   tikslas yra suprojektuoti sistemą, kuri leistų valdyti knygas, autorius, klientus ir užsakymus internetiniame knygyne.

   `Author` klasė:
    - Atributai: `author_id` (int), `name` (str), `birth_year` (int).

   `Book` klasė:
    - Atributai: `book_id` (int), `title` (str), `author` (Author),  `publication_year` (int), `price` (float), `quantity_in_stock` (int).
    - Pridėkite metodą `sell`, kuris sumažina `quantity_in_stock`, kai knyga yra parduodama.

   `Customer` klasė:
    - Atributai: `customer_id` (int), `name` (str), `email` (str).
   
   `Order` klasė:
    - Atributai: `order_id` (int), `customer` (Customer), `books` (List[Book]), `total_price` (float), `status` (str) - arba`Pending`, arba `Shipped`.
    - Inicializuokite atributus `__init__` metodu (override).
    - Pridėkite metodą `calculate_total_price`, kuris apskaičiuoja bendrą užsakymo kainą pagal knygų kainas ir kiekius.
    - Pridėkite metodą `ship_order`, kuris pakeičia užsakymo būseną į `Shipped` ir atnaujina kiekvienos knygos atsargų kiekį. 


3) Reikia sukurti programą, skirtą bibliotekos knygų sąrašui tvarkyti. Kiekviena knyga turi `title`, `author`, `publication ` ir `ISBN`. Jums 
   reikia apibrėžti `Book` klasę, naudojant `dataclass` modulį, kurioje būtų šių savybių atributai. Taip pat reikia įgyvendinti `Library` klasę 
   kuri tvarko knygų sąrašą. Klasė `Library` turi leisti `įtraukti` (`add`) ir `išimti` (`remove`) knygas iš bibliotekos, leisti ieškoti knygų pagal 
   pavadinimą arba autorių, ir rodyti šiuo metu bibliotekoje esančių knygų sąrašą.

   [Atsakymas](https://github.com/CodeAcademy-Online/python-new-material-level2/wiki/Z:-Exercise-answers.#task-nr-2-3)

4) Jums pavesta sukurti pažangią „Darbuotojų valdymo sistemą“ (`Employee Management System`), naudojant „Python“ duomenų klases, funkcinio programavimo 
   operacijas ir įvairias darbuotojų duomenų analizės ir manipuliavimo jais metodus.

   `Employee Class`:

   Sukurkite duomenų klasę, pavadintą `Employee`, kuri reprezentuotų darbuotoją. Ši klasė turėtų turėti atributus `employee_id`, `name`, `age`, 
   `salary` ir `department`.
   
   `Department Class`:
   Sukurkite duomenų klasę, pavadintą `Department`, kad atvaizduotumėte departamentą. Klasė turėtų turėti atributus `department_id`, `name` ir `employee` 
   (List[Employee].
   - Pridėkite metodą, pavadintą `average_salary`, kuris apskaičiuoja ir grąžina departamento darbuotojų vidutinį darbo užmokestį.
     
   `EmployeeManagement Class`: 
   Sukurkite duomenų klasę, pavadintą `EmployeeManagement`, kad galėtumėte valdyti kelis skyrius ir darbuotojus. Klasė turėtų turėti atributą 
    `departments` (List[Department]).
   - Pridėkite metodą pavadinimu `total_salary`, kuris apskaičiuoja ir grąžina bendrą visų organizacijos darbuotojų atlyginimą.
   - Pridėkite metodą pavadinimu `get_employees_in_age_range`, kuris paima mažiausią ir didžiausią amžių ir grąžina darbuotojų, esančių tame amžiaus 
     intervale, sąrašą.
   - Pridėkite metodą pavadinimu `sort_employees_by_salary`, kuris grąžina darbuotojų sąrašą, surūšiuotą pagal jų atlyginimus mažėjančia tvarka.
   - Pridėkite metodą pavadinimu `filter_employees_by_department`, kuris priima skyriaus pavadinimą ir grąžina to skyriaus darbuotojų sąrašą.
   
   Funkcinės operacijos:

   Metodų įgyvendinime prireikus naudokite funkcinio programavimo operacijas, tokias kaip `map`, `filter` ir `sorted`.
   Pademonstruokite, kaip šios operacijos naudojamos siekiant padidinti kodo skaitomumą ir efektyvumą.

   Testavimo atvejai:

   Sukurkite pavyzdinį duomenų rinkinį su keliais `employees` ir `departments`, kad išsamiai išbandytumėte savo sistemą.
   Naudokite įgyvendintus metodus įvairioms analizėms atlikti, pavyzdžiui, apskaičiuoti vidutinius atlyginimus, rūšiuoti darbuotojus ir filtruoti 
   darbuotojus pagal kriterijus.

5) Sukurkite skrydžio bilietų mini sistemą: 
   - `CLI` turėtų paprašyti pasirinkti išvykimo vietą ir paskirties vietą (mažiausiai 5 miestai) (naudokite žodyną (`dict`), kad sukurtumėte atstumų 
      žemėlapį ).
   - Tada ji turėtų parodyti bent 3 skrydžių variantus su skirtingais skirtingais orlaiviais („Airbus A330-300“, A340-300,A 340-600, A350- 
     100, Boeing 747-400, 747-800, 777-300). Kiekvienas orlaivis turi skirtingą sėdynių konfigūraciją (ekonominė, verslo, pirmoji sėdynė su skirtingu 
     sėdynių kiekiu, sėdimos vietos dydis ir vidutinė kaina).
   - Pasirinkus bilietą (pateikta parinktis) galutinė kaina turėtų būti apskaičiuota atsižvelgiant į orlaivio tipą, išvykimo laiką ir degalus 
     suvartojimą. (Galima sutikti, kad skrydžiai, kurie išvyksta anksčiau, turi mažiau vietų ir orlaiviai, kurie yra  senesni, kainuoja brangiau). 
     Naudokite duomenų klases ir OOP principus.


## 🌐 Papildomas skaitymas (arba žiūrėjimas 📺 ):

* [Visas OOP kursas - Youtube](https://www.youtube.com/watch?v=Ej_02ICOIgs)
* [Corey Schafer: Python klasės ir statiniai metodai](https://www.youtube.com/watch?v=rq8cL2XMM5M&t)
* [RealPhyton](https://realpython.com/instance-class-and-static-methods-demystified/)
***