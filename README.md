# Kyselylomake – ryhmätyö

## Aihe
(päätetään yhdessä – vaikuttaa pudotusvalikon, radionappien ja valintaruutujen vaihtoehtoihin)

## Roolit
- Iiris: HTML (index.html)
- Roope: CSS (css/styles.css)
- Bohdan: JavaScript (js/script.js)

Jokainen muokkaa vain omaa tiedostoaan.

## Tiedostorakenne
```
index.html
css/styles.css
js/script.js
```

## Id:t (käyttäjätarinoista, kirjoitetaan täsmälleen näin)
otsikko, kuvaus, kyselylomake, nimi, email, ika,
nimisyotto, emailsyotto, ikasyotot, pudotus, laheta

Lisäksi:
- viesti = tyhjä `<p id="viesti"></p>` lomakkeen alla. Iiris tekee, Bohdanin JS kirjoittaa siihen viestin lähetyksen jälkeen.

## Classit
| Class | Mihin | Esimerkki |
|---|---|---|
| kentta | div, jonka sisällä on yhden kentän label, input ja ohje | nimi-, sähköposti- ja ikäkenttä, pudotusvalikko, kommenttikenttä |
| ohje | kentän ohjeteksti | `<p class="ohje">Vähintään 2 merkkiä</p>` |
| valintaryhma | fieldset radionapeille ja valintaruuduille | radioryhmä, valintaruuturyhmä |

## Kentän rakenne (malli)
```html
<div class="kentta">
  <label id="nimisyotto" for="nimi">Nimi</label>
  <input id="nimi" name="nimi" type="text" required minlength="2">
  <p class="ohje">Kirjoita etu- ja sukunimesi</p>
</div>
```

## HTML:n ja JS:n kytkentä (Iiris + Bohdan)
Nämä rivit Iiriksen HTML:ään:
```html
<meta charset="UTF-8">
<link rel="stylesheet" href="css/styles.css">
<script src="js/script.js" defer></script>

<form id="kyselylomake" onsubmit="return tarkista()">
```
Bohdan tekee js/script.js-tiedostoon funktion nimeltä `tarkista`.
Se palauttaa `false`, jos sähköposti on väärin (lomake ei lähde).
Opettajan alert-tekstin ääkköset ovat rikki – kirjoita teksti uudelleen.

## Git-säännöt
1. Ennen kuin aloitat: Pull
2. Kun saat pienen osan valmiiksi: Commit + Push
3. Jos Push hylätään: Pull, sitten Push uudelleen (normaalia, ei virhe)
4. Älä muokkaa toisen tiedostoa – kysy ryhmässä