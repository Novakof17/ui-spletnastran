# Fenix: Pot domov

## Zagon

Dvoklikni `start-website.bat`, da odpreš projektno spletno stran z zgodbo, ilustracijami in igro. Zaustavi jo tako, da zapreš črno terminalsko okno, ki se odpre skupaj s stranjo.

Če želiš odpreti samo igro, dvoklikni `start-game.bat`.

Igra uporablja Node.js samo za lokalno serviranje datotek; ne potrebuje namestitve dodatnih paketov ali C++ prevajalnika. Datoteke v mapi `assets` pusti na njihovem mestu, saj vsebujejo zemljevid, pet ozadij levelov in Feniksovo sličico.

## Upravljanje

- Klikni številko levela na zemljevidu ali pritisni tipko `1` do `5` za odklenjene levele.
- Fenix leti naprej samodejno in se ne more premikati nazaj.
- `W` / `S` ali puščici gor / dol: usmerjanje višine.
- `Shift`: hiter dash naprej. Za naslednji dash počakaj, da se ohladi.
- `M`: vrnitev na zemljevid.
- `Esc`: premor; `Enter` nadaljuje.

Fenix ima tri točke zdravja. Pet iskric povrne eno izgubljeno točko; pri polnem zdravju iskra podaljša naslednji dash. Ko izgubi vse zdravje, se ponovno rodi pri zadnjem checkpointu.

Spletna stran je v datotekah `index.html` in `style.css`. Za prikaz slike in igre naj `assets` ter preostale slikovne datoteke ostanejo v isti mapi.

Na spletni strani lahko igro razširiš na celoten zaslon z gumbom nad igralnim oknom. Za izhod uporabi gumb ali tipko `Esc`.
