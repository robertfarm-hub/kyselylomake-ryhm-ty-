# Kyselylomake – ryhmätyö

## Aihe
Päätetään yhdessä.

## Työnjako
| Tekijä | Osa-alue | Tiedosto |
|---|---|---|
| Iiris | HTML | index.html |
| Roope | CSS | css/styles.css |
| Bohdan | JavaScript | js/script.js |

Kukin muokkaa vain omaa tiedostoaan.
**Älkää lisätkö tai muuttako luokkia tai id:itä kertomatta muille.**

## Luokkakartta
| Luokka / id | Elementti | Mitä sisällä |
|---|---|---|
| `sivu` | main | koko sivu: otsikko, kuvaus, lomake, viesti |
| `#otsikko` | h1 | – |
| `#kuvaus` | p | – |
| `#kyselylomake` | form | kentät, ryhmät ja lähetysnappi |
| `kentta` | div | yksi label + input / select / textarea + `ohje` |
| `ohje` | p | kentän ohjeteksti, kentän alla |
| `ryhma` | fieldset | legend + useampi `valinta` |
| `valinta` | label | yksi radio tai checkbox + teksti |
| `#laheta` | button | – |
| `#viesti` | p | tyhjä, JS kirjoittaa tähän palautteen |

Kenttien id:t käyttäjätarinoiden mukaan: input `#nimi`, `#email`, `#ika`, select `#pudotus`, labelit `#nimisyotto`, `#emailsyotto`, `#ikasyotot`.

## Valitsimet, joihin CSS voi luottaa
`.sivu`, `#otsikko`, `#kuvaus`, `#kyselylomake`,
`.kentta label`, `.kentta input`, `.kentta select`, `.kentta textarea`, `.ohje`,
`.ryhma legend`, `.valinta input`, `#laheta`, `#laheta:hover`, `#viesti`

## HTML–JS-kytkentä
- CSS: `<link rel="stylesheet" href="css/styles.css">`
- JS: `<script src="js/script.js" defer></script>`
- Lomake: `<form id="kyselylomake" onsubmit="return tarkista()">`
- `tarkista()` palauttaa `false`, jos sähköposti on virheellinen.