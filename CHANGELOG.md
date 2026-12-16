# Norma changelog

## 2026-12-17-0112 — 2026-12-16

- Opoltrans: ha korlátozza a kereséseket, a Norma addig pihenteti és folytatja, amíg a pihenő után újra válaszol, így a lista végéig eljut.
- A lassabb webshopok (például a Bárdi) előbb kapnak sorra, így a teljes összehasonlítás hamarabb végez.
- Ha egy webshop egy kódnál nem a megszokott formában mutatja a találatot, a Norma ezt egyszerűen jelzi, a többi eredményt ez nem érinti.

## 2026-12-17-0017 — 2026-12-16

- Keresés közben nem alszik el a gép: amíg egy összehasonlítás fut vagy sorban áll, a Norma ébren tartja a gépet, és a képernyő is bekapcsolva marad. A fedél lecsukása vagy a bekapcsológomb továbbra is altatja a gépet.
- Ha a gép mégis elalszik, vagy megszakad az internet, a félbemaradt kereséseket a Norma rövid szünet után újra elvégzi, és ezek nem számítanak a webshop hibájának.
- Ha egy webshop átmenetileg korlátozza a kereséseket (például az Opoltrans), a Norma néhány percre pihenteti, a többi webshop közben halad tovább, aztán folytatja.
- Inter Cars, HIFI FILTER, Materom: alvás után a Norma újra használja a webshop már nyitott ablakát, és nem akad el.
- Jarex: a Norma újra felismeri, ha egy cikkszámra nincs találat (a Jarex megváltoztatta ezt az oldalát).

## 2026-12-16-2244 — 2026-12-16

- Stabilabb keresés: egyszerre legfeljebb hat webshopban fut keresés, a többi sorban áll („Sorban áll”). A gép így nem terhelődik túl, és ritkábban akad el egy oldal betöltése vagy egy bejelentkezés. Minden webshop együtt halad végig a listán.
- Ha egy keresés nem sikerül, a Norma azonnal még egyszer megpróbálja.
- Egy-egy hiba már nem állítja le az egész összehasonlítást. Egy webshop csak akkor marad ki a futás hátralévő részéből, ha bejelentkezés kell hozzá, vagy háromszor egymás után nem sikerült a keresés. Az összehasonlítás csak akkor áll le, ha a webshopok több mint 30%-ával ez történik.
- Ha egy cikkszámra túl sok a találat, a Norma ezt külön jelzi („Túl sok találat”), és nem számít hibának. Ilyenkor pontosabb, teljes cikkszámmal érdemes keresni.
- Ha egy webshop nem válaszol időben a bejelentkezéskor, a Norma ezt írja ki a „lejárt munkamenet” helyett, és a mentett jelszó használható marad a következő keresésnél.

## 2026-12-06-2212 — 2026-12-06

