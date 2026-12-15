# Egységes jelenléti ív (MP-JELENLETI-1.0): kitöltési és használati útmutató

Ez az útmutató az **egységes jelenléti ív** sablonhoz tartozik. A sablonban a munkáltató havonta rögzíti a dolgozók
munkaidejét, távolléteit és egyszeri tételeit (mozgóbér, prémium, előleg…). A kitöltött fájlból a bérszámfejtő a
**Bérimport** programmal közvetlenül elkészíti a Nexon bérprogram importfájljait, kézi átgépelés nélkül.

**Letöltés:** [Egyseges-jelenleti-iv-MP-JELENLETI-1.0.xlsx](Egyseges-jelenleti-iv-MP-JELENLETI-1.0.xlsx)
(a megnyíló oldalon jobb oldalt a **letöltés** ikon, vagy *Download raw file*).

**Tartalom**

1. [Röviden: mi a teendő havonta?](#1-röviden-mi-a-teendő-havonta)
2. [Mi kell a kitöltéshez?](#2-mi-kell-a-kitöltéshez)
3. [A sablon felépítése](#3-a-sablon-felépítése)
4. [Kitöltés lépésről lépésre](#4-kitöltés-lépésről-lépésre)
5. [Kódok](#5-kódok)
6. [Példák](#6-példák)
7. [Nyomtatás és aláírás](#7-nyomtatás-és-aláírás)
8. [Visszaküldés](#8-visszaküldés)
9. [Mit ne csinálj a sablonnal?](#9-mit-ne-csinálj-a-sablonnal)
10. [Gyakori kérdések](#10-gyakori-kérdések)
11. [A bérszámfejtő irodának: a sablon kiadása az ügyfélnek](#11-a-bérszámfejtő-irodának-a-sablon-kiadása-az-ügyfélnek)

---

## 1. Röviden: mi a teendő havonta?

1. Mentsd el a sablont új néven, például `Jelenléti 2027-01 Minta Kft.xlsx`.
2. **Beállítások** lap: munkáltató neve, adószáma, év, hónap.
3. **Dolgozók** lap: dolgozónként egy sor.
4. **D01, D02, …** lapok: napról napra az érkezés, a távozás, a távollét.
5. **Havi tételek** lap: mozgóbér, prémium, előleg és a többi egyszeri tétel.
6. Nyomtasd ki a dolgozói lapokat, írasd alá, és küldd vissza a **kitöltött Excel-fájlt** a bérszámfejtőnek.

A **sárga cellákat** kell kitölteni. Minden más cella zárolt: azokat a sablon magától számolja.

---

## 2. Mi kell a kitöltéshez?

- **Microsoft Excel** (Windows vagy Mac, 2016 vagy újabb, illetve Microsoft 365). A LibreOffice és a Google Táblázatok
  megnyitja, de a legördülő listák és a figyelmeztető színek ott nem mindig működnek, ezért Excelt javaslunk.
- A dolgozók adatai: név, adóazonosító jel, napi munkaidő, és ha jár, a munkába járás távolsága (km/nap).
- A hónap munkaidő-adatai (érkezés, távozás, távollétek).

---

## 3. A sablon felépítése

| Lap | Mire való? |
|---|---|
| **Kitöltési útmutató** | Rövid útmutató a fájlon belül. |
| **Beállítások** | Munkáltató neve, adószáma, év, hónap; a munkanaptár (ünnepek, áthelyezett napok). |
| **Kódok** | A távollét kódok és a munkarend kódok listája. Csak tájékoztatás, nem kell kitölteni. |
| **Dolgozók** | Dolgozónként egy sor. Legfeljebb 150 fő. |
| **Havi tételek** | Egyszeri kifizetések és levonások dolgozónként, forintban. |
| **D01, D02, … D40** | Dolgozónként egy havi munkaidő-nyilvántartás. A D01 az 1. sorszámú dolgozóé, a D02 a 2.-é, és így tovább. |

A sablonban 40 dolgozói lap van. Ha 40-nél több dolgozód van, kérj nagyobb sablont a bérszámfejtőtől.

---

## 4. Kitöltés lépésről lépésre

### 4.1 Beállítások lap

| Cella | Mit írj be? |
|---|---|
| Munkáltató neve | A cég teljes neve. |
| Munkáltató adószáma | Például `12345678-2-08`. |
| Év | Például `2027`. |
| Hónap (1–12) | Számmal, például januárhoz `1`. |
| Sablonverzió | **Ne írd át!** A Bérimport csak az `MP-JELENLETI-1.0` verziót fogadja el. |

**Munkanaptár.** A munkaszüneti napok (Mt. 102. §) be vannak építve. Az áthelyezett munkanapok és pihenőnapok 2026-ra
ki vannak töltve; **2027-től** a tárgyévi rendelet szerinti áthelyezett napokat a sárga cellákba kell beírni
(dátumként, például `2027.01.10.`). Ha nem tudod, melyik nap az, kérdezd a bérszámfejtőt.

### 4.2 Dolgozók lap

Dolgozónként **egy sor**. A sorszám köti össze a dolgozót a saját lapjával: az 1. sor dolgozója a **D01** lapon
szerepel, a 2. soré a **D02** lapon.

| Oszlop | Mit írj be? |
|---|---|
| Név | A dolgozó teljes neve, mindig ugyanúgy írva (hónapról hónapra is). |
| Adóazonosító jel | 10 számjegy, 8-cal kezdődik. Szóköz és kötőjel nélkül. A cella szól, ha formailag hibás. |
| Egység / részleg | Nem kötelező, például `Gyártás`, `Raktár`. |
| Napi munkaidő (óra) | Például `8`, részmunkaidőnél `4` vagy `6`. |
| Munkába járás (km/nap) | Csak ha a dolgozó saját autóval jár be és költségtérítés jár: az egy napra elszámolható km. |
| Jogviszony kezdete | Ha a dolgozó a hónap közben lépett be: a belépés napja. |
| Jogviszony vége | Ha a dolgozó a hónap közben lépett ki: az utolsó munkaviszonyban töltött nap. |

**Fontos:** ha egy dolgozó kilép, ne töröld a sorát a következő hónapban sem úgy, hogy a többiek feljebb csússzanak.
A legegyszerűbb, ha minden hónapban ugyanabban a sorrendben szerepelnek a dolgozók; a kilépett dolgozó sorát a
következő hónapban hagyd üresen, vagy írj a helyére új belépőt.

### 4.3 Dolgozói lapok (D01, D02, …)

A fejléc (munkáltató, időszak, név, adóazonosító, egység, napi munkaidő) magától kitöltődik a Beállítások és a
Dolgozók lapról. A **Dátum**, a **Nap** és a **Naptár** oszlop is magától töltődik.

Minden napra töltsd ki, ami igaz:

| Oszlop | Mit írj be? |
|---|---|
| **Munkarend** | Csak akkor, ha a dolgozó beosztása eltér a naptártól. `M` = ledolgozandó nap (például hétvégi műszak), `P` = pihenőnap (például hétköznapi szabadnap a beosztás szerint), `Ü` = fizetett ünnep. Üresen a Naptár oszlop érvényes. |
| **Érkezés** | Óra:perc, például `6:00`. |
| **Távozás** | Óra:perc, például `14:00`. Éjszakai műszaknál a távozás lehet kisebb, mint az érkezés (például `22:00` → `6:00`): a sablon helyesen számol. |
| **Ledolg. óra** | Magától számolódik (távozás − érkezés). Nem kell beírni. |
| **Rendkív. munkaidő (óra)** | A beosztáson felül teljesített órák (túlóra), például `2`. |
| **Távollét kód** | Csak a legördülő listából, például `SZ` szabadság, `B` betegszabadság. Lásd az [5. pontot](#5-kódok). |
| **Saját gk** | `I`, ha a dolgozó aznap saját gépkocsival járt be (munkába járás költségtérítéshez). |
| **Megjegyzés** | Bármi, amit a bérszámfejtőnek tudnia kell, például „orvosi igazolás csatolva”. |

Szabályok, amelyekre a sablon is figyelmeztet:

- Egy napra **vagy** munkaidő (érkezés és távozás), **vagy** távollét kód kerüljön, a kettő együtt nem. Ilyenkor a
  cella **pirosra vált**.
- Ha csak az érkezés vagy csak a távozás van kitöltve, a cella szintén pirosra vált.
- Pihenőnapon, ünnepen nem kell semmit írni, ha a dolgozó nem dolgozott.
- A lap alján az összesítő sor (ledolgozott órák, rendkívüli munkaidő, távollétek, saját gépkocsis napok) magától
  számolódik.

### 4.4 Havi tételek lap

A név és az adóazonosító magától jön a Dolgozók lapról. Dolgozónként forintban, kerekítve:

| Oszlop | Mit jelent? |
|---|---|
| Mozgóbér | A havi teljesítmény- vagy mozgóbér összege. |
| Egyéb pótlék | Ami más oszlopba nem fér. A Megjegyzésbe írd, mi ez. |
| Prémium | Prémium, jutalom. |
| 13. havi | 13. havi bér. |
| Fizetési előleg | A hónapban kifizetett előleg (levonandó). |
| Kölcsöntörlesztés | A munkáltatói kölcsön havi törlesztése (levonandó). |
| Megjegyzés | Magyarázat a tételekhez. |

Ahol nincs tétel, hagyd üresen (nem kell nullát írni).

---

## 5. Kódok

**Távollét kódok** (a Távollét kód oszlop legördülő listája):

| Kód | Jelentés |
|---|---|
| `SZ` | Szabadság |
| `B` | Betegszabadság |
| `TP` | Táppénz (keresőképtelenség) |
| `MB` | Munkabaleset miatti keresőképtelenség |
| `FN` | Fizetés nélküli szabadság |
| `RSZ` | Rendkívüli szabadság (például haláleset, házasságkötés) |
| `ASZ` | Apaszabadság |
| `FT` | Egyéb fizetett távollét |
| `IN` | Igazolatlan távollét |

**Munkarend kódok** (a Munkarend oszlop): `M` = ledolgozandó nap, `P` = pihenőnap, `Ü` = fizetett ünnep (hétköznapra
eső munkaszüneti nap). A hétvégére eső munkaszüneti nap `P`.

**Saját gk:** `I` = igen. Üresen: nem.

---

## 6. Példák

| Helyzet | Munkarend | Érkezés | Távozás | Rendkív. | Távollét | Saját gk |
|---|---|---|---|---|---|---|
| Szokásos nappalos nap | | 6:00 | 14:00 | | | I |
| Délutáni műszak | | 14:00 | 22:00 | | | |
| Éjszakai műszak (éjfélen át) | | 22:00 | 6:00 | | | |
| Nap 2 óra túlórával | | 6:00 | 16:00 | 2 | | |
| Szabadság | | | | | SZ | |
| Betegszabadság | | | | | B | |
| Szombati munkanap beosztás szerint | M | 6:00 | 14:00 | | | |
| Hétköznapi pihenőnap beosztás szerint | P | | | | | |

---

## 7. Nyomtatás és aláírás

- Minden dolgozói lap **egy álló A4-es oldalra** nyomtatódik, a fejléccel és az összesítő sorral együtt.
- Nyomtatás: nyisd meg a dolgozó lapját → **Fájl → Nyomtatás**. Több lapot egyszerre: tartsd lenyomva a **Ctrl**
  (Macen **Cmd**) billentyűt, kattints a lapfülekre (D01, D02, …), majd nyomtass.
- A lap alján aláírási hely van: **Munkavállaló aláírása** és **Munkáltató / munkahelyi vezető aláírása**, dátummal.
  A munkavállaló aláírásával igazolja, hogy a nyilvántartás a ténylegesen teljesített munkaidőt tartalmazza.
- Az aláírt papírt **a munkáltató őrzi meg** (a munkaidő-nyilvántartás a munkáltató kötelezettsége, Mt. 134. §).

---

## 8. Visszaküldés

- A bérszámfejtőnek **a kitöltött Excel-fájlt** küldd vissza (`.xlsx`), ne szkennelt PDF-et vagy fényképet: a
  program csak az Excelt tudja beolvasni.
- A fájlt a megbeszélt módon küldd: a megosztott mappába tedd, vagy e-mailben csatold.
- Ha a bérszámfejtő hiánylistát vagy **megjelölt Excel-fájlt** küld vissza (a hibás cellák pirosak, a kérdésesek
  sárgák, a fájl elején egy „Hibák” lap sorolja fel őket), javítsd a fájlban, és **ugyanazzal a fájlnévvel** küldd
  vissza.

---

## 9. Mit ne csinálj a sablonnal?

A Bérimport a sablon szerkezete alapján olvassa be az adatokat. Ha a szerkezet megváltozik, a fájlt nem tudja
feldolgozni. Ezért:

- **ne** nevezd át, ne töröld és ne szúrd be a lapokat;
- **ne** szúrj be és ne törölj oszlopot vagy sort;
- **ne** írd át a Sablonverzió cellát;
- **ne** oldd fel a lapvédelmet, és ne írj a zárolt (nem sárga) cellákba;
- **ne** másold át az adatokat egy régi vagy saját táblába; mindig ezt a sablont használd;
- **ne** tedd jelszóval védetté a fájlt.

Ha valamire nincs hely a sablonban, írd a **Megjegyzés** oszlopba, vagy szólj a bérszámfejtőnek.

---

## 10. Gyakori kérdések

**Pirosra vált egy cella. Mit rontottam el?**
Valószínűleg ugyanarra a napra munkaidőt és távollét kódot is írtál, vagy csak az érkezést vagy csak a távozást.
Javítsd, és a szín eltűnik.

**Nem tudok beírni egy cellába.**
Az a cella zárolt, mert a sablon számolja (például a ledolgozott órát), vagy fejléc. Csak a sárga cellákba lehet írni.

**Nincs a listában a távollét, ami nekem kell.**
Válaszd az `FT` (egyéb fizetett távollét) kódot, és a Megjegyzésbe írd, mi volt az. Ha gyakran előfordul, szólj a
bérszámfejtőnek.

**A dolgozó a hónap közepén lépett be vagy ki.**
A Dolgozók lapon töltsd ki a Jogviszony kezdete, illetve vége oszlopot. A jogviszonyon kívüli napokra ne írj semmit.

**Hogyan kezdjem a következő hónapot?**
Mentsd el az előző havi kitöltött fájlt új néven, írd át a Beállítások lapon a hónapot, és töröld a dolgozói lapokon
az előző hónap érkezés, távozás, rendkívüli munkaidő, távollét és saját gk adatait, valamint a Havi tételeket. A
Dolgozók lap maradhat. Ha bizonytalan vagy, kezdj inkább üres sablonból.

**Mi a munkaközi szünettel?**
A sablon a ledolgozott órát távozás − érkezés alapján számolja, a szünetet nem vonja le. Ha nálatok le kell vonni,
egyeztess a bérszámfejtővel.

**Készenlétet hova írjam?**
A sablonban nincs készenléti oszlop. Ha nálatok van készenlét, egyeztess a bérszámfejtővel.

**Megnyitáskor az Excel „Védett nézet”-et ír.**
Kattints a sárga sávban a **Szerkesztés engedélyezése** gombra.

---

## 11. A bérszámfejtő irodának: a sablon kiadása az ügyfélnek

1. Töltsd le a sablont innen, és küldd el az ügyfélnek ezzel az útmutatóval együtt (a link:
   `https://github.com/molnar-iroda/berimport-kiadasok/blob/main/sablon/KITOLTESI-UTMUTATO.md`).
2. Ha akarod, előre töltsd ki a Beállítások lapon a munkáltató nevét és adószámát, és a Dolgozók lapot, majd így
   küldd ki. A szerkezetet ne módosítsd.
3. Beszéljétek meg, hová küldi vissza az ügyfél a fájlt (megosztott mappa vagy e-mail). Ha a Bérimport asztali
   programban mappafigyelést állítasz be erre a mappára, a program a beérkező fájlt magától ellenőrzi.
4. Az első hónapban nézd át együtt az ügyféllel a kitöltést: a Bérimport hiánylistája és a megjelölt Excel-fájl
   ebben sokat segít.
5. Ha az ügyfélnél olyan adat van, amelyre a sablonban nincs hely (például készenlét vagy levonandó munkaközi
   szünet), új sablonverzió kell: szólj a program fejlesztőjének.

A sablon üres: nem tartalmaz személyes adatot. A kitöltött sablon viszont igen, ezért azt ide, ebbe a nyilvános
tárolóba **soha ne töltsd fel**, és hibajegyhez se csatold.
