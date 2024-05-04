# Flask programavimo kalbos mikro web aplikacijų karkasas

Flask yra lengvai išmokstamas ir lankstus Python programavimo kalbos mikro web aplikacijų kūrimo karkasas. Tai populiari biblioteka, leidžianti kurti internetines aplikacijas. Flask pasižymi paprasta sintakse ir galingais įrankiais, leidžiančiais kurti įvairias internetines aplikacijas, pradedant nuo paprastų tinklalapių iki sudėtingų API sistemų. Šiandien savo pirmąjį puslapį sukursime ir mes!

## Sukurkime pirmąją Flask programą!

### 1 žingsnis: Įdiekite Flask

Prieš pradedant, įsitikinkite, kad jūsų sistemoje įdiegta Python. Flask galite įdiegti naudodami pip, Python package managerį. Atidarykite terminalą arba komandinę eilutę ir įvykdykite šią komandą:

```bash
pip install Flask
```

### 2 žingsnis: Suformuokite savo projektą

Sukurkite naują katalogą savo Flask projektui. Šiame kataloge sukurkite Python skripto failą. Pavadinkime jį `app.py`.

### 3 žingsnis: Sukurkite savo Flask aplikaciją

Atidarykite katalogą ir pasirinkite jame `app.py` failą. Parašykime šį kodą:

```
from flask import Flask

# Create an instance of the Flask class
app: Flask = Flask(__name__)

# Define a route for the root URL ("/")
@app.route('/')
def hello() -> str:
    return 'Hello, World! This is my first Flask application.'

# Run the application
if __name__ == '__main__':
    app.run(debug=True)
```

Šiame kode:

- Importuojame Flask klasę iš Flask paketo.
- Inicilizuojame Flask aplikaciją ir priskiriame ją kintamajam `app`.
- Nustatome maršrutą pagrindiniam URL ("/") naudodami `@app.route` dekoratorių. Kai vartotojas pasiekia pagrindinį URL, vykdoma `hello()` funkcija.
- `hello()` funkcija grąžina paprastą pranešimą.
- Naudojame `app.run()` paleisti programą. Nustatant `debug=True`, įgalinamas debuginimo režimas, kuris suteikia naudingus klaidų pranešimus, jei kažkas nepavyksta.

### 4 žingsnis: Paleiskite savo Flask aplikaciją

Atidarykite terminalą arba komandinę eilutę, eikite į katalogą, kuriame yra jūsų `app.py` failas, ir atlikite šią komandą:

```bash
python app.py
```

Turėtumėte pamatyti panašią išvestį:

```
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 955-715-644
127.0.0.1 - - [09/Mar/2024 09:09:36] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [09/Mar/2024 09:09:36] "GET /favicon.ico HTTP/1.1" 404 -
```

Tai nurodo, kad jūsų Flask programa veikia vietiniame kompiuteryje.

### 5 žingsnis: Pasiekti savo Flask aplikaciją

Atidarykite interneto naršyklę ir įveskite šį URL į adresų juostą:

```
http://127.0.0.1:5000/
```

Turėtumėte matyti pranešimą "Labas, Pasauli! Tai mano pirmoji Flask programa." naršyklėje.

Sveikiname! Jūs sėkmingai sukūrėte ir paleidote savo pirmąją Flask aplikaciją.

Pradinis aplikacijos kodas gali būti patobulintas static type’inimu:

```python
from flask import Flask
from flask import Response

# Create an instance of the Flask class
app: Flask = Flask(__name__)

# Define a route for the root URL ("/")
@app.route('/')
def hello() -> Response:
    return 'Labas, Pasauli! Tai mano pirmoji Flask programa.'

# Run the application
if __name__ == '__main__':
    app.run(debug=True)
```

## Užduotys
### Pratimas 1: Flask programos adaptavimas

Modifikuoti esamą Flask programą (app.py), kad esamasis maršrutas ("/") rodytų pranešimą su studento vardu ir pavarde. 

### Pratimas 2: Flask debug režimas

Sąmoningai palikite klaidą app.py faile ir išjunkit derinimo režimą. Pavyzdžiui, galite pakeisti hello() funkciją taip, kad ji grąžintų neapibrėžtą kintamąjį. Paleidus programą su įjungtu derinimo režimu (debug=True), stebėti Flask suteiktą klaidos pranešimą. Išsiaiškinkite, kas atsitiks jei išjunksite debug rėžimą? 

### Pratimas 3: Flask maršrutai

Tobulinti pateiktą Flask programą (app.py), įtraukiant du papildomus maršrutus:

Sukurti maršrutą adresui "/apie", kuris grąžina pranešimą "Tai yra Apie puslapis."

Sukurti maršrutą adresui "/kontaktai", kuris grąžina pranešimą "Susisiekite su mumis el. paštu: jūsų@elpaštas.com".