- Egyszerűbb azonosítás: az 1. lépésben egyetlen mező van. Illeszd be, amit az ügyfél küldött (e-mail, üzenet, cikkszámlista vagy kép), és a benne lévő cikkszámok rögtön megjelennek a darabszámmal együtt, bejelölve. Kitölteni semmit nem kell: a tengely, az oldal, a típus és az évjárat mezői megszűntek.
- Minden cikkszám mellett ott a saját webshopunk szerinti neve és képe, hogy lásd, valóban a kért alkatrész-e. Ha azt írja, „a saját webshop nem ismeri”, nézd meg, tényleg cikkszám-e (például nem rendelésszám). A **Listára és tovább** a bejelölteket a keresési listára teszi, és a Keresés lépésre visz.
- Cikkszám nélkül kért alkatrésznél („első féktárcsa a TGX-re”) az alkatrész sorában keresheted ki a számot: **Google**, **Google Lens** és a katalógusgombok (partslink24, 7zap, Diesel Technic, Inter Cars, Sampa; a gomb a VIN-t a vágólapra teszi). A **Korábban** alatt az látszik, amit ugyanilyen járműre már kerestünk. A megtalált számot írd a sorba, és a darabszámmal együtt a cikkszámok közé kerül.
- Fotó: a beillesztett képet a **Keresés Google Lensszel** gomb új lapon a Google Lensben keresi meg. A kép csak erre a gombra kerül a Google-höz. A talált számot te hozod vissza a Normába.
- A TecDoc-megfelelők egyszerűbbek: a cikkszám sorában a **Megfelelők** gomb, pipálás, és a kijelöltek új sorként a cikkszámok közé kerülnek. Nincs külön gyártóválasztás és „ellenőriztem” pipa.
- A keresési lista első sora lehet fejléc (például **Cikkszám; Gyártó; Mennyiség**), és ekkor az oszlopok bármilyen sorrendben jöhetnek. Az Excelből mentett lista így átalakítás nélkül beilleszthető vagy importálható.
- Az exportált Excel- és CSV-fájlok neve az összehasonlítás dátuma és időpontja (például norma-2026-12-06-1430-versenytarsak.xlsx), így könnyebb megtalálni őket a Letöltések mappában.
- Javítás: a keresési listába importált CSV ékezetes betűi akkor is jól jelennek meg, ha az Excel sima CSV-ként mentette. Ha a listán már vannak tételek, a Norma importálás előtt rákérdez, mert a fájl lecseréli őket.
- Javítás: ha a Norma egy pillanatra nem válaszol, az oldal nem vált át rögtön a „Csatlakozás…” képernyőre, így a beillesztett képek és a beállított szűrők megmaradnak. A kapcsolódási hibák angol helyett magyarul jelennek meg.
- Javítás: a kérésben szereplő jármű gyártmánya nem kerül többé a cikkszámok mellé gyártóként. Eddig például egy MAN-es kérésben egy Textar-szám is MAN gyártóval került a listára, és ilyenkor a webshopok ára kimaradhatott.

## 2026-11-22-2141 — 2026-11-22

- Új felépítés: a munka három lépés, **Azonosítás**, **Keresés** és **Összevetés**. A lap tetején lévő lépéssor mindegyikről mutatja a legfontosabbat (hol tart, mi hiányzik, mennyi van kész); rákattintva bármikor átválthatsz, és semmi nem vész el. A Norma most a teljes képernyőszélességet használja.
- Azonosítás: a bemásolt ajánlatkérésben színesen látszik, mit ismert fel a Norma (jármű, alkatrész, mennyiség, cikkszám). Minden kért alkatrész egy sor; rákattintva látod, honnan lehet hozzá cikkszám: a szövegből, a saját nyilvántartásból, a TecDocból vagy kézzel. A **Listára** gombbal kerül a keresési listába.
- Keresés: a keresési lista táblázatként szerkeszthető, hosszú listát szövegként is beilleszthetsz. A webshopok közül elöl áll, amelyik teendőt kér; a többi egy-egy sor. Indítás után a beállítások egy sorba csukódnak, és lent élőben töltődnek fel a táblázatok, a **Versenytársak** és a **Beszállítók** fül között váltva.
- Összevetés: alkatrészenként a saját árunk, a legolcsóbb versenytárs, a legolcsóbb beszállító és a különbség, és szöveges magyarázat arról, mi miért alakult így. A számlálókra kattintva szűrhetsz (pl. csak ahol egy versenytárs alákínál).
- Az oldal frissítése után is megmarad a bemásolt ajánlatkérés és a keresési lista; futó keresésnél a Norma a Keresés lépésre tér vissza. A saját nyilvántartás és a TecDoc-kulcs a **Beállítások** alá került.
- A „2017-es” és hasonló évszámokat a Norma már évjáratnak olvassa, nem cikkszámnak.
- Javítottuk, hogy egyes cikkszámokra (például Volvo féktárcsáknál) a TecDoc-keresés „nem sikerült biztonságosan feldolgozni” hibát adott, pedig volt találat.
- Auto Brand: a webshop új címre költöztette a bejelentkezést, ezért a Norma „oldal megváltozott” hibát jelzett. Az új címmel a keresés és az automatikus bejelentkezés újra működik.
- Martex: ha a keresésre egyetlen, a webshop által nem forgalmazott termék jön, a Norma most „Nincs találat”-ot ír „oldal megváltozott” helyett. Ha a Martex túl sok keresés után átmenetileg nem válaszol, az ideiglenes hibaként jelenik meg.

## 2026-11-02-2349 — 2026-11-02

