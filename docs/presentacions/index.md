# Presentacions interactives

Presentacions per projectar a classe, amb el motor portable de BGCA. Els alumnes treballen oralment, al quadern i amb materials físics.

- [UP3 · Del que menjam a les nostres cèl·lules](up3/index.md) — Quatre pòsters, etiquetes alimentàries i un mural final.

- [UP3 · P01 · Els aliments i els nutrients](up3/p01/index.md) — Explicació guiada i apunts al quadern.

- [UP3 · P02 · La dieta i l’energia dels aliments](up3/p02/index.md) — Energia, etiquetes i dieta saludable.

## Com s'utilitzen

Avança amb els botons, les fletxes del teclat (amb el focus dins la presentació) o els gestos tàctils. Els punts permeten saltar a una diapositiva i el botó de pantalla completa amplia la projecció. Quan hi ha revelacions, el botó «Revelar» mostra les idees progressivament i «Anterior» les desfà.

## Diapositives «Al quadern»

La classe `vida-quadern` amplia `vida-final` sense modificar el motor. La capçalera «Al quadern» indica que s'han de copiar el títol i els apunts. Empra frases breus, definicions rigoroses, llistes curtes i numeració coherent amb el quadern. No hi posis revelacions progressives ni preguntes per resoldre. Si el contingut no és llegible des del fons de l'aula, divideix-lo en dues diapositives.

```html
<section class="vida-slide vida-final vida-quadern" hidden>
  <p class="vida-etiqueta">Al quadern</p>
  <p class="vida-frase">1. Títol dels apunts</p>
  <p>Definició amb <strong>vocabulari clau</strong>.</p>
  <ul><li>Una idea breu.</li></ul>
</section>
```

La còpia és una activitat de construcció de coneixement, no una evidència formal per si mateixa.
