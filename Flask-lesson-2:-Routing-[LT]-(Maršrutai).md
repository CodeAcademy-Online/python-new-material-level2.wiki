# Routing (Maršrutai)

## Kas yra routing'as? 

Routing'as (Maršruto nustatymas „Flask“ yra procesas, kuriuo apibrėžiate, kaip aplikacijos serveris turėtų reaguoti į įvairius HTTP užklausų tipus, tokius kaip „GET“, „POST“, „PUT“, „DELETE“, ir kt. Šioje pamokoje dėmesys bus skirtas „GET“ užklausoms.

„GET“ užklausa yra viena iš HTTP protokolo metodų, kuriuos klientas (pvz., interneto naršyklė) naudoja, norėdamas gauti informaciją iš serverio. Kai klientas siunčia „GET“ užklausą, jis paprašo konkretaus resurso (pvz., puslapio ar duomenų) iš serverio.

Pavyzdžiui, įvedęs [www.google.lt](http://www.google.lt/) naršyklėje, jūs siunčiate „GET“ užklausą ir gaunate rezultatą.

## Kaip nustatyti maršrutą

Mes apibrėžiame maršrutą naudodami @app.route() dekoratorių.

@app.route yra dekoratorius, naudojamas „Flask“ karkase, kad susietų URL maršrutus su funkcijomis. Kai naudojate @app.route dekoratorių virš funkcijos, nurodote, kuriam URL maršrutui turi būti susieti ta funkcija. Pavyzdžiui:

```python
from flask import Flask, Response

app: Flask = Flask(__name__)

@app.route('/first/')
def first_page() -> Response:
    return 'My first page'

if __name__ == '__main__':
    app.run(debug=True)
```


Dabar, atidarę puslapį - http://127.0.0.1:5000/first/ savo naršyklėje, pamatysite tekstą, grąžintą jūsų funkcijos.

Jei norime, kad ši funkcija įsijungtų iškart atidarant puslapį, galime modifikuoti mūsų kodą taip:

```python
from flask import Flask
from flask import Response

app: Flask = Flask(__name__)

@app.route('/')
def first_page() -> Response:
    return 'My first page'

if __name__ == '__main__':
    app.run(debug=True)
```

Mes pakeitėme app.route nuorodą iš "/first/" į "/". Tai reiškia, kad nuėjus į mūsų puslapį, first_page() funkcija suveiks užkart tiesiog į naršyklę įvedus - http://127.0.0.1:5000/

Taip pat galime pridėti papildomą maršrutą, pavyzdžiui:

```python
@app.route('/profile')
def profile() -> Response:
    return 'Profile page of ...'
```

Dabar, atidarę puslapį http://127.0.0.1:5000/profile/, pamatysite tekstą: "Profilio puslapis ..."

## Dinaminiai maršrutai

„Flask“ taip pat leidžia kurti dinaminius maršrutus, kurie priima parametrus URL adresuose. Tai labai naudinga, kai turime skirtingus duomenis, kuriuos norime rodyti tame pačiame puslapyje, bet naudojame tą patį maršrutą. Galime patobulinti savo "profilio" maršrutą ir funkciją.

```python
@app.route('/profile/<name>')
def profile(name):
    return f'Profile page of... {name}'
```

Šis kodas sukurtų maršrutą, kuris priima naudotojo vardą URL adresuose (/profile/<name>) ir pateikia sveikinimo žinutę su tuo vardu.

Jei apsilankytume http://127.0.0.1:5000/profile/tomas, pamatytume:

```plaintext
Profile page of tomas
```

Jei apsilankytume http://127.0.0.1:5000/profile/mantas, pamatytume:

```plaintext
Profile page of mantas
```

## Apibendrinimas

In summary, Flask's routing system allows easy management of application navigation and customization of content for the user. By using the `@app.route` decorator, we can quickly create mappings between URLs and functions, thereby facilitating the development of web applications.

This structure helps maintain clean and accessible code, making it easier to review and maintain, as all the routes of the functions' actions are clearly defined.

## Užduotys

**Pastaba**: Kadangi kitojepamokoje nebus įtrauktos užduotys, prašome sukurti atskirą „Python“ failą, pavadintą exercise_app.py, skirtą būtent šioms užduotims. Tai išlaikys pagrindinį failą app.py tvarkingą ir sutelktą ties pamokos turiniu.

### Užduotis 1:

Sukurkite Flask programą, kuri apibrėžia šiuos maršrutus:

* Maršrutas / (titulinis puslapis): Atvaizduoti sveikinimo pranešimą arba įvadinę informaciją apie jūsų svetainę.
* Maršrutas /about: Atvaizduoti informaciją apie jūsų svetainę arba apie save.
* Maršrutas /contact: Atvaizduoti kontaktinę informaciją arba kontaktų formą.

### Užduotis 2

Pataikykite Flask programą iš Užduoties 1, kad įtrauktumėte šiuos dinaminius maršrutus:

* Maršrutas /user/<username>: Atvaizduoti asmenišką sveikinimo žinutę vartotojui, kurio vartotojo vardas pateikiamas URL adresu.
* Maršrutas /product/<product_id>: Atvaizduoti informaciją apie konkretų produktą, identifikuotą pagal jo produkto ID.

Dėl /user/<username>, galite naudoti žodyną, kuriame vartotojo vardai susiejami su atitinkama profilio informacija (pvz., vardas, el. paštas, bio).

Dėl /product/<product_id>, galite naudoti panašų žodyną, kuriame produkto ID susiejami su produkto detalėmis (pvz., pavadinimas, aprašymas, kaina).