- Átláthatóbb alkatrészazonosítás: felül bemásolhatod az ajánlatkérést, alatta rögtön ellenőrizheted és javíthatod a felismert alkatrészeket, pozíciókat és mennyiségeket. Az egyes alkatrészekhez hozzárendelheted a szövegben talált cikkszámot, és innen indíthatod a TecDoc-keresést. A járműadatok szerkesztése és a korábbi azonosítások lenyithatók, a külső katalóguslinkek kikerültek.
- TecDoc: ismert gyári OE-számhoz lekérhetők az utángyártott cikkek, gyártóval, műszaki adatokkal és feltételekkel. A kiválasztott cikkszámok a megadott mennyiséggel kerülnek a keresési listába. Az API-kulcs ezen a gépen, titkosítva tárolható.
- Az azonosított alkatrészek hozzáadása megtartja a választott kereséstípust, kihagyja a már listában lévő azonos cikkeket, és hiba esetén nem ad hozzá félbehagyott kijelölést.

## 2026-10-29-0030 — 2026-10-28

- Javítottuk a Unix Auto, az Opoltrans és a Winkler egyes kereséseinél tévesen jelzett oldalváltozást. A Materom biztonsági ellenőrzése most a bejelentkező ablakban végezhető el; a Norma ezt nem jelzi oldalhibának.
- Egy webshop hibája vagy lejárt bejelentkezése már nem állítja le az egész keresést: az csak akkor áll le automatikusan, ha az összes kijelölt webshop több mint 30%-ánál hiba történt. A már lekért eredmények megmaradnak; a „Nincs találat” nem számít hibának.
- EUTruckParts: a saját webshop új megjelenése miatt egyes keresések tévesen „Az oldal megváltozott” hibával álltak le. A Norma most az új terméklistából is kiolvassa a cikkeket, árakat és szállítási információkat.
- Tesztverzió: **Alkatrész azonosítása** panel a keresés fölött, külön jelöléssel és halvány lila kerettel. Másold be az ajánlatkérő e-mail szövegét (magyarul vagy románul), és a Norma kiolvassa belőle a járművet (gyártmány, típus, évjárat, alvázszám), a kért alkatrészeket (tengely, oldal, darabszám), valamint a szövegben szereplő cikkszámokat. Azt is megmondja, mit kell még megkérdezni a megrendelőtől (pl. alvázszám, első vagy hátsó tengely). Minden felismert adat átírható.
- Saját nyilvántartás: a korábban azonosított alkatrészeket (jármű, alkatrész, cikkszám) a Norma megjegyzi, és ugyanahhoz az alvázszámhoz, típushoz vagy gyártmányhoz legközelebb felajánlja őket. A meglévő listádat CSV-ből töltheted be: a panelen letöltheted a sablont, Excelben kitöltheted, majd importálhatod.
- A talált cikkszám egy gombnyomással a keresett alkatrészek közé kerül, és a keresés az utángyártott megfelelőket is megmutatja. A gyári katalógusokat (partslink24, 7zap, Diesel Technic, Inter Cars, Sampa) a panelről nyithatod meg.

## 2026-10-14-0003 — 2026-10-13

