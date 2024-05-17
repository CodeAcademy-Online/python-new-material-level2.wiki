## `Įvadas`

Kompiuterių moksle funkcinis programavimas - tai **programavimo paradigma, kai programos kuriamos taikant ir sudarant funkcijas**. Tai deklaratyvioji programavimo paradigma, kurioje funkcijų apibrėžtys yra išraiškų medžiai, atvaizduojantys reikšmes į kitas reikšmes, o ne imperatyvinių teiginių seka, atnaujinanti programos veikimo būseną.

Šiame skyriuje daugiau dėmesio skirsime kai kurioms python programavimo kalbos jau pateiktoms funkcijoms, kurios šiek tiek palengvina mūsų gyvenimą. Dalykai, kuriuos čia aptarsime, taip pat naudingi ir **OOP paradigmoms**. 

Python kalboje apskritai viskas yra **`objektas`**, taigi funkcijos taip pat to išvengia. Funkcijoms galima priskirti kitus vardus ir pan.

### `Apžvalga`

`Funkcinis programavimas` apskritai nesaugo jokios programos būsenos. Daugiausia funkcijos negali žinoti ir keisti jokių `globalų`. 
`Funkcinis programavimas` atliekamas pagal tam tikras taisykles:
- Naudojame grynąsias (idempotentines) funkcijas.
- Neprieiname prie globalių būsenos kintamųjų ir jų nekeičiame
- Jokiomis aplinkybėmis negali keistis funkcijos rezultatai, jei pateikiami tie patys įėjimai

**PASTABA** ❗Funkcinio programavimo funkcijos neturi jokio šalutinio poveikio. Tai reiškia, kad jas taikydami nieko neįrašome į atmintį, tiesiog atvaizduojame įvestį į išvestį.

### `sorted funkcija`

Šią funkciją jau matėme kurso pradžioje.

```python
animals = ["ferret", "vole", "dog", "gecko"]
sorted(animals)
# ['dog', 'ferret', 'gecko', 'vole']
```

