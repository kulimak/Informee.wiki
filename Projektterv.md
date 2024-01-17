## A projekt témája

A projektünk "Informee", egy olyan webes applikáció, amely a tanulók, diákok, tanárok illetve tanulni vágyók számára készül fórum formájában.   

## A projekt célja 

Az Informee célja, hogy egy olyan platformot hozzunk létre a felhasználókkal, amely arra szolgál, hogy bárki aki bármilyen információval rendelkezik, amely érinti az ország oktatási rendszereit illetve az olyan területeket -gondolunk itt foglalkozásokra, szakmákra, hobbikra- amik a legfelkapottabbak az szöveg vagy kép formájában feltölthesse a tartalmat

## Működés

Az oldalra látogatva elsőnek egy Home page fogad minket, itt rövid ismertetést nyújtunk a felhasználónak az oldal élményéből és működéséből. A Home pagen dönthet arról a felhasználó, hogy szeretne-e bejelentkezni, vagy regisztrálni (ahhoz, hogy használhassuk az Informee-t bekell jelentkeznünk). 

A regisztrációkor kötelező adatként megadjuk az felhasználónevünket, majd a képernyőn megjelentetni kívánt nevünket, jelszót ami 8-12 karakter lehet, minimum egy nagybetű és szám, majd egy jelszó megerősítő mezőt töltünk ki. Végül kiválaszthatjuk, hogy milyen szintű ismeretek foglalkoztatnak minket, ez oktatási képzések körében értendő.

A bejelentkezéskor a felhasználó nevünkkel vagy e-mail címünkkel és a hozzátársított jelszavunkkal tudunk belépni.

Tehát bejelentkezés vagy regisztráció után, az appba navigálunk át, pontosabban a "Posztok" oldalra, ahol a mások és az általunk feltöltött tartalmak tekinthetőek meg. A posztok egy címmel, leírással és magával a tartalommal kerülnek lista elrendezésbe, hozzájuk külön-külön interakciók járulnak(lásd fogalmak). 

Ahhoz, hogy az általunk feltölteni kívánt tartalom publikálásra kerüljön, a "Feltöltés" oldalra kell mennünk. A "Feltöltés" oldalon kiválaszthatjuk, hogy milyen formátumban szeretnénk feltölteni, ami vagy kép vagy pedig szöveg lehet. A kiválasztott formátum és tartalom után, címmel és rövid leírással kell ellátnunk a feltölteni kívánt posztot ezzel is segítve a többi felhasználónak a tartalomszűrést. A tartalomszűrést tagekkel javíthatjuk, azaz a posztunkat eltudjuk és el is kell látnunk tagekkel, ezen felül letudjuk szűkíteni a keresést arra, hogy időben mikor milyen témák voltak a legfelkapottabbak. Felmerülhet a jövőben, hogy az általunk feltöltött tartalom már nem releváns, vagy bármi egyéb hibát jelentettek a posztunkban, ebben az esetben, szintén a "Feltöltés" oldalon tudunk a helyzetnek megfelelően eljárni.

A hiteles posztokhoz aligha elengedhetetlen a hiteles fiók, így tehát lehetőségünk lesz a "Profil" oldalon arra, hogy szerkesszük e-mail címünket, felhasználónevet, a képernyőn megjelenő nevet és megváltoztathatjuk, hogy milyen oktatási képzések érdekelnek minket.

A "Rólunk" oldalon, az oldal fejlesztőcsapat tagjait tekinthetjük meg, rövid leírással és elérhetőséggel.


## Megvalósítás

A projekt megvalósítása Scrum keretrendszerben zajlik, ugyanis ez a legrugalmasabb és legkedvezőbb számunkra és az oldal számára, ennek az oka, hogy az iskolai gyakorlati munkáinkat ebben végezzük el, ebben vagyunk a leggyakorlottabbak, a felhasználók igényei pedig így a legkönnyebben kielégíthetőek. Igénybe vesszük a fejlesztéshez:

- Github - verziókezelő webes alkalmazást, 
- Jira - hibakövető
- Figma - webes felület(GUI, Layout) tervező. 

A fejleszteni kívánt termék felhasználói felülete a Vue3 webes JavaScript keretrendszerben kerül megvalósításra. A termék szerver-oldali logikát is igényel, amit a NestJS Node.js keretrendszerrel fogunk elkészíteni. Felhasználói adatok tárolására a MongoDB adatbázisszoftvert fogjuk használni. Minden JavaScript kódot TypeScripttel fogunk helyettesíteni a nyelv szigorúbb szabályai miatt. Kódszerkesztéshez a
Visual Studio Code szoftvert fogjuk elsősorban használni. Öt fős csapatban dolgozunk, a feladatok Jira környezetben lesz kiosztva, mindez a
csapattagok képességéhez és szabadidejéhez mérten elosztva.

## Fogalmak

