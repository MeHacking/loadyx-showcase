<div align="center">

<img src="screenshots/logo.svg" width="72" alt="loadyx">

# loadyx

**Sistem za planiranje utovara i ruta u drumskom transportu robe.**

<sub>Javni prikaz projekta. Izvorni kod je u privatnom repozitorijumu.</sub>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

<img src="screenshots/teget/02-portal-pocetna.png" width="860" alt="Početna strana portala">

</div>

## O projektu

loadyx je veb platforma za transportne i špediterske firme. Objedinjuje dva zadatka svakodnevnog
planiranja, **raspored robe u tovarnom prostoru** i **dodelu pošiljki vozilima sa redosledom
stanica**, u jedan sistem sa zajedničkom prijavom, korisnicima i podacima.

| | |
|---|---|
| **smartLoad+** | Optimizacija rasporeda robe u kamionu: LDM, popunjenost, nosivost, 2D i 3D prikaz, ručna korekcija rasporeda. |
| **RCVA** | Dodela pošiljki vozilima i planiranje ruta: kilometraže po putu, mapa ruta, 3D prikaz vozila, PDF dokumentacija za vozača. |
| **Portal** | Prijava i uloge, firme i korisnici, nalozi, adresar partnera, istorija cena, interne poruke, red optimizacija. |

Moduli su povezani: raspored izračunat u smartLoad+ prosleđuje se kroz inbox u RCVA, gde zamenjuje
procenjene mere pošiljke stvarnim. Sve optimizacije se izvršavaju na serveru, kroz zajednički red
poslova, nezavisno od računara korisnika.

## Snimci ekrana

<table>
  <tr>
    <td><img src="screenshots/teget/05-smartload-3d.png" alt="smartLoad+ 3D raspored"></td>
    <td><img src="screenshots/teget/08-rcva-mapa.png" alt="RCVA mapa ruta"></td>
  </tr>
  <tr>
    <td align="center"><sub>smartLoad+: raspored u 3D-u</sub></td>
    <td align="center"><sub>RCVA: rute na mapi</sub></td>
  </tr>
  <tr>
    <td><img src="screenshots/teget/07-rcva-rute.png" alt="RCVA kamioni i rute"></td>
    <td><img src="screenshots/teget/09-rcva-3d.png" alt="RCVA kamion sa rasporedom"></td>
  </tr>
  <tr>
    <td align="center"><sub>RCVA: kamioni i rute</sub></td>
    <td align="center"><sub>RCVA: kamion sa rasporedom iz smartLoad+</sub></td>
  </tr>
</table>

<details>
<summary><b>Ostali ekrani</b></summary>
<br>

| | |
|---|---|
| ![](screenshots/teget/01-prijava.png) | ![](screenshots/teget/04-smartload-rezultat.png) |
| ![](screenshots/teget/06-rcva-pregled.png) | ![](screenshots/teget/10-rcva-inbox-raspored.png) |
| ![](screenshots/teget/11-portal-nalozi.png) | ![](screenshots/teget/12-portal-firme-u-srbiji.png) |
| ![](screenshots/teget/13-portal-istorijske-cene.png) | ![](screenshots/teget/14-admin-firme-i-korisnici.png) |

</details>

<details>
<summary><b>Tamna tema (Grafit)</b></summary>
<br>

| | |
|---|---|
| ![](screenshots/grafit/02-portal-pocetna.png) | ![](screenshots/grafit/05-smartload-3d.png) |
| ![](screenshots/grafit/07-rcva-rute.png) | ![](screenshots/grafit/08-rcva-mapa.png) |

</details>

<sub>Prikazani podaci su izmišljeni i služe samo za demonstraciju.</sub>

## Autori

- [MeHacking](https://github.com/MeHacking)
- [Luka7420](https://github.com/Luka7420)

Razvoj je počeo u januaru 2026. Autori su definisali zahteve, domensku logiku, arhitekturu i
izgled sistema i pregledali svaku izmenu; implementacija i testovi su većim delom pisani uz
**Claude Code** (Anthropic) kao alat za razvoj. Commit-i nastali uz njega označeni su sa
`Co-Authored-By: Claude`.

Serverski deo smartLoad+ zasnovan je na biblioteci otvorenog koda
[XFLP](https://github.com/hschneid/xflp) (Holger Schneider, MIT licenca).