Tai jau matėme, tačiau `sorted` funkcijos [dokumentacijoje](https://docs.python.org/3/library/functions.html#sorted) rašoma, kad į funkciją gali būti perduodamas dar vienas parametras - `key`. _`key` nurodo vieno argumento funkciją, kuri naudojama iš kiekvieno `iterable` elemento išgauti palyginimo raktą (pavyzdžiui, `key=str.lower`). Numatytoji reikšmė yra `None` (lyginkite elementus tiesiogiai).

Taigi, šis rakto parametras priima palyginamąjį sąrašą ir tada bando surūšiuoti mūsų duomenis pagal jį:

```python
animals = ["ferret", "vole", "dog", "gecko"]
sorted(animals, key=len)
# ['dog', 'vole', 'gecko', 'ferret']
```

Štai dar vienas pavyzdys:

```python
from typing import Dict, List

# Define Book type with key-value pairs representing book attributes
Book = Dict[str, int | str]

books: List[Book] = [
    {"title": "The Lord of the Rings", "author": "J.R.R. Tolkien", "publication_year": 1954},
    {"title": "Pride and Prejudice", "author": "Jane Austen", "publication_year": 1813},
    {"title": "To Kill a Mockingbird", "author": "Harper Lee", "publication_year": 1960},
    {"title": "The Hitchhiker's Guide to the Galaxy", "author": "Douglas Adams", "publication_year": 1979},
]

# Sort by publication year and title with type annotation for key function
def sort_by_pub_year_and_title(book: Book) -> tuple[int, str]:
  return (book["publication_year"], book["title"])

sorted_by_pub_year_title = sorted(books, key=sort_by_pub_year_and_title, reverse=True)

# Print the sorted list of books
print("Books sorted by publication year (descending) and title:")
for book in sorted_by_pub_year_title:
    print(f"{book['title']} by {book['author']} ({book['publication_year']})")

```
Šiame pavyzdyje knygos rūšiuojamos pagal du kriterijus:

- `Publication Year` (mažėjančia tvarka): Pirmiausia rūšiuojamos knygos, kurių išleidimo metai yra vėlesni.
- `Title`: Pagal pavadinimą abėcėlės tvarka surūšiuojamos knygos su tais pačiais leidimo metais.

#### `Lambda funkcijos`


Jau turėjome įvadą į `lambdas` [čia](https://github.com/CodeAcademy-Online/python-new-material/wiki/Lesson-11:-Functions-(-Part-2-))
Funkcinio programavimo esmė - funkcijų iškvietimas ir jų perdavimas, todėl natūralu, kad reikia apibrėžti daug funkcijų. Visada galite apibrėžti funkciją įprastu būdu, naudodami raktinį žodį [def](https://realpython.com/defining-your-own-python-function/#function-calls-and-definition), kaip matėte ankstesnėse šio ciklo pamokose.

Tačiau kartais patogu, kai anoniminę funkciją galima apibrėžti tiesiog eigoje, nesuteikiant jai vardo. Pythone tai galite padaryti naudodami lambda išraišką:

```python
lambda <parameter_list>: <expression>
```

| Column 1 Header | Column 2 Header |
| :--------------- | :--------------- |
| lambda | The keyword that introduces a lambda expression |
| <parameter_list> | An optional comma-separated list of parameter names |
| : | Punctuation that separates <parameter_list> from <expression> |
| expression| An expression usually involving the names in <parameter_list> |

Taigi dabar šiek tiek tęsime lambda funkcijų aptarimą. Tarkime, norime apibrėžti lambda funkciją, kuri grąžina atvirkštinę eilutę:

```python
reverse = lambda s: s[::-1]
reverse("I am a string")
# 'gnirts a ma I'
```
Iš tikrųjų tai yra lygiavertis variantas:

```python
def reverse(s):
    return s[::-1]


reverse("I am a string")
# 'gnirts a ma I'


reverse = lambda s: s[::-1]
reverse("I am a string")
# 'gnirts a ma I'

```
Kaip matote, abu jie duoda tą patį rezultatą.
Be to, kaip jau matėte, lambda funkcijai nebūtina priskirti vardo, ją galima iškviesti tiesiogiai:

```python
(lambda s: s[::-1])("I am a string")
# 'gnirts a ma I'
```

One more example:

```python
(lambda x1, x2, x3: (x1 + x2 + x3) / 3)(9, 6, 6)
# 7.0
(lambda x1, x2, x3: (x1 + x2 + x3) / 3)(1.4, 1.1, 0.5)
# 1.0
```

Dabar grįžkime prie funkcijos `sorted`, kurią jau matėme. Kadangi `lambda` suteikia mums `callable`:

```python
callable(lambda s: s[::-1])
# True
```

**PAMINĖJIMAS** ❗ gali būti iškviečiamas: Jei objekto argumentas yra iškviečiamas, grąžinama `True`, jei ne - `False`.

Peržiūrime anksčiau sukurtą kodą:

```python
animals = ["ferret", "vole", "dog", "gecko"]

def reverse_len(string: str) -> int:
    return -len(string)

sorted(animals, key=reverse_len)
# ['ferret', 'gecko', 'vole', 'dog']
```

Tai galima pakeisti naudojant lambda funkciją:

```python
animals = ["ferret", "vole", "dog", "gecko"]
sorted(animals, key=lambda s: -len(s))
# ['ferret', 'gecko', 'vole', 'dog']
```
Atrodo šiek tiek kompaktiškesnis ir vis dar gana įskaitomas, tiesa? Kaip ir bet kurioje kitoje programavimo ar gyvenimo srityje, abu požiūriai turi ir teigiamų, ir neigiamų pusių. Aptarkite abiejų metodų privalumus ir trūkumus.



**PAMINĖJIMAS** ❗ Su `lambda` galima apibrėžti tik gana paprastas funkcijas. Iš lambda išraiškos grąžinama vertė gali būti tik viena išraiška. Į lambda išraišką negalima įtraukti tokių teiginių, kaip priskyrimas ar grąžinimas, taip pat valdymo struktūrų, tokių kaip `for`, `while` ar `def`.

Kaip matėme anksčiau, python funkcijos gali grąžinti bet ką:

```python
def func(x):
    return x, x ** 2, x ** 3

func(2)
# (2, 4, 16)
```
Šiuo atveju tiesiog grąžiname `Tuple`. Tarkime, bandome tą patį padaryti su lambda funkcijomis:

```python
(lambda x: x, x ** 2, x ** 3)(3)
<stdin>:1: SyntaxWarning: 'tuple' object is not callable; perhaps you missed a comma?
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'x' is not defined
```
To work with this is all you got to do is explicitly tell python that this is a `Tuple` object that we are returning:

```python
(lambda x: (x, x ** 2, x ** 3))(3)
# (3, 9, 27)
(lambda x: [x, x ** 2, x ** 3])(3)
# [3, 9, 27]
(lambda x: {1: x, 2: x ** 2, 3: x ** 3})(3)
# {1: 3, 2: 9, 3: 27}
```

Kaip matote, gali būti daugybė variantų, ką **lambda funkcijos** gali grąžinti.


Dar viena paskutinė detalė: Jei lambda išraišką reikia įtraukti į suformatuotą eilutės literatūrą (f-string), tuomet ją reikia įrašyti į aiškius skliaustelius:

```python
print(f"--- {lambda s: s[::-1]} ---")
  File "<stdin>", line 1
    (lambda s)
             ^
SyntaxError: f-string: invalid syntax
```

Vietoj to atlikite šį veiksmą:

```python
print(f"--- {(lambda s: s[::-1])} ---")
# --- <function <lambda> at 0x7f97b775fa60> ---
print(f"--- {(lambda s: s[::-1])('I am a string')} ---")
# --- gnirts a ma I ---
```

## Pratimai: 🧠 

1) Parašykite Python programą, kuri, naudodama `Lambda`, rastų, ar duota `stringa` prasideda tam tikru simboliu. Išvestis: `True` arba `False`.

2) Parašykite Python programą, kad sukurtumėte `lambda` funkciją, kuri prie duoto skaičiaus, perduoto kaip argumentas, pridėtų `15`, taip pat sukurkite `lambda` funkciją, kuri 
   padaugina argumentą `x` iš argumento `y` ir išspausdina rezultatą.

3) Parašykite Python programą, kuri, naudodama `Lambda`, kiekvieną skaičių iš pateikto `integralinių skaičių` sąrašo pakeltų į kvadratą ir kubą.

