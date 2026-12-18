# Bérimport – telepítők, sablon és felhasználói leírás

A **Bérimport** asztali program (Windows, Mac) az ügyfelektől kapott Excel-jelenléti ívekből elkészíti a
**nexONBÉR általános importálójába** azonnal betölthető fájlokat. Közben minden hibát és hiányt jelez, a
felhasználó pedig egyenként dönt róluk.

Ebben a tárolóban a program **telepítői**, az ügyfeleknek szóló **egységes jelenléti ív sablon** és ez a leírás van.
**Forráskód és adat nincs itt.**

<p align="center">
  <a href="https://github.com/molnar-iroda/berimport-kiadasok/releases/download/v0.3.0/Berimport-telepito-0.3.0.exe"><img src="kepek/gomb-windows.svg" alt="Letöltés Windowsra (legfrissebb verzió)" width="380"></a>
  &nbsp;
  <a href="https://github.com/molnar-iroda/berimport-kiadasok/releases/download/v0.3.0/Berimport-0.3.0-mac-arm64.dmg"><img src="kepek/gomb-mac.svg" alt="Letöltés Macre (legfrissebb verzió)" width="380"></a>
</p>

<p align="center">
  Régebbi, Intel-processzoros Mac: <a href="https://github.com/molnar-iroda/berimport-kiadasok/releases/download/v0.3.0/Berimport-0.3.0-mac-x64.dmg">letöltés Intel Macre</a> ·
  <a href="https://github.com/molnar-iroda/berimport-kiadasok/releases/latest">minden fájl és a változások</a>
</p>

> **[Jelenléti ív sablon](sablon/Egyseges-jelenleti-iv-MP-JELENLETI-1.0.xlsx)** ·
> **[A sablon kitöltési útmutatója](sablon/KITOLTESI-UTMUTATO.md)**

**Tartalom**

