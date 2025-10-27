# A Create React App használatával készült projekt

Ez a projekt a [Create React App](https://github.com/facebook/create-react-app) keretrendszerrel készült.

## Projekt áttekintése

A projekt egy frontend alkalmazás, amely React alapú, és lehetővé teszi a felhasználók számára, hogy navigáljanak a különböző oldalak között, valamint interakcióba lépjenek különböző komponensekkel. A fő struktúra újrafelhasználható komponenseket tartalmaz a felhasználói felületen, egy routing rendszert a navigáció kezelésére, valamint API hívásokat az háttérszolgáltatással való interakcióhoz. Az alkalmazás CSS segítségével van stílusozva, hogy tiszta és reszponzív felhasználói felületet biztosítson.

### Főbb jellemzők
- **Moduláris tervezés**: A komponenseket több oldal között újra lehet használni.
- **Routing**: Zökkenőmentes navigáció az oldalak között a React Router használatával.
- **API integráció**: Kommunikáció a háttérszolgáltatásokkal adatok lekérése és kezelés érdekében.
- **Reszponzív design**: A CSS styling biztosítja a kompatibilitást különböző eszközökön.

### Az alkalmazás elindítása
Az alkalmazás elindításához kövesd az alábbi lépéseket:
1. Telepítsd a függőségeket: Futtasd a `npm install` parancsot a terminálban.
2. Indítsd el a fejlesztői szervert: Futtasd a `npm start` parancsot.
3. Nyisd meg a böngésződ és látogass el a [http://localhost:3000](http://localhost:3000) címre.

Az alkalmazás automatikusan újratölt, ha bármilyen módosítást végzel.

### Konfiguráció
Az `appsettings.json` fájlban található egy `apiurl` kulcs, amely egy demo háttérszolgáltatásra mutat. Győződj meg róla, hogy ez helyesen van beállítva az API funkciók teszteléséhez.

## Elérhető parancsok
A projekt könyvtárában a következő parancsokat futtathatod:
### `npm start`

A programot fejlesztési módban futtatja.\
Nyisd meg a [http://localhost:3000](http://localhost:3000) címet a böngésződben.

Az oldal újratölt, ha változtatásokat hajtasz végre.\
A konzolban bármilyen lint hiba is megjelenhet.
### `npm test`

Elindítja a tesztfuttatót interaktív figyelési módban.\
További információkért lásd a [tesztek futtatása](https://facebook.github.io/create-react-app/docs/running-tests) szakaszt.
### `npm run build`

A programot a `build` mappába építi a produkció számára.\
Helyesen csomagolja a React-ot produkciós módban és optimalizálja a legjobb teljesítmény érdekében.

Az építés minified, és a fájlnevek tartalmazzák a hash-eket.\
Az alkalmazás készen áll a telepítésre!

Az elhelyezésről további információt a [telepítés](https://facebook.github.io/create-react-app/docs/deployment) szakaszban találhatsz.
### `npm run eject`

**Megjegyzés: ez egy egyirányú művelet. Miután `eject` -eltél, nem tudsz visszatérni!**

Ha nem vagy elégedett a build eszközzel és konfigurációval, bármikor `eject` -elhetsz. Ez a parancs eltávolítja az egyetlen build függőséget a projektedből.

Ezután minden konfigurációs fájl és a transzitiv függőségek (webpack, Babel, ESLint, stb.) másolva lesz a projektedbe, így teljes ellenőrzést kapsz felettük. Az összes parancs, kivéve az `eject`, még mindig működni fog, de a másolt szkriptekre mutatnak, így módosíthatod őket. Ekkor már csak te magad vagy.

Soha nem kell használnod az `eject` -t. A gondosan összeállított funkciók készségesen alkalmasak kis és közepes telepítésekhez, és nem kell érezned, hogy köteles vagy ezt a funkciót használni. Ugyanakkor megértjük, hogy ez az eszköz hasznos lenne, ha nem tudnád testre szabni, amikor készen állsz rá.

## Tudd meg többet

További információkat a [Create React App dokumentációban](https://facebook.github.io/create-react-app/docs/getting-started) találhatsz.

A React tanulmányozásához nézd meg a [React dokumentációt](https://reactjs.org/).

### Kód felosztás
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### A csomagméret elemzése
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Progresszív webalkalmazás készítése
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Fejlett konfiguráció
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Telepítés
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` sikertelenül minifikál
Ez a szakasz itt található: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)

