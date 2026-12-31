# prikljucki

Za vsako stavbo pove, katero tehnologijo ponuja Telemach in kaj ponujajo drugi operaterji. Iz tega nastaneta stolpca TEHNOLOGIJA in AKOS v končni tabeli.

Del projekta **Naslovi z zemljevida v Google Sheets** pri predmetu PRPO 2026/27.

> **Stanje (31. 12. 2026):** storitev je v pripravi, kode še ni. API, pravila, uvoz in zgradba spodaj opisujejo načrtovano delovanje.

## Storitve in lastništvo

| Storitev | Kaj dela | Vrata | Lastnik |
|---|---|---|---|
| `naslovi` | uvozi register naslovov, vrne hiše in bloke v pravokotniku | 8081 | Gašper |
| `obmocja` | shrani lik, poišče naslove v njem, hrani izbor | 8082 | Nejc |
| **`prikljucki`** | za stavbo pove, kaj ponujajo Telemach in drugi operaterji | 8083 | Nejc |
| `izvozi` | iz izbranih naslovov naredi vrstice in Google tabelo | 8084 | Gašper |

Vsak PR pregleda in odobri drugi član ekipe.

## API

| Operacija | Odgovor |
|---|---|
| `GET /v1/tehnologije?stavba=…&stavba=…` | en zapis za vsako vprašano stavbo v enakem vrstnem redu, največ 100 na klic |
| `GET /v1/prikljucki/{stavba}` | vsi operaterji in tehnologije v stavbi, prazen seznam, če podatkov ni |
| `POST /v1/uvozi` | začne uvoz občine v ozadju: 202 z glavo `Location`, 409, če uvoz te občine že teče |
| `GET /v1/uvozi` in `GET /v1/uvozi/{id}` | seznam in stanje uvozov |

Napake so v obliki `application/problem+json` (RFC 9457). Neveljaven vnos vrne 422 z vsemi napakami v polju `errors`, neobstoječ uvoz pa 404.

## Pravila

- **TEHNOLOGIJA** je najboljša Telemachova možnost, optika pred koaksom. Če je ni, velja `TM: FWA`.
- **AKOS** za vsakega drugega operaterja pokaže najboljšo tehnologijo, optiko pred koaksom.
- Brezžični dostop (`FWA`) pokaže samo, če noben drugi operater nima optike ali koaksa. Bakra in vrste `DRUGO` ne pokaže nikoli. Če ni ničesar, je vrednost `null`.
- Operaterje loči z vejico, vedno v vrstnem redu TS, T2, A1, nato ostali po abecedi.
- Operaterja prepozna po začetku imena v registru, neznanega izpiše z imenom iz registra.

| Ime v registru | Oznaka |
|---|---|
| Telemach | TM |
| TELEKOM SLOVENIJE | TS |
| T - 2 | T2 |
| A1 Slovenija | A1 |

Primera iz registra (24. 12. 2026) in privzeta vrednost:

| Stavba | TEHNOLOGIJA | AKOS |
|---|---|---|
| 100200000253292425 (Ulica Dušana Kvedra 24, Šentjur) | TM: OPTIKA | TS: OPTIKA |
| 100200000257737474 (Polje, cesta VI 2, Ljubljana) | TM: COAX | T2: OPTIKA |
| stavba brez zapisov | TM: FWA | `null` |

Kako se sestavi AKOS:

| Drugi operaterji v stavbi | AKOS |
|---|---|
| TS optika in koaks | TS: OPTIKA |
| T2 koaks, TS optika | TS: OPTIKA, T2: COAX |
| TS optika, A1 brezžično | TS: OPTIKA |
| TS baker, A1 brezžično | A1: FWA |
| samo TS baker | `null` |

## Uvoz iz GURS

1. Sloj `SI.GURS.RN:REGISTER_NASLOVOV` vrne stavbe izbrane občine.
2. Sloj `SI.GURS.KGI:STAVBA_MAX_MIN_OPT_UPRAVLJAVCA` za te stavbe, po 100 na klic, vrne operaterja in vrsto priključka (1 optika, 2 koaks, 3 baker, 4 brezžično).
3. Prenos teče zunaj transakcije, nato storitev podatke občine zamenja v eni transakciji. Če vpis pade, ostanejo stari podatki.

Tehnologije storitev bere iz svoje baze, zato GURS potrebuje samo ob uvozu.

## Build in test

Koda še ni dodana. Ko bo ogrodje v `main`, bo veljalo:

```bash
./mvnw verify                              # gradnja in vsi testi
./mvnw install -DskipTests                 # pred prvim lokalnim zagonom
./mvnw quarkus:dev -pl :prikljucki-api     # zagon na http://localhost:8083
```

Potrebujete Javo 25, Git in zagnan Docker. PostgreSQL se v razvoju in testih zažene sam (Dev Services).

## Zgradba

| Modul | Vsebina |
|---|---|
| `prikljucki-api` | viri REST, preslikave napak, pogodba OpenAPI, zagon |
| `prikljucki-services` | pravila, domenski model, vmesniki DAO |
| `prikljucki-persistence` | entitete, Panache, migracije Liquibase (tabeli `prikljucek` in `uvoz`) |

## Dokumentacija

Dokumentacija za ves sistem je v repozitoriju `obmocja`:

- [ADR-001: razdelitev na štiri storitve](https://github.com/PRPOProjekt/obmocja/blob/main/docs/adr/ADR-001-razdelitev-na-storitve.md)
- [C4 kontekst](https://github.com/PRPOProjekt/obmocja/blob/main/docs/c4-kontekst.md)
- [C4 vsebniki](https://github.com/PRPOProjekt/obmocja/blob/main/docs/c4-vsebniki.md)

## Vir podatkov

Geodetska uprava Republike Slovenije, Register naslovov in Zbirka gospodarske javne infrastrukture, 24. 12. 2026, CC BY 4.0.