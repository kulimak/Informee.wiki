## A projekt témája

A projektünk "Informee", egy olyan webes applikáció, amely a tanulók, diákok, tanárok illetve tanulni vágyók számára készül fórum formájában.   

## A projekt célja 

Az Informee célja, hogy egy olyan platformot hozzunk létre a felhasználókkal, amely arra szolgál, hogy bárki aki bármilyen információval rendelkezik, amely érinti az ország oktatási rendszereit illetve az olyan területeket -gondolunk itt foglalkozásokra, szakmákra, hobbikra- amik a legfelkapottabbak az szöveg és vagy kép formájában feltölthesse a tartalmat

## Fogalmak

### Látogató
Bárki, aki a weboldalra lép.

### Felhasználó
Az, aki be van regisztrálva az Informee-re.  
A felhasználóról tárolva vannak az alábbi adatok:
- Egyedi azonosító
- Felhasználónév (egyedi)
- E-Mail cím
- Megjelenítőnév (az oldalon a felhasználónév helyett megjelenítendő szöveg)
- Pontok száma
- Hashelt jelszó
- Létrehozás ideje
- Oktatási szint (általános iskola, középiskola, ...)
- Kitiltás státusza

### Kredit
Felhasználók által gyűjthető virtuális oldal-exkluzív fizetőeszköz. Az alap kezdőérték 500. Csak pozitív egész szám lehet. Pontokat posztokra lehet költeni. Hozzájutni úgy lehet, ha csinálsz egy posztot és pozitív értékeléseket kap az a poszt.

### Poszt
Felhasználók által készített dokumentum, ami a szerző személyes készítménye. Kizárólag oktatással kapcsolatos témája lehet, érdekes, fontos információval legyen ellátva.  
A posztról tárolva vannak az alábbi adatok:
- Egyedi azonosító
- Készítő azonosítója
- URL azonosító
- Cím
- Tartalom (Markdown formátumban)
- Létrehozás ideje
- Képek (base64 encoded)

### Értékelés
Szöveges vélemény, ami egy posztról készült. Lehet pozitív vagy negatív. A poszt készítője nem értékelheti a saját posztját.  
Az értékelésről tárolva vannak az alábbi adatok:
- Egyedi azonosító
- Poszt azonosítója
- Értékelést adó felhasználó azonosítója
- Tartalom
- Érték (1 (pozitív értékelés), 0 (Semleges értékelés) vagy -1 (negatív értékelés))

## Jogosultságok

- Látogató (nem regisztrált felhasználó):
  - Kezdőlap és Rólunk megtekintése
  - bejelentkezés vagy regisztráció

- Regisztrált felhasználó:
  - kijelentkezés
  - posztok megtekintése, megvétele, filterelése
  - poszt létrehozása
  - saját poszt módosítása
  - saját poszt törlése
  - saját profilkép, bio, e-mail, felhasználónév, megjelenítőnév, jelszó, oktatási szint megváltoztatása
  - más felhasználók által készített posztok értékelése
  - más felhasználók profiljának megtekintése

## Működés

### Kezdés
Az oldalra látogatva elsőnek a Kezdőlap fogad minket, itt rövid ismertetést nyújtunk a felhasználónak az oldal élményéből és működéséből. A Home pagen dönthet arról a felhasználó, hogy szeretne-e bejelentkezni, vagy regisztrálni (ahhoz, hogy használhassuk az Informee-t be kell jelentkeznünk). 

### Regisztráció
A regisztrációkor kötelező adatként megadjuk az e-mail címünket, a felhasználónevünket, majd a képernyőn megjelentetni kívánt nevünket, jelszót ami 8-12 karakter lehet, minimum egy nagybetű és szám, majd egy jelszó megerősítő mezőt töltünk ki. Végül kiválaszthatjuk, hogy milyen szintű ismeretek foglalkoztatnak minket, ez oktatási képzések körében értendő.  

### Bejelentkezés
A bejelentkezéskor a felhasználói nevünkkel vagy e-mail címünkkel és a hozzátársított jelszavunkkal tudunk belépni.  