- Dubhe és Jarex: ha a webshop megszakította a bejelentkezést, eddig tévesen „Az oldal megváltozott” hiba jelent meg. Most a Norma a mentett belépési adatokkal magától újra bejelentkezik (ha nincsenek mentve, „Bejelentkezés szükséges” jelenik meg). A Jarexnél egy elakadt bejelentkezés miatt a webshop minden oldala hibát adott, a bejelentkező ablak is; a Norma ezt most felismeri, és új bejelentkezést kezd.
- Az EUTruckParts, a saját webshopunk, külön szerepel az eredményekben: az oszlopa sötétkék keretet és „Saját webshop” címkét kapott, a szürke sorban pedig a saját eladási árunk látszik. A versenytársak ára alatt az is ott van, hány százalékkal olcsóbbak (piros) vagy drágábbak (zöld) nálunk. A legolcsóbb ajánlat már sosem a saját webshopunk, hanem mindig egy versenytárs; a jobb szélső oszlop azt is kiírja, hány százalékkal van a saját árunk alatt vagy felett.
- Összesítés: új „Saját webshop” oszlop mutatja a saját árunkat, és hogy nálunk a legolcsóbb-e az alkatrész, vagy egy versenytárs olcsóbban adja („Versenytárs alákínál”). Az Excel-exportban is megjelenik, az összes ajánlat listájában pedig a saját webshop sorai „(saját webshop)” jelölést kapnak.
- AutoS, Hidropneumat és Sampa: a szóközzel írt cikkszámokat (például W 610/6 vagy 04E 121 600 BD) ezek a webshopok szavanként keresik, ezért eddig a sok, oda nem illő találat miatt a keresés hibával leállt. Most a Norma szóközök és írásjelek nélkül is rákeres, így megtalálja a pontos cikket, vagy „nincs találat” az eredmény.
- Martex: egy lassú vagy félbeszakadt automatikus bejelentkezés után a Norma tévesen hibásnak jelölhette a mentett jelszót. Most csak akkor teszi ezt, ha a webshop kiírja, hogy a jelszó hibás. Ha a kártyán hibás jelszót látsz, pedig a jelszó jó, nyomd meg az „Újra megpróbálom” gombot.
- Opoltrans: ha sok egymás utáni keresés után a webshop ideiglenesen korlátozza a lekérdezéseket, ez egyszerű keresési hibaként jelenik meg, nem „Az oldal megváltozott” figyelmeztetésként. Kis idő múlva próbáld újra.
- Auto Brand: ha a webshop egy kódra semmit nem talál (például 04E 121 600 BD), eddig tévesen „Az oldal megváltozott” hiba jelent meg; most „nincs találat” az eredmény.

## 2026-10-14-0000 — 2026-10-13

- own webshop as reference price; fix dubhe/jarex signed-out detection

## 2026-10-01-0013 — 2026-09-30

- update supplier logins

## 2026-09-28-2229 — 2026-09-28

- Auto Brand: ha a webshop egy kódra semmit nem talál (például 04E 121 600 BD), eddig tévesen „Az oldal megváltozott” hiba jelent meg; most „nincs találat” az eredmény.

## 2026-09-28-2209 — 2026-09-28

- Stabilabb bejelentkezés: a bejelentkezett webshopok böngészője az összehasonlítás után nyitva marad (láthatatlanul vagy a tálcán, kis méretben), így a következő keresés ugyanabban a bejelentkezésben folytatódik, és nem kell újra belépni. A Norma tízpercenként ránéz ezekre a webshopokra, hogy a bejelentkezés ne járjon le; egy óra használaton kívül bezárja őket. Ha egy ilyen ablakot bezársz, a következő keresés újat nyit.
- Ha egy webshop keresés közben kiléptet, a Norma a mentett belépési adatokkal újra bejelentkezik, egy összehasonlításon belül szükség esetén többször is, amíg a webshop elfogadja az adatokat. A webshop által elutasított jelszót továbbra sem küldi el újra.
- A Bárdi ablaka keresés közben továbbra is előtérben van, két összehasonlítás között viszont a tálcára kerül.
- Inter Cars és HIFI FILTER: a Cloudflare automatikus ellenőrzését („Just a moment…”) néhány másodpercig kivárjuk, és ha magától eltűnik, a keresés folytatódik. Ha kattintást kér, továbbra is a kártyáról megnyitott bejelentkező ablakban kell elvégezni.
- Unix Auto, eOriginal és Jarex: a sikertelen automatikus bejelentkezést csak akkor tekintjük hibás jelszónak, ha a webshop ezt ki is írja. Eddig ilyenkor a mentett belépés kikapcsolódhatott; ha a kártyán még hibás jelszót látsz, nyomd meg az „Újra megpróbálom” gombot.

## 2026-09-25-1943 — 2026-09-25