4) Parašykite „Python“ programą, kuri išgautų `metus, mėnesį, datą ir laiką` naudodama `Lambda`. Išvesties pavyzdys:

   ```python
   2020-01-15 09:03:32.744178
   2020
   1
   15
   09:03:32.744178
   ```

5) Parašykite Python programą, kuri, naudodama `Lambda`, rūšiuotų `list`, sudarytą iš `tuple`.
   ```python
   # Original list of tuples:
   [('English', 88), ('Science', 90), ('Maths', 97), ('Social sciences', 82)]

   # Sorted the List of Tuples:
   [('Social sciences', 82), ('English', 88), ('Science', 90), ('Maths', 97)]
   ```

6) Parašykite Python programą, kuri, naudodama `Lambda`, rūšiuotų žodynų `sąrašą` pagal `spalvos vertę`.

   ```python
   # Original list of dictionaries :
   [{'make': 'Nokia', 'model': 216, 'color': 'Black'}, {'make': 'Mi Max', 'model': '2', 'color': 'Gold'}, {'make': 'Samsung', 'model': 7, 'color': 
   'Blue'}]

   # Sorted the List of dictionaries :
   [{'make': 'Nokia', 'model': 216, 'color': 'Black'}, {'make': 'Samsung', 'model': 7, 'color': 'Blue'}, {'make': 'Mi Max', 'model': '2', 'color': 
   'Gold'}]
   ```

7) Parašykite Python programą, kuri, naudodama `lambda`, surūšiuotų duotą matricą `augančia` tvarka pagal jos eilučių sumą.

   ```python
   # Original Matrix:  
   `[[1, 2, 3], [2, 4, 5], [1, 1, 1]]`
 
   # Sort the said matrix in ascending order according to the sum of its rows  
   `[[1, 1, 1], [1, 2, 3], [2, 4, 5]]`
  
   # Original Matrix:  
   `[[1, 2, 3], [-2, 4, -5], [1, -1, 1]]`  

   # Sort the said matrix in ascending order according to the sum of its rows  
   `[[-2, 4, -5], [1, -1, 1], [1, 2, 3]]`
   ```

# 🌐 Papildomas skaitymas:

* [Python funkcinio programavimo dokumentacija](https://docs.python.org/3/howto/functional.html#:~:text=Functional%20programming%20wants%20to%20avoid,%2C%20transactions%2C%2C%20etc.)).

* [Iteratoriai](https://realpython.com/python-for-loop/#iterators)

* [Real python apie funkcinį programavimą](https://realpython.com/python-functional-programming/#what-is-functional-programming)

* [Youtube](https://www.youtube.com/watch?v=SvK_GErE2nM)