### Posztok
Tehát bejelentkezés vagy regisztráció után, az appba navigálunk át, pontosabban a "Posztok" oldalra, ahol a feltöltött tartalmak tekinthetőek meg. A posztok egy címmel, leírással és tartalom egy kis részletével kerülnek lista elrendezésbe, hozzájuk külön-külön interakciók járulnak.

### Pontrendszer
A posztot megveheti a felhasználó a pontszámításból kapott pontok eredményéért. A posztot megvétel után bármikor megtekintheti ingyen a felhasználó. A posztot (a poszt készítőjén kívül) mindenki tudja értékelni. Az értékelésért a felhasználó kap pontot  

### Feltöltés
Ahhoz, hogy az általunk feltölteni kívánt tartalom publikálásra kerüljön, a "Feltöltés" oldalra kell mennünk. A "Feltöltés" oldalon markdown formátumú tartalommal, címmel és rövid leírással kell ellátnunk a feltölteni kívánt posztot. A tartalomszűrést tagekkel javíthatjuk, azaz a posztunkat eltudjuk és el is kell látnunk tagekkel, ezen felül letudjuk szűkíteni a keresést. Felmerülhet a jövőben, hogy az általunk feltöltött tartalom már nem releváns, vagy bármi egyéb hibát jelentettek a posztunkban, ebben az esetben, szintén a "Feltöltés" oldalon tudunk a helyzetnek megfelelően eljárni, amit úgy tudunk elérni ebben az esetben, hogyha megnyomjuk a saját posztok oldalon a hibás poszton a szerkesztés gombot(a szerkesztés minden esetben elérhető a poszt feltöltőjének).  

### Profil
A hiteles posztokhoz aligha elengedhetetlen a hiteles fiók, így tehát lehetőségünk lesz a "Profil" oldalon arra, hogy szerkesszük e-mail címünket, felhasználónevet, a képernyőn megjelenő nevet és megváltoztathatjuk, hogy milyen oktatási képzések érdekelnek minket. Továbbá egy profilképet és egy banner képet is beállíthatunk.

### Saját posztok
A "saját posztok" oldalon elérhetjük és könnyebben nyomon követhetjük a posztjainkat és azok állapotát. 

### Mások profilja(és posztjai)
Mások profilját is ugyanúgy meg tudjuk tekinteni. 

### Rólunk
A "Rólunk" oldalon, az oldal fejlesztőcsapat tagjait tekinthetjük meg, rövid leírással és elérhetőséggel.  


## Megvalósítás
A projekt megvalósítása Scrum keretrendszerben zajlik, ugyanis ez a legrugalmasabb és legkedvezőbb számunkra és az oldal számára, ennek az oka, hogy az iskolai gyakorlati munkáinkat ebben végezzük el, ebben vagyunk a leggyakorlottabbak, a felhasználók igényei pedig így a legkönnyebben kielégíthetőek. Igénybe vesszük a fejlesztéshez:

- Github - verziókezelő webes alkalmazást, 
- Jira - hibakövető
- Figma - webes felület(GUI, Layout) tervező. 

A fejleszteni kívánt termék felhasználói felülete a Vue3 webes JavaScript keretrendszerben kerül megvalósításra. A termék szerver-oldali logikát is igényel, amit a NestJS Node.js keretrendszerrel fogunk elkészíteni. Felhasználói adatok tárolására a MongoDB adatbázisszoftvert fogjuk használni. Minden JavaScript kódot TypeScripttel fogunk helyettesíteni a nyelv szigorúbb szabályai miatt. Kódszerkesztéshez a
Visual Studio Code szoftvert fogjuk elsősorban használni. Öt fős csapatban dolgozunk, a feladatok Jira környezetben lesz kiosztva, mindez a
csapattagok képességéhez és szabadidejéhez mérten elosztva.

## Későbbi funkciók
Ezeknek a funkcióknak kicsi a prioritása, nem kell egyelőre foglalkozni velük.
- Moderáció appon belül
  - Moderátori panel
- A hibás vagy nem releváns posztról e-mailben kívánunk értesítést küldeni

## Egyéb jövőbeli tervek
### Monetizáció
Az oldalt eleinte saját pénzből, később esetleg adományok segítségével tervezzük fenntartani. A jövőben szeretnénk valahogy előfizetéseket vagy mikrotranzakciókat beiktatni, amikkel könnyen lehet pontokhoz hozzájutni. 