- A webshopok kártyái kisebbek lettek: ha minden rendben van, csak a név, egy zöld „Bejelentkezve” jelzés és két kis gomb látszik. Ha teendő van (bejelentkezés, ellenőrzés, hiba), a kártya kinyílik, és leírja, mit kell tenni. A megnyitott fül egész kerete a fül színét kapja, így görgetés közben is látszik, melyik csoportot nézed.
- Az „Új összehasonlítás” rész átláthatóbb lett: a beírási minta közvetlenül a mezőben látszik, a CSV-importálás és az alkatrészek száma a mező alján van, a keresés típusa és az árak kapcsolóként választhatók, az indítás gombja pedig mellette mondja meg, mit fog keresni. A korábbi összehasonlítások választója a fülek fölé került.
- Keresés közben az Auto Brand, AICAT, AutoS, Inter Cars és HIFI FILTER böngészőablaka nem ugrik többé előre: rögtön kis méretre (a tálcára) kerül, így nem veszi el a fókuszt attól, amin éppen dolgozol. A Bárdi ablaka továbbra is előtérben nyílik meg, mert kis méretben az árak beolvasása jóval lassabb lenne. A kártyáról megnyitott bejelentkező ablakok előtérben maradnak.
- Összesítés: a legolcsóbb versenytársi és beszállítói ajánlat mellett a termék képe is látszik (kattintásra nagyban nyílik meg), a cikkszám melletti ikon pedig a webshop termékoldalát nyitja meg.
- Inter Cars és HIFI FILTER: az ajánlatok termékképe és termékoldal-linkje eddig nem jelent meg, most megjelenik.
- Suder: a „Notify when available” jelölésű termékek nem számítanak többé „nem rendelhetőnek”: a webshop ezeknél a fiókteleppel való egyeztetést kéri, ezért ellenőrizendőként jelennek meg. Az „Available 2-7 days” jelölésű termékek pár napon belül szállíthatóként jelennek meg.
- Suder: ha a keresésre egyetlen termék van, a webshop rögtön a termékoldalt nyitja meg; ilyenkor eddig „Az oldal megváltozott” hibát kaptál, most a terméket ugyanúgy beolvassuk, mint a találati listában.
- Új beszállító: **Sampa** (a török teherautóalkatrész-gyártó Sampa Connect webshopja, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat; a webshop bejelentkezése egy napig érvényes, ezért érdemes elmenteni őket, hogy a Norma magától újra bejelentkezhessen. A fiókod nettó egységárát hasonlítjuk össze. A Sampa saját cikkszámára keresve pontos találatot kapsz; OEM- vagy más gyártói számra keresve azok a Sampa-termékek, amelyeket a webshop ennek a számnak a megfelelőjeként listáz, OEM megfelelőként jelennek meg. Ha a termék csak másik Sampa-raktárban van készleten, a raktár szállítási határideje (pl. 10–15 nap) szerepel mellette; a „rendelésre” jelölésű termékeket ellenőrizni kell.

## 2026-09-25-1427 — 2026-09-25

- Új beszállító: **Hidropneumat** (horvát teherautó-, hidraulikai és pneumatikai alkatrészek, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. A fiókod árát hasonlítjuk össze: a webshop a rendeléseidre nem számol áfát, ezért nettó árként kezeljük. A webshop nem jelöl OEM megfelelőket, és a keresése a termékek nevében és leírásában is keres, ezért a más cikkszámú találatok (például a kódot tartalmazó szűrőkészletek) bizonytalanként, átnézésre jelennek meg.
- Inter Cars: a sok webshopot egyszerre kereső összehasonlításban a keresés ritkábban szakad meg „Az oldal megváltozott” vagy „Keresés sikertelen” hibával; a lassabban betöltődő árakra tovább várunk.
- Inter Cars: a gyári alkatrészek („OE HONDA”, „OE OPEL” …) gyártója az autógyártó neve, így ha a keresésben gyártót is megadsz (pl. Honda), a gyári cikk pontos találatnak számít.
- Unix Auto: a gyári alkatrészeknél a webshop nem adja meg a cikkszámot, ezért ezek nem számíthatnak pontos találatnak; az ajánlatnál ezt külön jelezzük.
- A webshopok „Keresésben” jelölése megmarad: amit kiveszel a keresésből, az az oldal frissítése és az újraindítás után is kimarad, amíg vissza nem jelölöd.
- Új beszállító: **Winkler** (német teherautó-, busz- és mezőgazdasági alkatrészek, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. Az áfa nélküli vevői árat hasonlítjuk össze; más gyártó cikke akkor számít OEM megfelelőnek, ha a webshop szerint a keresett kódon keresztül találta meg.
- Új beszállító: **DieselDR** (magyar teherautó- és buszalkatrészek, forintban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. A nettó eladási egységárat hasonlítjuk össze; OEM megfelelőnek azok a cikkek számítanak, amelyeket a webshop a keresett cikk termékoldalán alternatívaként listáz. A webshop nem ad meg gyártót, ezért a gyártó üres marad.
- Új beszállító: **Martex** (lengyel teherautó-alkatrészek, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. A nettó vevői árat hasonlítjuk össze, ha a webshopban a „Prices client” (vevői árak) megjelenítés van beállítva. Egy kód keresése itt fél percig is eltarthat, mert az OEM megfelelőket egyenként ellenőrizzük a webshop termékadatlapjain.
- Új beszállító: **AutoS** (lengyel teherautó-alkatrészek, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. A kereséskor egy böngészőablak nyílik meg, mert a webshop a háttérben futó böngészőt nem engedi be. A nettó vevői árat hasonlítjuk össze; más gyártó cikke akkor számít OEM megfelelőnek, ha a webshop a keresett kód katalógusszáma alatt vagy helyettesítőjeként listázza.
- Új beszállító: **Suder** (lengyel teherautó- és pótkocsi-alkatrészek, euróban), a Beszállítók fülön. A kártyáján jelentkezz be, vagy add meg a belépési adataidat. A nettó árat hasonlítjuk össze; ha a webshop a nettó és a bruttó árat azonosnak mutatja, azt az ajánlatnál jelezzük. Más gyártó cikke csak akkor számít OEM megfelelőnek, ha a webshop termékoldala a keresett kódot a cikk számai között listázza.
- A **Vos Truckparts** a Beszállítók fülre került: az árai az összesítésben a beszállítói oldalon szerepelnek.
- Új **Összesítés** a fülek alatt: alkatrészenként a legolcsóbb versenytársi és beszállítói ár egymás mellett, a különbséggel RON-ban és százalékban (zöld: a beszállító olcsóbb, piros: egy versenytárs olcsóbb). Saját Excel-exportja van.
- Közös keresés: a keresőmező a lap tetejére került, és egy összehasonlítás egyszerre keres a versenytársaknál és a beszállítóknál. Alatta a **Versenytársak** és a **Beszállítók** fül a webshopok kártyáit és az eredményeket csoportonként, külön mutatja; az Excel- és CSV-export az éppen nyitott fül eredményét tartalmazza. A korábbi összehasonlítások a keresőmező alatti listából választhatók.

## 2026-09-24-1336 — 2026-09-24

- Inter Cars és HIFI FILTER: javítottuk az ismétlődő emberi ellenőrzést okozó böngészőindítást. Bejelentkezéskor a webshop önálló böngészőablakban fut. Az ellenőrzés és a belépés után hagyd nyitva az ablakot, majd a Normában válaszd a **Mentés és böngésző bezárása** gombot. Csak a sikeres bejelentkezést mentjük; egy félbehagyott ellenőrzést nem jelölünk késznek.
- Új versenytárs: **AICAT (Augsburg)**. A saját nettó és bruttó árakat, a raktárkészletet és a webshop által jelölt alternatívákat is lekérjük. A bejelentkezés és a keresés külön, látható böngészőablakban fut; a belépési adatok a kártyán elmenthetők.
- Az Excel-exportban új munkalap: **Legolcsóbb ajánlatok**. Alkatrészenként egy sort tartalmaz, a legolcsóbb ajánlattal (ugyanazzal, amelyet a táblázat „Legolcsóbb ajánlat” oszlopa mutat). Az összes ajánlat továbbra is az első munkalapon található.
- EUTruckParts: megbízhatóbb keresés, amikor a webshop lassan válaszol. A Norma tovább vár az első találati oldalra, a további oldalakat egyszerre tölti be, és ha ezek közül egy nem érkezik meg időben, a már beolvasott találatokat megtartja, jelezve, hogy a lista hiányos lehet.
- A legolcsóbb ajánlat kiemelése (a soronkénti halványzöld is) csak olyan ajánlatra kerül, amelynél a webshop készletet vagy szállítási határidőt ad meg. Ha egy nem elérhető vagy ismeretlen elérhetőségű ajánlat olcsóbb lenne, szaggatott keretes sárga cella jelzi („legolcsóbb, nem elérhető” / „legolcsóbb, elérhetőség ismeretlen”), és a „Legolcsóbb ajánlat” oszlop is kiírja az árát és a webshopot. Ilyenkor az Excel- és CSV-exportban is az elérhető ajánlat kapja a legolcsóbb jelölést.
- A webshopok paneljének tetején új **Mind keresésben** pipa: egy kattintással kijelölheted vagy kiveheted a fül összes webshopját.
- Vos Truckparts: a webshop csak a raktáron lévő alkatrészeket listázza, ezért minden megtalált alkatrész „Készleten” jelzést kap. A darabszámot és a szállítási határidőt a webshop nem adja meg, ezek továbbra is ismeretlenek.

## 2026-09-24-1033 — 2026-09-24

- EUTruckParts: a keresés közvetlenül a találati oldalon indul, és tovább vár a lassan válaszoló webshopra, így elkerüli a kezdőoldal betöltésénél tapasztalt időtúllépést.
- Inter Cars és HIFI FILTER: a kártyáikon már elmenthető a felhasználónév és a jelszó. A Norma a mentett adatokkal bejelentkezik; az Inter Cars kétlépcsős belépését is kezeli. A Cloudflare emberi ellenőrzését továbbra is kézzel kell elvégezni.
- Bárdi Auto: javítottuk az automatikus bejelentkezést, hogy a Norma a rejtett belépési panelt is megnyissa a mentett adatok kitöltése előtt.
- Auto Brand: lejárt munkamenetnél a Norma a mentett adatokkal újra bejelentkezik, és folytatja az összehasonlítást. Javítottuk a sikeres belépés után jelentkező téves „bejelentkezés szükséges” leállást.
- HIFI FILTER: a kártya a többi webshopéval azonos kezelőelemeket használ; eltávolítottuk a külön emberi ellenőrzés gombot. A sikeres bejelentkezés-ellenőrzés után már nem marad tévesen „Bejelentkezés szükséges” állapotban.
- Új versenytárs: **HIFI FILTER**. A kártyáján nyisd meg a bejelentkezést, és a webshop ablakában lépj be; az esetleges Cloudflare-ellenőrzést is ott végezd el. A keresés a saját nettó árakat, az elérhetőség jelzését és a HIFI által megadott megfelelőket olvassa. Ugyanaz a szűrő több gyártói hivatkozás esetén is csak egyszer jelenik meg.
- Új versenytárs: **Inter Cars**. A kártyáján nyisd meg a bejelentkezést, és a webshop ablakában lépj be; az esetleges Cloudflare-ellenőrzést is ott végezd el. A keresés látható böngészőablakban fut, a saját nettó és bruttó árakat, készletet és az Inter Cars által jelölt OEM megfelelőket olvassa.
- Auto Brand: a raktáron lévő alkatrész mostantól „Ma” elérhetőként és a készlet mennyiségével jelenik meg (melyik raktárban hány darab van). Eddig tévesen a szállítási időt mutattuk (például 14 nap), akkor is, ha az Auto Brand raktárában volt belőle.
- A webshopok két fülre kerültek az oldal tetején: **Versenytársak** és **Beszállítók**. Az Opoltrans mostantól a Beszállítók között van. Mindig a nyitott fül webshopjainál keresünk, és mindkét fülnek saját előzménye van: a korábbi összehasonlítások a Versenytársak fülön maradnak, a Beszállítók fül üresen indul. A Norma megjegyzi, melyik fül volt utoljára nyitva.
- Új versenytárs: **Unix Auto**. A kártyáján add meg a belépési adataidat (partnerkód vagy e-mail és jelszó), utána az összehasonlítás a Unix Auto árait is lekéri.
- Új versenytárs: **Elit**. A kártyáján add meg a belépési adataidat, utána az összehasonlítás az Elit árait is lekéri. Az Elit maga jelzi, ha egy termék a keresett kód megfelelője, ezért ezek „OEM megfelelő” jelölést kapnak.
- Új versenytárs: **Jarex** (szűrők). A kártyáján add meg a belépési adataidat. A kék (kedvezményes) árat hasonlítjuk össze, nettóként; a szürke, áthúzott ár eredeti árként látszik. A Jarex által egy eredeti kódhoz sorolt termékek „OEM megfelelő” jelölést kapnak.
- Új, első helyen álló webshop: **EUTruckParts**. Nyilvános árak, bejelentkezés nélkül. Termékenként minden vásárlási lehetőség megjelenik: a saját készletről („Ma”) és a beszállítótól rendelhető („Pár nap”) is, a saját ára szerint.
- Új versenytárs: **Vos Truckparts** (DAF, Scania és Volvo teherautó-alkatrészek, új és használt, euróban). Ehhez nem kell bejelentkezni: a nyilvános webshopból olvassuk az árakat, a kártyáján ezért nincs belépés. A használt alkatrészeket „(használt)” jelöli.
- A kinyitott találatoknál minden ajánlat kártyáján a versenytárs neve mellett ott a logója is, így első ránézésre látszik, kié az ajánlat.

## 2026-09-23-0942 — 2026-09-23

- update news modal

## 2026-09-23-0919 — 2026-09-23

- A versenytárs kártyája rövidebb lett: az ellenőrzött bejelentkezésnél már csak a jelvény látszik, a hosszú magyarázó szöveg nélkül. Ha tennivaló van (nincs bejelentkezve, hiba, nyitva a bejelentkező ablak), a magyarázat továbbra is ott marad.
- Mindegyik versenytárs kártyáján megadhatod a belépési adataidat. Mentés után a mezők eltűnnek, és csak rövidített adatok látszanak (például `of***************ro` és `n**********************1`), hogy felismerd, melyik fiók és melyik jelszó van elmentve. Minden csillag egy rejtett karakter. A Norma titkosítva, csak ezen a gépen tárolja őket, a jelszót soha nem mutatja vissza, és ha lejár a munkamenet, magától bejelentkezik – a keresés nem szakad félbe.
- Ha a versenytárs nem fogadja el a mentett jelszót, a Norma nem próbálkozik újra vele, hanem szól, hogy frissítsd. Így nem zárolják a fiókodat. Az „Újra megpróbálom” gombbal újra engedélyezheted, ha közben rendbe jött.
- Új versenytárs: **Dubhe**.
- Új versenytárs: **Auto Brand**. A kártyáján jelentkezz be egyszer; a keresés saját böngészőablakban fut, ezért ilyenkor megjelenik egy ablak.
- Új versenytárs: **Materom**. A kártyáján jelentkezz be egyszer, utána az összehasonlítás a Materom árait is lekéri.
- Az összehasonlítás csak akkor indítható, ha minden kijelölt versenytársnál van mentett bejelentkezés; a gomb addig inaktív, és kiírja, hol kell még bejelentkezni. Így nem megy el felesleges futással az idő.
- A bejelentkezésre váró versenytárs kártyája most pirossal kiemelve látszik, „Bejelentkezés szükséges” felirattal.
- Az „Összehasonlítás indítása” gomb futás közben „Keresés leállítása” gombbá változik, így ugyanott állítható le, ahol elindult. Külön leállító gomb már nincs.
- Ha menet közben derül ki, hogy egy versenytárs bejelentkezése lejárt, a Norma azonnal leállítja az egész keresést, és megírja, melyik versenytársnál kell újra bejelentkezni. A addig lekért eredmények megmaradnak.
- Az ár nélküli találatok (katalógustételek, „ár kérésre” sorok) már nem jelennek meg sem a táblázatban, sem az Excel- és CSV-exportban.
- A Materomnál egy alkatrészhez több szállítási lehetőség is tartozhat (különböző raktár, ár és határidő); a keresett cikkszámnál mindegyik megjelenik, így a legolcsóbb és a leghamarabb érkező is látszik.

## 2026-09-21-1415 — 2026-09-21

- update whats new

## 2026-09-21-1403 — 2026-09-21

- Frissítés után rövid összefoglalót mutat a Norma arról, mi változott.
- A korábbi „beszállító” megnevezés helyett mindenhol „versenytárs” szerepel.
- A fejlécben megjelenő **Frissítés** gombbal azonnal telepíthető az új kiadás; ha valaki éppen dolgozik a Normában, nem indul újra magától.
- A találati táblázat sorai megint egy vonalban vannak.

## 2026-09-21-1350 — 2026-09-21

- update release naming
- use competitor term instead of supplier

## 2026-09-21 — 2026-09-21

- fix release and publish

