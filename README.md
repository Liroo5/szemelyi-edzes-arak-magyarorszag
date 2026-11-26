# Személyi edzés árak Magyarországon (2026) — nyílt adat

Mennyibe kerül ma egy személyi edzés, és hol keresnek a legtöbben személyi edzőt? Ebben a tárban két kis, ellenőrizhető
adattábla van, szabadon felhasználható formában.

Az adatokat az [aszemélyiedző](https://www.aszemelyiedzo.com) gyűjtötte (weboldal személyi edzőknek, online
időpontfoglalással és bankkártyás fizetéssel). A teljes elemzés, soronkénti forrásokkal:

- **Árak:** [Személyi edző árak 2026 — 33 nyilvános árlista](https://www.aszemelyiedzo.com/edzoknek/szemelyi-edzo-arak)
- **Keresések:** [Hol keresnek személyi edzőt? Adatok 22 városra](https://www.aszemelyiedzo.com/edzoknek/szemelyi-edzo-keresesek-varosonkent)

## Röviden számokban

| Mutató | Érték |
|---|---|
| Budapest, egy alkalom (10 ár) | medián **11 100 Ft**, 7 000 és 22 000 Ft között |
| Vidék, egy alkalom (21 ár, 11 település) | medián **6 400 Ft**, 3 750 és 10 000 Ft között |
| 10 alkalmas bérlet (11 bérlet) | alkalmanként mediánban kb. **15%-kal** olcsóbb az egyszeri árnál (0 és 27% között) |
| Páros edzés, fejenként (11 ár) | medián Budapesten **8 250 Ft**, vidéken **5 500 Ft**; az ugyanott kiírt egyéni árnál mediánban kb. **26%-kal** kevesebb (6 és 33% között, 10 árlista) |
| Kiscsoportos (3–4 fős) személyi edzés, fejenként (6 ár) | medián **4 500 Ft**, 3 500 és 7 000 Ft között |
| „személyi edző” keresés, országosan | havonta átlagosan kb. 1300, januárban kb. 1600 (+23%) |
| A legtöbb városneves keresés | Budapest 260, Debrecen 140, Székesfehérvár 140 havonta |

## A fájlok

### `szemelyi-edzes-arak-2026-11.csv`

33 nyilvános magyar árlista egy-egy sora (személyi edzők és edzőtermek saját oldaláról), 2026. november 6-án az élő
oldalon ellenőrizve, **2026. november 26-án újraellenőrizve** (30 egyalkalmas ár változatlan, 1 emelkedett; ekkor
kerültek be a páros, a kiscsoportos és az online árak — csak ahol az oldal kiírja).

| Oszlop | Jelentés |
|---|---|
| `hely` | település, Budapesten kerülettel |
| `budapest` | igen / nem |
| `egy_alkalom_ft` | egy egyéni alkalom ára forintban (ha az oldal nem írja másként, 60 perc); üres, ha az oldal csak ársávot ad |
| `ar_sav` | az oldalon megadott ársáv, ha nincs egyetlen ár (a mediánba nem számít bele) |
| `berlet_alkalom` | a bérlet alkalmainak száma |
| `berlet_alkalmankent_ft` | a bérlet egy alkalomra jutó ára |
| `berlet_kedvezmeny_szazalek` | a bérlet kedvezménye az egyszeri árhoz képest |
| `ar_datuma` | amit az oldal az ár érvényességéről ír (üres, ha semmit) |
| `megjegyzes` | pl. az alkalom hossza, ha nem 60 perc |
| `masodlagos_forras` | igen, ha az ár nem az edző saját oldaláról, hanem stúdiókereső oldalról való |
| `paros_fejenkent_ft` | páros edzés egy főre jutó ára; ha az oldal a két fő közös árát írja ki, annak a fele; üres, ha nincs kiírva vagy nem egyértelmű |
| `paros_megjegyzes` | a kétfős ár, vagy miért nem egyértelmű / nem összevethető |
| `kiscsoport_fejenkent_ft` | kiscsoportos (jellemzően 3–4 fős) személyi edzés egy főre jutó ára |
| `kiscsoport_megjegyzes` | a létszám, ahogy az oldal írja |
| `online_alkalom_ft` | egy élő, online alkalom ára |
| `online_havi_ft` | online edzés havi díja, ahol az oldal így adja meg |

Az edzők és termek neve, valamint a forrásoldalak címe ebben a fájlban szándékosan nem szerepel; soronként a
[cikk táblázatában](https://www.aszemelyiedzo.com/edzoknek/szemelyi-edzo-arak) ellenőrizhetők.

### `szemelyi-edzo-keresesek-varosonkent.csv`

A „személyi edző + városnév” keresések havi száma 22 magyar városra.

| Oszlop | Jelentés |
|---|---|
| `varos` | a város |
| `kulcsszo` | a vizsgált keresőkifejezés |
| `havi_atlag_kereses` | havi átlagos keresésszám (2025. október – 2026. szeptember) |
| `januari_kereses` | a januári keresésszám |
| `nehezseg` | kulcsszó-nehézség, 0–100 (mennyire nehéz a Google első oldalára kerülni) |

Forrás: Google Ads-alapú becslés a DataForSEO-n keresztül, Magyarország, magyar nyelv; lekérdezve 2026. november 6-án.
A kis számok kerekített becslések.

## Módszer és korlátok

- Ez nem reprezentatív felmérés: azok az edzők szerepelnek, akik nyilvánosan kiírják az árukat.
- Medián: a sorba rendezett árak közepe. Egy-két kiugró ár nem húzza el, ezért jobb mutató az átlagnál.
- Kimaradt az az oldal, amelynek az árát csak keresési kivonatból láttuk, a lejárt dátumú árlisták, és ahol nem volt
  egyalkalmas ár.
- Ahol az oldal nem ad dátumot, az ár régebbi is lehet.

## Felhasználás

Az adatok a forrás megjelölésével szabadon felhasználhatók
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.hu)). Hivatkozás:

> Forrás: aszemélyiedző — Személyi edző árak 2026, https://www.aszemelyiedzo.com/edzoknek/szemelyi-edzo-arak

Hibát találtál, vagy van nyilvános árlistád, ami hiányzik? Nyiss egy hibajegyet (Issues) ebben a tárban.

---

*English summary:* open data on personal training prices in Hungary (33 public price lists, re-verified on 26 November 2026: median
HUF 11,100 per session in Budapest, HUF 6,400 elsewhere; pair, small-group and online prices where published) and monthly Google search demand for personal trainers in 22
Hungarian cities. Collected by [aszemélyiedző](https://www.aszemelyiedzo.com). CC BY 4.0.