- [Mi a Bérimport?](#mi-a-bérimport)
- [Letöltés](#letöltés)
- [Rendszerkövetelmények](#rendszerkövetelmények)
- [Telepítés Windowsra](#telepítés-windowsra)
- [Telepítés Macre](#telepítés-macre)
- [Az egységes jelenléti ív sablon](#az-egységes-jelenléti-ív-sablon)
- [Első indítás és a kezdőképernyő](#első-indítás-és-a-kezdőképernyő)
- [Az ügyfél beállítása (egyszer)](#az-ügyfél-beállítása-egyszer)
- [A havi munka négy lépése](#a-havi-munka-négy-lépése)
- [Mit jelentenek a jelzések?](#mit-jelentenek-a-jelzések)
- [Betöltés a Nexonba](#betöltés-a-nexonba)
- [Ha az ügyfél javított fájlt küld](#ha-az-ügyfél-javított-fájlt-küld)
- [Mit jegyez meg a program?](#mit-jegyez-meg-a-program)
- [Automatikus ellenőrzés (mappafigyelés)](#automatikus-ellenőrzés-mappafigyelés)
- [Frissítés](#frissítés)
- [Biztonsági mentés, másik gép](#biztonsági-mentés-másik-gép)
- [Adatvédelem](#adatvédelem)
- [Gyakori kérdések, hibaelhárítás](#gyakori-kérdések-hibaelhárítás)
- [Eltávolítás](#eltávolítás)
- [Funkciók röviden](#funkciók-röviden)
- [Verziók](#verziók)
- [Erről a tárolóról](#erről-a-tárolóról)

---

## Mi a Bérimport?

Az ügyfelek havonta Excel-táblákat küldenek: jelenléti ívet, néha mozgóbér-összesítőt és munkába járás táblát.
A Bérimport ezekből elkészíti azokat a CSV-fájlokat, amelyeket a Nexon **Általános importálója** egy lépésben betölt.

- **Ellenőriz.** Ha valami hiányzik vagy furcsa (például nincs beírva, mikor ment haza valaki, vagy hibás egy
  adóazonosító), a program **jelzi**, és te döntöd el, mi legyen vele: javítod, elfogadod, vagy a dolgozót kihagyod.
  Magától semmit nem javít és semmit nem hagy ki.
- **Számol.** Ledolgozott órák (éjfélen átnyúló műszakkal is), műszak-, éjszakai és vasárnapi pótlék, rendkívüli
  munkaidő, munkába járás, mozgóbér, munkaidőkeret.
- **Kérdez helyetted.** Hiánylistát és levélszöveget készít az ügyfélnek, és visszaadja az ügyfél fájljait a hibás
  cellák megjelölésével.
- **Emlékszik.** Ügyfelenként megjegyzi a jóváhagyott adóazonosítókat és névváltozatokat, és szól, ha egy dolgozó
  órái szokatlanul megváltoztak, ha új dolgozó jelent meg, vagy ha valaki eltűnt.
- **Az adat nem hagyja el a gépet.** Nincs szerver, nincs feltöltés.

---

## Letöltés

A legegyszerűbb a lap tetején lévő két nagy gomb: mindig a legfrissebb telepítőt töltik le. A többi fájl
**[a legújabb kiadásnál](https://github.com/molnar-iroda/berimport-kiadasok/releases/latest)** van, a lap alján, az
*Assets* részben.

| Gép | Melyik fájl kell? |
|---|---|
| Windows 10 vagy 11 | `Berimport-telepito-<verzió>.exe` |
| Mac Apple-processzorral (M1, M2, M3, M4…) | `Berimport-<verzió>-mac-arm64.dmg` |
| Mac Intel-processzorral | `Berimport-<verzió>-mac-x64.dmg` |

Hogy milyen Maced van: bal felső Apple-menü () → **Erről a Macről** → a *Chip* vagy *Processzor* sor.

A többi fájlt (`.zip`, `.blockmap`, `latest.yml`, `latest-mac.yml`) nem kell letölteni, azokat a program a
frissítéshez használja.

Ha a böngésző (Edge, Chrome) a letöltéskor azt írja, hogy a fájl „nem gyakran letöltött”: kattints a letöltés
melletti **…** gombra → **Megtartás** → **Mindenképp megtartom**.

---

## Rendszerkövetelmények

| | |
|---|---|
| Windows | Windows 10 vagy 11, 64 bites. Rendszergazdai jog **nem** kell. |
| Mac | macOS 12 vagy újabb, Apple-processzoros vagy Intel gép. |
| Tárhely | kb. 300 MB |
| Internet | csak a frissítéshez (a GitHubra) |
| Nexon | nexONBÉR, Általános importáló |

## Telepítés Windowsra

1. Töltsd le a **`Berimport-telepito-….exe`** fájlt.
2. Kattints rá duplán.
3. Ha kék ablak jelenik meg **„A Windows megvédte a számítógépet”** felirattal:
   - kattints a **További információ** feliratra,
   - majd a **Futtatás mindenképp** gombra.

   (Ez azért jelenik meg, mert a program még nincs „aláírva” egy drága tanúsítvánnyal. A program biztonságos,
   a saját irodánk készítette.)
4. A telepítés magától lefut, rendszergazdai jelszó nem kell. A végén a program elindul.
5. Ezentúl az **Asztalon** lévő **Bérimport** ikonnal indítsd (a Start menüben is megtalálod).

## Telepítés Macre

1. Nézd meg, milyen géped van: bal felső **Apple-menü ()** → **Erről a Macről**.
   - Ha a *Chip* sorban **Apple M1/M2/M3/M4…** áll: töltsd le a **`…-mac-arm64.dmg`** fájlt.
   - Ha **Intel** áll: töltsd le a **`…-mac-x64.dmg`** fájlt.
2. Kattints duplán a letöltött `.dmg` fájlra. A megnyíló ablakban **húzd a Bérimport ikont az Alkalmazások
   (Applications) mappára**.
3. Nyisd meg az **Alkalmazások** mappát, és kattints duplán a **Bérimport**-ra.
4. Az első indításkor a Mac azt írja, hogy a programot **nem tudja ellenőrizni** („Apple could not verify…”).
   Ez azért van, mert a program még nincs az Apple-nél regisztrálva. Ilyenkor:
   - kattints a **Kész** (vagy **Mégse**) gombra,
   - nyisd meg: **Apple-menü ()** → **Rendszerbeállítások** → **Adatvédelem és biztonság**,
   - görgess le a **Biztonság** részig: ott látod, hogy *„A Bérimport le lett tiltva…”*,
   - kattints a **Megnyitás mindenképp** gombra, és add meg a Mac jelszavadat,
   - a megjelenő ablakban kattints a **Megnyitás** gombra.

   Ezt csak egyszer kell megcsinálni. (Régebbi macOS-en elég: jobb klikk a Bérimport ikonra → **Megnyitás** →
   **Megnyitás**.)
5. Tipp: hogy könnyen elérd, a Dockban jobb klikk a Bérimport ikonra → **Beállítások** → **Megtartás a Dockban**.

**Frissítés Macen:** amíg a program nincs Apple-aláírással ellátva, a Mac nem engedi, hogy a program saját magát
lecserélje. Ezért ha a program új verziót jelez és a **Frissítés** gombra kattintasz, a letöltési oldal nyílik meg:
töltsd le az új `.dmg`-t, és húzd a Bérimportot ismét az Alkalmazások mappára (**Csere**). A beállítások és az
ügyfelek megmaradnak.

Ha a Mac a fenti lépések után is azt írja, hogy a program **„sérült”**, nyisd meg a **Terminál** programot
(Alkalmazások → Segédprogramok), másold be ezt a sort, és nyomj Entert:

```bash
xattr -dr com.apple.quarantine /Applications/Bérimport.app
```

Ha ebben bizonytalan vagy, kérd meg a gépeket kezelő kollégát.

---

## Az egységes jelenléti ív sablon

Az ügyfelek eddig saját, egymástól eltérő táblákban küldték a jelenlétit. Az **egységes jelenléti ív**
(MP-JELENLETI-1.0) egy közös Excel-sablon, amelyet a Bérimport biztosan és hiba nélkül beolvas.

- **Letöltés:** [Egyseges-jelenleti-iv-MP-JELENLETI-1.0.xlsx](sablon/Egyseges-jelenleti-iv-MP-JELENLETI-1.0.xlsx)
- **Kitöltési és használati útmutató:** [sablon/KITOLTESI-UTMUTATO.md](sablon/KITOLTESI-UTMUTATO.md) – ezt küldd el
  az ügyfélnek a sablonnal együtt.

Mit tud a sablon?

- Lapok: Kitöltési útmutató, Beállítások, Kódok, Dolgozók (legfeljebb 150 fő), Havi tételek, és dolgozónként egy havi
  munkaidő-nyilvántartás (D01–D40).
- A dátum, a hét napja, a naptár szerinti besorolás (munkanap, pihenőnap, ünnep) és a ledolgozott óra magától
  számolódik, éjfélen átnyúló műszaknál is.
- Legördülő lista a távollét kódra, a munkarendre és a saját gépkocsira; a cella pirosra vált, ha egy napon munkaidő és
  távollét is szerepel, vagy hiányzik az érkezés vagy a távozás; az adóazonosító formáját is ellenőrzi.
- Csak a sárga cellák írhatók, a többi zárolt.
- Minden dolgozói lap egy álló A4-es oldalra nyomtatható, aláírási hellyel (Mt. 134. §).

A sablon **üres**, személyes adatot nem tartalmaz. Az ügyfél a kitöltött Excel-fájlt küldi vissza; azt a
Bérimportban a többi fájlhoz hasonlóan kell behúzni, a program **„Jelenléti (új sablon)”**-ként ismeri fel.
A program csak ezt a sablonverziót fogadja el: ha az ügyfél átírja a szerkezetét, a program szól.

---

## Első indítás és a kezdőképernyő

Kattints duplán a **Bérimport** ikonra (Windowson az Asztalon, Macen az Alkalmazások között).

Első indításkor a program megkérdezi a neved (ez kerül a döntési naplóba), és rövid bemutatót mutat. A bemutatót
később a fejléc **Súgó** gombjával, vagy a **Beállítások → Bemutató újra** gombbal bármikor megnézheted.

A kezdőképernyő az **Ügyfelek** oldal. Minden ügyfélnél látod:

- hol tart az aktuális hónap: *nincs elkezdve*, *folyamatban* vagy *kész*,
- mikor készült az utolsó Nexon-csomag,
- hány dolgozót ismer már a program (dolgozótörzs),
- melyek voltak a leggyakoribb hibák az ügyfél tábláiban.

Gombok egy ügyfélnél: **Megnyitás** (vagy **Folytatás**, ha félbehagytad), **Elölről** (új hónap kezdése tiszta
lappal), **Beállítások** (az ügyfél adatai). A lap tetején: **Új ügyfél**.

A program verziószáma a képernyő alján, kis betűvel látszik. Ha hibát jelentesz, ezt is írd meg.

## Az ügyfél beállítása (egyszer)

Ezt ügyfelenként **egyszer** kell megcsinálni. Ha bizonytalan vagy egy kódban, kérdezd a bérszámfejtési
csoportvezetőt: a rossz kód rossz importot jelent.

Kattints az **Új ügyfél** gombra, vagy egy meglévő ügyfélnél a **Beállítások** gombra. A lapok:

| Lap | Mit állítasz itt? |
|---|---|
| **Alapadatok** | Az ügyfél neve, a kapcsolattartó neve és e-mail-címe (ide nyílik meg a hiánylista-levél). |
| **Nexon-kódok** | Melyik távollét (szabadság, betegszabadság…) melyik Nexon-időadattípus, és melyik juttatás (műszakpótlék, éjszakai pótlék, mozgóbér, munkába járás…) melyik Nexon-kód. Ami üres, azt a program nem tudja átadni, és szólni fog érte. A *Dátum végén pont* kapcsoló a dátum formáját állítja (2026.10.01. vagy 2026.10.01). |
| **Pótlékszabályok** | Hogyan számolja a műszakpótlékot, az éjszakai és a vasárnapi pótlékot. Választható a törvény szerinti számítás (Mt. 141–142. §) vagy az ügyfél saját gyakorlata. Itt adhatók meg azok a dolgozók is, akiknek mindig jár műszakpótlék. |
| **Munkaidő és naptár** | Alapértelmezett napi munkaidő, a havi óraszám megengedett eltérése, áthelyezett munkanapok és pihenőnapok, további ünnepnapok. |
| **Dolgozótörzs** | A program által már megjegyzett dolgozók, adóazonosítók és névváltozatok. |
| **Előzmények és statisztika** | A korábbi hónapok, és hogy havonta milyen hibák voltak az ügyfél tábláiban. |
| **Mappafigyelés** | Melyik mappába érkeznek az ügyfél fájljai (lásd [Automatikus ellenőrzés](#automatikus-ellenőrzés-mappafigyelés)). |

A végén kattints a **Mentés** gombra. Az ügyfél beállításait a **Profil mentése fájlba** gombbal elmentheted, és
egy másik gépen a **Profil betöltése fájlból** gombbal betöltheted.

## A havi munka négy lépése

A kezdőképernyőn kattints az ügyfél **Megnyitás** gombjára. A képernyő tetején látod a négy lépést; a **Vissza**
gombbal bármikor visszaléphetsz. A munkád közben magától mentődik: ha bezárod a programot, legközelebb a
**Folytatás** gombbal ott folytatod, ahol abbahagytad.

### 1. lépés: Fájlok

Húzd be az ügyféltől kapott Excel-fájlokat az ablakba, vagy kattints az **Excel-fájlok** gombra. Ha minden fájl
egy mappában van, az **Egész mappa kiválasztása** gombbal egyszerre behúzhatod az egészet (a nem Excel-fájlokat a
program kihagyja).

A program minden fájlnál kiírja, minek ismerte fel:

- **Jelenléti (új sablon)** – az egységes jelenléti sablon (MP-JELENLETI),
- **Jelenléti (régi formátum)** – az ügyfél korábbi, saját jelenlétije,
- **Mozgóbér-összesítő**,
- **Munkába járás**,
- **Nem felismert** – ezt a fájlt a program nem használja. A többivel nyugodtan folytathatod.

Rossz fájlt az **Eltávolítás** gombbal veszel ki. Ha egyetlen jelenléti ív sincs a fájlok között, a program szól.

### 2. lépés: Ellenőrzés

Itt látod az összes jelzést. Mindegyiknél ott van, melyik dolgozóról és melyik napról szól, és mi a gond.
Fent a számlálók mutatják, hány nyitott hiba és figyelmeztetés van még. A jelzések négy fülön vannak:

- **Hibák:** ezzel így nem jó a Nexon-import, döntened kell róla;
- **Figyelmeztetések:** furcsa, érdemes megnézni, de lehet, hogy rendben van;
- **Eldöntött:** amiről már döntöttél, vagy amit kijavítottál; itt vonhatod vissza a döntést;
- **Tájékoztatás:** csak tudnivaló (például „az adóazonosítót a dolgozótörzsből vettem”).

Minden jelzésnél választhatsz:

| Gomb | Mi történik? |
|---|---|
| **Javaslat elfogadása** | Ha a program talált valószínű megoldást (például az adóazonosítót egy másik táblából), egy kattintással beírja. |
| **Javítom** | Beírod a helyes adatot (például a hiányzó távozási időt). A program újraszámol. Megjegyzést is írhatsz. |
| **Elfogadom** | Így marad, tudomásul veszed. Például ha telefonon megerősítették, hogy a 13 órás műszak valós. |
| **Dolgozó kihagyása** | A dolgozó ebben a hónapban nem kerül a Nexon-csomagba. Később visszavonható. |
| **Visszavonás** | Az előző döntésed visszavonása. |

Ha sok egyforma jelzés van (például 30 „üres munkanap”), a **Típus** szűrővel válaszd ki őket, és fogadd el
egyszerre. Szűrhetsz **dolgozóra** is, és a **Csak az újak** kapcsolóval csak az utolsó betöltés óta megjelent
jelzéseket látod.

Hiba mellett is tovább lehet lépni. A program a végén megerősítést kér, és a döntési naplóban rögzíti, hogy így
döntöttél.

Ha egy Nexon-kód hiányzik az ügyfél beállításaiból, a jelzésnél a **Kódok megadása** gomb rögtön oda visz.

### 3. lépés: Hiánylista

Ha valamit az ügyféltől kell megkérdezned, itt készül el a kérdéslista.

- **Letöltés**: Excel-hiánylista (dolgozó, nap, mi hiányzik, kérdés).
- **Levélszöveg**: a kész levélszöveget a vágólapra teszi. Illeszd be a leveledbe, és csatold az Excelt.
- **Levél megnyitása**: megnyitja a levelezőprogramodat az ügyfél címével és a levélszöveggel. Az Excelt neked kell
  csatolnod; **a program maga nem küld levelet.**
- **Megjelölt Excel-fájlok**: az ügyfél saját fájljait adja vissza úgy, hogy a hibás cellák **pirosak**, a
  figyelmeztetések **sárgák**, a cellákon megjegyzés van, és a fájl elején egy „Hibák” lap sorolja fel őket. Ezt
  is visszaküldheted az ügyfélnek, így pontosan látja, mit kell javítania.

Ha nincs kérdés, a program kiírja: *Nincs kérdés az ügyfél felé*. Ezt a lépést ilyenkor átugorhatod.

### 4. lépés: Nexon-csomag

Itt látod a dolgozónkénti összesítőt: ledolgozott órák, távollétek, pótlékok, km, mozgóbér. A címkék:
**Csomagban**, **Kihagyva**, **Nincs adóaz.**, **Új** (új dolgozó).

Letöltés előtt a program a kész fájlokat formailag is ellenőrzi (**Nexon-próba**): fájlnév, kódolás, mezők száma,
dátumok, számok, napi rekordok. Ha itt hibát talál, szól.

A letöltött **ZIP-fájlban** ez van:

- a Nexon-importfájlok (`NBIdoadat…`, `NBIdoadatOra…`, `NBKifiz…`, `NBMunkr…`, `NBMunkrOra…` `.csv`),
- **ellenőrző összesítő**: nyomtatható lap, dolgozónként egy oldal (az **Ellenőrző összesítő megnyitása** gombbal
  rögtön meg is nézheted),
- **döntési napló**: ki, mikor, melyik jelzésről hogyan döntött, mi volt a régi és az új érték,
- a program naplója.

Ha nyitott hiba maradt, a program megkérdezi: *Biztosan elkészíted?* Az **Igen, elkészítem** gombbal mégis
elkészül, a **Vissza az ellenőrzéshez** gombbal visszamész.

## Mit jelentenek a jelzések?

**Hibák**

| Jelzés | Mit jelent, mit tegyél? |
|---|---|
| Ismeretlen fájl | A program nem tudja, milyen tábla ez. Ha jelenléti, kérd az ügyfelet, hogy a sablont használja. |
| Nem jóváhagyott sablonverzió | Az ügyfél egy régi vagy átírt sablont küldött. Kérd az aktuális sablont. |
| Hiányzó időszak | Nem derül ki a táblából, melyik év és hónap. Ellenőrizd a tábla fejlécét. |
| Nincs beolvasható dolgozó | A táblában egy dolgozó sincs, vagy nem a megszokott helyen vannak az adatok. |
| Hiányzó / hibás / ismétlődő adóazonosító | Az adóazonosító jel nincs beírva, elírták, vagy két dolgozónál ugyanaz. Javítsd, vagy fogadd el a program javaslatát. |
| Hiányzó név | Egy sorban van adat, de nincs név. |
| Hiányzó érkezés vagy távozás | Egy napon csak az egyik időpont van beírva. Javítsd, vagy kérdezd meg az ügyfelet. |
| Ismeretlen távollét kód | Olyan rövidítés van a táblában, amit a program nem ismer (az ismertek: SZ, B, TP, MB, FN, RSZ, ASZ, FT, IN). |
| Távollét Nexon-típus nélkül | A távollét ismert, de az ügyfél beállításaiban nincs hozzá Nexon-kód. **Kódok megadása.** |
| Munkaidő és távollét ugyanazon a napon | Egy napon munkaidő és például szabadság is szerepel. Döntsd el, melyik a jó. |
| Óraszám érkezés/távozás nélkül | Órák vannak beírva, de időpontok nincsenek. |
| Hiányzó Nexon juttatáskód | Egy pótlékhoz vagy juttatáshoz nincs Nexon-kód az ügyfél beállításaiban. **Kódok megadása.** |

**Figyelmeztetések**

| Jelzés | Mit jelent? |
|---|---|
| Hiányzó napi munkaidő | A dolgozónál nincs megadva a napi munkaidő; a program az alapértelmezettel számol. |
| Hiányzó km/nap | Saját autós napok vannak, de nincs megadva a távolság. |
| Üres munkanap | Munkanap, de nincs se munkaidő, se távollét. |
| 12 / 16 óránál hosszabb műszak | Szokatlanul hosszú műszak; lehet elírás. |
| Beírt óra eltér | A táblába írt óraszám nem egyezik az érkezés–távozás különbségével. |
| Munka a jogviszonyon kívül | Munkaidő a belépés előtt vagy a kilépés után. |
| 11 óránál rövidebb pihenőidő | Két műszak között 11 óránál kevesebb telt el. |
| Havi óraszám eltér a munkaidőkerettől | A hónap összes órája nem egyezik a havi kerettel. |
| Mozgóbér jelenléti nélkül | A mozgóbér-összesítőben olyan dolgozó van, aki a jelenlétiben nincs. |
| Nagy eltérés az előző hónaphoz képest | Valakinek szokatlanul megváltoztak az órái vagy a pótlékai. |
| Előző havi dolgozó hiányzik (kilépő?) | Múlt hónapban szerepelt, most nincs. Kilépett, vagy kimaradt a táblából? |

**Tájékoztatások**: *Új dolgozó (belépő?)*, *Adóazonosító a dolgozótörzsből*, *Régi formátumú jelenléti*.

## Betöltés a Nexonba

1. Csomagold ki a letöltött ZIP-et egy mappába.
2. A Nexonban nyisd meg az **Általános importálót**.
3. Töltsd be a CSV-fájlokat a megszokott sorrendben.
4. Ha a Nexon hibát jelez, írd fel a hibaüzenetet, a fájl nevét és a sor számát, és szólj a fejlesztőnek (lásd [Gyakori kérdések](#gyakori-kérdések-hibaelhárítás)).

Nyomtasd ki vagy mentsd el az **ellenőrző összesítőt** és a **döntési naplót** az ügyfél havi anyagához.

## Ha az ügyfél javított fájlt küld

Nem kell elölről kezdeni. Nyisd meg az ügyfelet (**Folytatás**), és az 1. lépésben húzd be a javított fájlt
**ugyanazzal a névvel**. A program lecseréli a régit, a korábbi döntéseid megmaradnak, és az újonnan megjelent
jelzéseket **„Új”** címkével jelöli.

## Mit jegyez meg a program?

Ügyfelenként a program megjegyzi:

- a **jóváhagyott adóazonosítókat és névváltozatokat** (dolgozótörzs): ha egyszer jóváhagytad, hogy „Kiss Anna” és
  „Kiss Anna Mária” ugyanaz, legközelebb nem kérdez rá;
- az elkészült hónapok összesítőjét: ebből veszi észre a nagy változást, az új dolgozót és a hiányzót;
- a félbehagyott munkát.

Ezek **ezen a gépen** tárolódnak. Másik gépre a [biztonsági mentéssel](#biztonsági-mentés-másik-gép) viheted át.

## Automatikus ellenőrzés (mappafigyelés)

Ha az ügyfél fájljai mindig ugyanabba a mappába érkeznek (például egy
OneDrive-mappába), a program figyelheti ezt a mappát.

Beállítás: az ügyfél **Beállítások → Mappafigyelés** lapján válaszd ki a mappát. Kérheted azt is, hogy a program a
gép bekapcsolásakor a háttérben elinduljon.

Ha új Excel-fájl érkezik, a program magától ellenőrzi, és értesítést küld, például:

> **Minta Kft.: új fájlok érkeztek** – 3 fájl, 40 dolgozó, 2 hiba, 5 figyelmeztetés. Kattints a megnyitáshoz.

Az értesítésre kattintva a program megnyílik, betölti a fájlokat, és rögtön az Ellenőrzés lépést mutatja. Az
ellenőrzés rövid összefoglalója a figyelt mappa **`_berimport`** almappájában is megtalálható.

Figyelés közben az ablak bezárása csak elrejti a programot: Windowson az óra melletti kis **B** ikonnal nyithatod
meg újra (jobb klikk → *Kilépés* zárja be teljesen), Macen a Dockban marad.

## Frissítés

Ha új verzió van, a program szól, és a **Frissítés** gombbal frissít. Windowson ez magától
  lefut. Macen (amíg a program nincs Apple-aláírással ellátva) a letöltési oldal nyílik meg: töltsd le az új
  `.dmg`-t, és húzd a Bérimportot ismét az Alkalmazások mappára (**Csere**). Az ügyfelek és a beállítások megmaradnak.

## Biztonsági mentés, másik gép

A fejléc **Beállítások** gombja alatt:

- **Mentés fájlba**: egyetlen fájlba menti az összes ügyfél beállítását és a dolgozótörzseket.
- **Visszatöltés fájlból**: egy ilyen mentést tölt vissza (például új gépen).

A mentés **valódi személyes adatot** tartalmaz (neveket, adóazonosítókat). Csak az iroda saját, védett helyén
tárold, ne küldd el e-mailben, és ne tedd nyilvános helyre.

Javasolt: havonta egyszer, a bérszámfejtés lezárása után mentsd el.

---

## Adatvédelem

- A program **semmit nem tölt fel**: a fájlokat a gépen olvassa, az eredményt a gépre menti. Az internetet csak arra
  használja, hogy megnézze, van-e új verzió.
- A telepítő nem tartalmaz ügyféladatot, tesztadatot vagy forráskódot.
- Az ügyfelek beállításai, a dolgozótörzs és a félbehagyott munka **ezen a gépen** tárolódik
  (Windowson: `%APPDATA%\Bérimport\`, Macen: `~/Library/Application Support/Bérimport/`). Ezek személyes adatok:
  a gépen legyen képernyőzár és lemeztitkosítás (BitLocker, FileVault).
- A **Hibakeresési csomag** nevek és adóazonosítók helyett sorszámokat tartalmaz, ezért elküldhető a fejlesztőnek.
- **Ebbe a tárolóba és hibajegybe soha ne tölts fel** valódi jelenléti ívet, Nexon-fájlt, biztonsági mentést vagy más
  személyes adatot.

## Gyakori kérdések, hibaelhárítás

**Windows: „A Windows megvédte a számítógépet”.**
A telepítő még nincs kódaláíró tanúsítvánnyal ellátva. **További információ** → **Futtatás mindenképp**.

**Mac: „Apple could not verify…”, vagy „a program sérült”.**
Lásd a [Telepítés Macre](#telepítés-macre) részt.

**Nem kapok értesítést a mappafigyelésről.**
Fut-e a program (tálcaikon vagy Dock)? Be van-e kapcsolva az ügyfélnél a figyelés? Engedélyezted-e az értesítéseket
(Windows: *Gépház → Rendszer → Értesítések → Bérimport*; Mac: *Rendszerbeállítások → Értesítések → Bérimport*)?
OneDrive-mappánál a mappa legyen „mindig ezen az eszközön” (jobb klikk → *Mindig tárolja ezen az eszközön*).

**A program nem ismeri fel a fájlt.**
Nézd meg, hogy tényleg Excel-fájl-e (`.xlsx` vagy `.xls`), és hogy nem jelszóval védett-e. Ha az ügyfél új
formátumot küldött, kérd, hogy az egységes sablont használja, vagy szólj a fejlesztőnek.

**Elfogadtam valamit, de mégsem kellett volna.**
Az Ellenőrzés lépésen nyisd meg az **Eldöntött** fület, és a jelzésnél kattints a **Visszavonás** gombra.

**Eltűnt a félbehagyott munkám.**
A program a félbehagyott munkát ezen a gépen tárolja. Másik gépen nem látszik; ott töltsd be újra a fájlokat, vagy
használd a biztonsági mentést.

**Nem jelenik meg a Frissítés gomb.**
**Beállítások → Frissítés keresése most**. Ha így sem talál újat, lehet, hogy nincs is újabb verzió: a tiéd a
képernyő alján látszik, a legújabb pedig a [kiadások oldalán](https://github.com/molnar-iroda/berimport-kiadasok/releases).

**Hibát találtam a programban.**
A Nexon-csomag lépésen kattints a **Hibakeresési csomag** gombra. Ez a fájl **személyes adat nélkül** (nevek és
adóazonosítók helyett sorszámokkal) tartalmazza a beállításokat és a naplót. Küldd el a fejlesztőnek, írd le, mit
csináltál, mit vártál, és mi történt, és írd mellé a verziószámot (a képernyő alján). Valódi jelenléti ívet,
Nexon-fájlt vagy biztonsági mentést ne küldj.

## Eltávolítás

- **Windows:** Gépház → Alkalmazások → Telepített alkalmazások → **Bérimport** → **Eltávolítás**. A beállítások és az
  ügyfelek adatai (`%APPDATA%\Bérimport\`) szándékosan megmaradnak, hogy újratelepítés után ne vesszenek el. Ha
  nem kellenek, előbb készíts biztonsági mentést, aztán töröld ezt a mappát.
- **Mac:** lépj ki a programból (Dock → jobb klikk → **Kilépés**), és húzd az **Alkalmazások** mappából a
  **Bérimport**-ot a Kukába. Az adatok: `~/Library/Application Support/Bérimport/`.
- Ha volt mappafigyelés, a figyelt mappák `_berimport` almappái is törölhetők.

## Funkciók röviden

| Terület | Mit tud? |
|---|---|
| Beolvasás | `.xlsx` és `.xls`; egész mappa behúzása; felismeri az egységes sablont, a régi formátumú jelenlétit, a mozgóbér-összesítőt és a munkába járás táblát |
| Ellenőrzés | 30 féle jelzés: adóazonosító (formai és ellenőrzőszám), hiányzó időpont, ismeretlen kód, munkaidő és távollét egy napon, túl hosszú műszak, 11 óránál rövidebb pihenő, havi keret, eltérés az előző hónaphoz képest, belépő, kilépő |
| Döntések | javaslat elfogadása, javítás, elfogadás, dolgozó kihagyása, visszavonás; csoportos elfogadás; szűrés típusra, dolgozóra, újakra; döntési napló |
| Számítás | ledolgozott óra, munkarend és naptár, munkaidőkeret, műszak-, éjszakai és vasárnapi pótlék (törvény szerint vagy az ügyfél gyakorlata szerint), rendkívüli munkaidő, munkába járás, mozgóbér |
| Kimenet | Nexon importfájlok (`NBIdoadat`, `NBIdoadatOra`, `NBKifiz`, `NBMunkr`, `NBMunkrOra`) egy ZIP-ben; Nexon-próba letöltés előtt; nyomtatható ellenőrző összesítő; döntési napló |
| Ügyfélnek | Excel-hiánylista, levélszöveg, levél megnyitása a levelezőben, megjelölt Excel-fájlok |
| Ügyfelek | ügyfelenkénti Nexon-kódok, pótlékszabályok, naptár; dolgozótörzs; előzmények és statisztika; profil mentése és betöltése |
| Kényelem | félbehagyott munka automatikus mentése; bemutató és súgó; mappafigyelés értesítéssel; háttérben futás; automatikus frissítés; biztonsági mentés |

## Verziók

| Verzió | Mi újság? |
|---|---|
| **0.3.0** | Az ügyféllel egyeztetett pótlékszabályok: műszakpótlék minden délutáni műszakra, állásidő napjai a beállításokban; kézi tételek (pl. kölcsöntörlesztés, fizetési előleg) és kézzel ellenőrzendő távollétek (apaszabadság, munkabaleset) jelzése; prémium és 13. havi juttatás; ugyanaz a dolgozó több fájlban is érkezhet. |
| **0.2.0** | Az első kiadás: asztali program Windowsra és Macre, automatikus frissítéssel; ügyfélkezdőlap, dolgozótörzs, előzmények; hiánylista és megjelölt Excel-fájlok; Nexon-próba, ellenőrző összesítő, döntési napló; mappafigyelés; súgó és bemutató. |

Az egyes kiadások részletei a [kiadások oldalán](https://github.com/molnar-iroda/berimport-kiadasok/releases) vannak.

## Erről a tárolóról

- Ide a telepítőket **automatikus folyamat** tölti fel; a telepített programok innen frissülnek. Kérjük, ide kézzel
  ne tegyél telepítőt.
- A `sablon/` mappában az egységes jelenléti ív sablon és a kitöltési útmutatója van.
- Forráskód, ügyféladat, tesztadat nincs és nem is lesz itt.
- Kérdés, hibabejelentés: a gépeket kezelő kollégának vagy a program fejlesztőjének, a programban készített
  **Hibakeresési csomaggal** (személyes adat nélkül).
