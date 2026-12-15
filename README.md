# Bérimport – telepítők

Ebben a tárolóban a **Bérimport** asztali program telepítői vannak, Windowsra és Macre.
**Forráskód és adat nincs itt**, csak a kész telepítők és a frissítéshez szükséges leírófájlok.

A Bérimport az ügyfelektől kapott Excel-jelenléti ívekből elkészíti a nexONBÉR általános importálójába
betölthető fájlokat, és közben jelzi a hibákat és a hiányokat. A program semmit nem tölt fel: a fájlokat a gépen
olvassa, az eredményt a gépre menti. Az internetet csak arra használja, hogy megnézze, van-e új verzió.

## Letöltés

**[A legújabb verzió letöltése](https://github.com/molnar-iroda/berimport-kiadasok/releases/latest)** – a lap alján,
az *Assets* részben.

| Gép | Melyik fájl kell? |
|---|---|
| Windows 10 vagy 11 | `Berimport-telepito-<verzió>.exe` |
| Mac Apple-processzorral (M1, M2, M3, M4…) | `Berimport-<verzió>-mac-arm64.dmg` |
| Mac Intel-processzorral | `Berimport-<verzió>-mac-x64.dmg` |

Hogy milyen Maced van: bal felső Apple-menü () → **Erről a Macről** → a *Chip* vagy *Processzor* sor.

A többi fájlt (`.zip`, `.blockmap`, `latest.yml`, `latest-mac.yml`) nem kell letölteni, azokat a program használja
a frissítéshez.

## Telepítés röviden

**Windows**

1. Kattints duplán a letöltött `.exe` fájlra.
2. Ha a Windows azt írja, hogy *„A Windows megvédte a számítógépet”*: **További információ** → **Futtatás mindenképp**.
   (A program még nincs drága tanúsítvánnyal aláírva, ezért jelenik meg.)
3. A telepítés magától lefut, rendszergazdai jelszó nem kell. Utána az Asztalon lévő **Bérimport** ikonnal indítsd.

**Mac**

1. Kattints duplán a letöltött `.dmg` fájlra, és húzd a **Bérimport** ikont az **Alkalmazások** mappára.
2. Indítsd el az Alkalmazások mappából. Ha a Mac azt írja, hogy nem tudja ellenőrizni a programot:
   **Rendszerbeállítások** → **Adatvédelem és biztonság** → görgess le → **Megnyitás mindenképp**.
   Ezt csak egyszer kell megtenni.

## Frissítés

Telepítés után a program **magától szól**, ha új verzió van.

- **Windowson** a *Frissítés* gombra kattintva letölti és újraindul.
- **Macen** a *Frissítés* gomb ezt az oldalt nyitja meg: töltsd le az új `.dmg`-t, és húzd a Bérimportot ismét az
  Alkalmazások mappára (**Csere**). Az ügyfelek és a beállítások megmaradnak.

## Segítség

A program **Súgó** gombja a napi használatot írja le. Telepítési vagy frissítési gondnál szólj a gépeket kezelő
kollégának.

---

*Ebbe a tárolóba a kiadásokat automatikus folyamat tölti fel. Kérjük, ide ne tegyél fájlt, és hibajegyben se
csatolj valódi bér- vagy személyes adatot.*
