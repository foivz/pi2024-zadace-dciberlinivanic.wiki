# Specifikacija softverskih zahtjeva za Sustav upravljanja gradskim prijevozom putnika


## 1. Uvod

### 1.1. Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za softver namijenjen sustavu za upravljanje gradskim prijevozom u gradu Varaždinu. Dokument je namijenjen razvojnom timu softverskog rješenja te upravi gradskog javnog prijevoza grada Varaždina koji su i naručitelji projekta. Ovaj dokument ima i svrhu ugovora između naručitelja (uprava gradskog javnog prijevoza u Varaždinu) i izvođača (odabranog poduzeća).

Struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 _Recommended Pracitce for Software Requirements specifications_.<sup>1</sup>

### 1.2. Opseg
Gradski autobusi Varaždin svakodnevno i redovito voze gradskim i prigradskim relacijama. Veliki 
broj putnika se oslanja na njihov gradski prijevoz kako bi na vrijeme stigli na posao, školu, liječniku,
te kako bi obavili različite obveze u gradu. Zbog toga je izuzetno važno kvalitetu usluge prijevoza 
održavati na visokoj razini. Kako bi unaprijedili poslovne procese njihove firme te podigli razine 
kvalitete usluge prema krajnjim korisnicima odlučili su digitalizirati njihovo poslovanje koje se 
trenutno vodi „na papiru“. 

Softversko rješenje zamijenit će upravljanje, evidentiranje, analiziranje poslovanja "na papiru" i omogućiti naprednije i kvalitetnije analize, izvještaje i mogućnosti za unapređenje kvalitete poslovanja. Predlaže se izrada novog softverskog rješenja _Sustav upravljanja gradskim prijevozom putnika_. Na temelju opisanog problema i očekivanja korisnika, softversko rješenje biti će orijentirano na dvije skupine korisnika. Prva skupina korisnika biti će zaposlenici koji će korištenjem softvera moći evidentirati, definirati, pratiti, pregledavati podatke o voznim linijama, redu, stanicama, voznom parku te pratiti stanje putnika unutar autobusa na određenima autobusnim linijama. Također, softver će imati implementirane funkcionalnosti vezane za sigurnost i logistiku koje će u svakom trenutku zaposleniku biti spremne dati podatke o lokaciji autobusa i broju putnika. Druga skupina korisnika su putnici kojima će softver olakšati prikaz autobusnih linija, vremena dolaska te informacije o odredišnim stanicama. Softver će imati implementiranu mogućnost kupnje autobusnih karata na postavljenim kioscima u svrhu ubrzavanja procesa kupnje karata i rasterećivanja vozača autobusa. Softver će u svakom autobusu implementirati mogućnosti upotrebe čitača kartica koji će pridonjeti lakšem i bržem načinu kontrole putnika.

Implementacijom i korištenjem softverskog rješenja očekuje se olakšani, kvalitetniji i moderniji svakodnevni rad zaposlenika te bolja i kvalitetnija usluga za korisnike gradskih autobusa Varaždin.

### 1.3. Definicije, akronimi i skraćenice

* **Javni prijevoz** - prijevoz koji je pristupačan svim korisnicima prijevoznih usluga pod jednakim uvjetima
* **Autobusna stanica** - mjesto za zaustavljanje autobusa koje služi ukrcavanju ili iskrcavanju putnika
* **Vozni park** - skup svih transportnih sredstava autotransportne organizacije (autobusi, teretna motorna vozila, tegljači, prikolice...)
* **Vozna linija** - linija na kojoj se obavlja prijevoz između početnog i završnog autobusnog stajališta
* **Vozni red** - akt koji sadrži: naziv prijevoznika, liniju na kojoj se obavlja linijski prijevoz u cestovnom prometu, vrstu linije, redoslijed autobusnih kolodvora i autobusnih stajališta i njihovu udaljenost od mjesta gdje počinje linija, vrijeme dolaska na autobusne kolodvore i vrijeme polaska s autobusnih kolodvora, odnosno autobusnih stajališta, režim održavanja linija, razdoblje u kojem se održava linija, te rok važenja voznog reda
* **Čitač autobusnih karata** - uređaj za kontrolu karata koji omogućuje kontrolu valjanosti autobusnih karata
* **Kiosk** - objekt na autobusnoj stanici namijenjen za prodaju karata za javni prijevoz. 
* **Jedinstvena vozna karta** - vozna karta koja putniku omogućava korištenje javnog linijskog prijevoza putnika u različitim granama prometa na području Republike Hrvatske
* **Softversko rješenje** - programski proizvod ili skup programa dizajniranih i razvijenih kako bi zadovoljio određene potrebe ili probleme korisnika
* **Baza podataka** - organizirana zbirka logički povezanih, pretražljivih i međusobno ovisnih podataka (informacija), pohranjena u nekom od računalno čitljivih medija.
* **Web servis** - aplikacija smještena na serveru, koja je pored osnovne namjene dizajnirana da podrži interakciju između dva uređaja preko mreže i omogući razmjenu informacija između njih
* **API (Application programming interface)** - skup određenih pravila i specifikacija koje programeri slijede tako da se mogu služiti uslugama ili resursima operacijskog sustava ili nekog drugog složenog programa kao standardne biblioteke rutina (funkcija, procedura, metoda), struktura podataka, objekata i protokola
* **Korisničko sučelje** - skup sredstava koja omogućuju interakciju između čovjeka i računala,programa ili sustava
* **GPS (Globalni položajni sustav)** - satelitski radionavigacijski sustav za određivanje položaja na Zemlji ili u njezinoj blizini
* **JSON (JavaScript Object Notation)** - tekstualni format za pohranu i prijenos podataka
* **XML (Extensible Markup Language)** - softverski i hardverski neovisan alat za pohranu i prijenos podataka
* **HTTP (Hypertext Transfer Protocol)** - protokol za prijenos hiperteksta
* **HTTPS (Hypertext Transfer Protocol Secure)** - ekstenizija HTTP protokola koja na sigurniji način prenosi podatke
* **NFC (Near Field Communication)** - skup bežičnih tehnologija kratkog dometa, za koje je obično potrebna udaljenost od 4 cm ili manje. Omogućuje dijeljenje malih količina podataka između NFC oznaka i uređaja s Androidom ili između dva uređaja.
* **POS uređaj** - računalni sustav za gotovinsku i bezgotovinsku naplatu na prodajnim mjestima
* **3G, 4G, LTE** -  generacije tehnologija širokopojasne mobilne mreže
* **RFID (radiofrekvencijska idnetifikacija)** - tehnički sustav koji omogućava automatsku identifikaciju nekog objekta bez kontakta s njime. Služi npr. za provjeru valjanosti karata u autobusima.
* **GDPR** (General Data Protection Regulation) - opći zakoni o zaštiti podataka donesenih od strane Europske unije 

### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument opisa problemske domene
3. Zakon o prijevozu u cestovnom prometu, 2022, [Online], Available: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu
4. Hrvatska enciklopedija, 2024, [Online], Available: https://enciklopedija.hr/
5. W3Schools, 2024, [Online], Available: https://www.w3schools.com/ 

### 1.5. Struktura dokumenta

U **poglavlju 2** softversko rješenje stavljamo u kontekst i opisujemo interakciju s korisnicima, sustavima, hardverom i komunikacijskim tehnologijama. Opisujemo osnovne funkcije, karakteristike korisnika, ograničenja te pretpostavke i ovisnosti koje mogu utjecati na softversko rješenje.

U **poglavlju 3** specificiramo i definiramo funkcionalne zahtjeve rješenja na razini prikladnoj za dizajnere i programere u svrhu osmišljavanja i implementiranja rješenja te timu testera ua osmišljavanje testnih slučajeva.

U **poglavlju 4** specificiramo i definiramo nefunkcionalne zahtjeve za softversko rješenje koje razvojni tim mora uzeti u obzir prilikom osmišljavanja arhitekture te odabira tehnologija i pristupa.

U **poglavlju 5** vizualiziramo način interakcije korisnika i softverskog rješenja skiciranjem korisničkog sučelja.



## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
Softversko rješenje nije u potpunosti samostalno i neovisno već je u određenim funkcionalnostima ovisan o tehnologijama i vanjskim sustavima. Softversko rješenje bi zajedno s funkcionalnostima tvorio sustav u kojem postoje razna sučelja i odnosi između njih. Dio rješenja vezanih za rad zaposlenika bio bi povezan s relacijskom bazom podataka za pohranu informacija o vozilima, stanicama, voznim linijama i redu, putnicima...  Sigurnost je ključan element sustava, tako da bi rješenje moralo biti povezano s sigurnosnim sustavima kao što su kontrola pristupa, video nadzor te prikaz u stvarnom vremenu. Komunikacija s GPS uređajima u autobusim ostvarila bi se pomoću web servisa ili API-ja. Za praćenje lokacija autobusa i prikaza u korisničkom sučelju sustav mora postići integraciju s nekim od pružatelja usluga za praćenje vozila (GPS). Korisničko sučelje jedan je od najbitnijih dijelova softverskog rješenja. Sučelje se može realizirati u obliku  mobilne aplikacije ili web sučelja za korisnike koji će sadržavati informacije o ključnim elementima vezanim za gradski prijevoz. Rješenje mora sadržavati sustav za naplatu karata koji će osigurati provedbu, evidenciju i pohranu transkacija u skladu s pravilima i zakonom.

Softversko rješenje mora koristiti hardver i komunikacijske tehnologije za uspješno izvođenje svih funkcionalnosti. Svako vozilo moralo bi sadržavati GPS prijemnik preko kojeg bi vozilo slalo svoje lokacijske podatke u određenom formatu (JSON,XML) putem protokola (HTTP, HTTPS) na server pomoću određene mreže (3G, 4G, LTE). Sustav za naplatu unutar kioska na autobusnim stanicama morao bi sadržavati tablet ili terminal s ekranom osjetljivim na dodir, skenerima za plaćanje (NFC) i POS uređajima. Komunikacija kioska s serverom odvijala bi se bežičnim putem, upotrebom Wi-Fi ili neke druge mreže(3G, 4G, LTE) koristeći HTTPS protokol. Čitač karata koristio bi RFID čitač koji bi omogućio putnicima očitavanje kartice prilikom ulaska te bi također sadržavao dijelove za provjeru klasičnih papirnatih autobusnih karata. Komunikacija između karata i čitača odvijala bi se putem radio frekvencijskog signala prislanjanjem karte na čitač ili u slučaju papirnate karte mehaničkim sklopom unutar samog čitača. Obrada informacije o karti i potvrđivanje pristupa odrađivalo bi softversko rješenje. Korištenjem enkripcije podataka tijekom prijenosa podataka osiguralo bi dodatnu sigurnost u cjelokupnom procesu provjere karata. Korisnička sučelja za putnike bila bi realizirana kroz mobilne aplikacije koristeći pametne telefone ili tablete. Komunikacija između servera i aplikacije odvijala bi se putem interneta koristeći HTTPS protokol. Podaci bi se slali u JSON ili XML formatu.

### 2.2. Funkcije proizvoda

Naručitelji sustava za upravljanje gradskim prijevozom putnika očekuju od softverskog rješenja sljedeće mogućnosti:
* Ograničavanje pristupa informacijama
* Definiranje vozila u voznom parku
* Definiranje autbusnih stanica
* Definiranje voznih linija i voznog reda
* Praćenje  broja putnika u autobusima
* Prikaz lokacije autobusa na razini stanica (posljednja stanica)
* Ispis informacija o voznom parku, stanicama, linijama i voznom redu
* Informacije o linijama i vremenu dolaska na autobusnim stanicama
* Kupnja autobusnih karata na postavljenim kioscima
* Čitač karata u autobusima


### 2.3. Karakteristike korisnika

Korisnici softverskog rješenja su zaposlenici javnog prijevoza grada Varaždina i njihovi putnici.Softversko rješenje mora definirati prava korištenja i pristupa za svaku od navedenih uloga. Zaposlenici posjeduju nisku razinu računalne i tehničke pismenosti ali će sustav morati koristiti svakodnevno. Potrebno je osigurati jednostavnost i razumljivost cjelokupnog sustava kako sam sustav nebi narušavao efikasnost i kvalitetu rada zaposlenika. Druga uloga su putnici koji su u najvećoj mjeri umirovljenici. Putnici sustav neće korisiti svakodnevno poput zaposlenika ali također je nužno očuvati jednostavnost i jasnoću dostupnih informacija. Putnici mogu posjedovati visoku, srednju ili nisku razinu računalne i tehničke pismenosti. Prava pristupa i korištenja podijeljena su na te dvije uloge. Zaposlenici moraju imati najveću razinu prava u samom sustavu dok se putnicima razina prava mora ograničiti.  

### 2.4. Ograničenja

Softversko rješenje mora prikupljati, pohranjivati i obrađivati osobne podatke putnika što zahtjeva implementaciju sustava za zaštitu privatnosti. GDPR odredbe definiraju način korištenja i zaštite osobnih podataka kojih se razvojni tim mora pridržavati. Od softverskog rješenja očekuje se implementacija funkcionalnosti za pristup osjetljivim podacima.Zbog komunikacije sustava s drugim sustavima i korištenja hardvera pojavljuju se ograničenja u toj domeni. Ograničenja se pojavljuju u obliku ograničenja memorije ili procesora zbog hardverskih kapaciteta. Ograničenja povezivosti se pojavljuju u obliku ovisnosti o mobilnoj mreži, koja je nužna za komunikaciju s autobusima, u dijelovima grada s lošim signalom. Ograničenja se također pojavljuju u prilagodbi s zastarjelim ili nekompatibilnim tehnologijama poput sustava za navigaciju, naplatu, kontrolu karata... Ograničenja se također pojavljuju u domeni sigurnosti zbog prijenosa osjetljivih podataka.Kod dijela sustava za kupovinu karata na kioscima pojavljuju se ograničenja fiskalizacije koje sustav treba integrirati radi ispravne naplate i evidentiranja prihoda. Zbog korisnika softverskog rješenja, pojavljuju se ograničenja u domenama korištenja, jednostavnosti i preglednosti tijekom korištenja. Od izvođača se očekuje da softversko rješenje bude u skladu sa dobrim praksama struke. Naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade.


### 2.5. Pretpostavke i ovisnosti

Zahtjevi navedeni u ovom dokumentu podložni su promjenam u slučaju promjena zakonskih regulativa u navedenim domenama funkicionalnosti sustava. Zbog korištenja tehnologija i vanjskih sustava u slučaju izmjene u odabranoj tehnologiji zbog utjecaja poput digitalne transformacije, multimodalne integracije, autonomnih vozila, sigurnosti, urbanog planiranja i pametnih gradova mogu se očekivati promjene na razini softverskih zahtjeva.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Funkcionalni zahtjevi

Identifikator | FZ-1
-- | --
Zahtjev | Sustav će omogućiti pristup podacima samo autentificiranim korisnicima.
Obrazloženje | Sustav mora ograničiti pristup podacima poduzeća (vozni park,linije,red,putnici) tako da ih samo ovlaštene osobe smiju uređivati, pregledavati i unositi.
Način   provjere | Upisom ispravnih podataka za prijavu u sustav treba rezultirati korisnikovim daljnjim radom u sustavu. U slučaju neispravnog unosa podataka za prijavu sustav treba onemogućiti daljnji rad u sustavu.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Prijava u sustav](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/c6f39383-e451-4350-b3c0-1cb8e6b941a9)


Identifikator | FZ-2
-- | --
Zahtjev | Sustav će omogućiti definiranje vozila u voznom parku poduzeća.
Obrazloženje | Sustav mora omogućiti zaposlenicima unos postojećih i novih vozila koji su u vlasništvu poduzeća Gradski autobusi Varaždin kako bi se omogućilo praćenje karakteristika i stanja vozila u voznom parku.
Način   provjere | Upisom podataka o vozilu u sustav, lista s popisom svih vozila u voznom parku mora biti ažurirana, pohranjena i mora prikazivati dodano vozilo i omogućiti uređivanje.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Vozni red](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/33048cb9-c713-4342-963c-773e93378d99)

Identifikator | FZ-3
-- | --
Zahtjev | Sustav će omogućiti definiranje autobusnih stanica.
Obrazloženje | Sustav mora omogućiti zaposlenicima unos autobusnih stanica u sustav kako bi se mogao kreirati precizni vozni red i kasnija optimizacija rada autobusnih linija. 
Način   provjere | Upisom podataka o autobusnoj stanici lista autobusnih stanica mora biti ažurirana,pohranjena te mora omogućiti prikazivanje i uređivanje.
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Autobusne stanice](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/0460179b-b588-4549-9678-dfa90bb96576)

Identifikator | FZ-4
-- | --
Zahtjev | Sustav će omogućiti definiranje voznih linija i voznih redova.
Obrazloženje | Sustav mora omogućiti zaposlenicima unos voznih linija i voznih redova u sustav radi organizacije autobusnih stanica i učinkovitosti javnog prijevoza.  
Način   provjere | Korisnik će moći unijeti podatake o voznim linijama(naziv,polazišna i odredišna stanica, ruta, termin vožnje, trajanje vožnje) i voznim redovima (vrijeme polazaka i dolazaka na stanici na ruti). Sustav mora pohraniti podatke i omogućiti pregledavanje i uređivanje. 
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Vozni red](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/0ece318a-781f-4aab-b6ec-d155f3ac6b41)


Identifikator | FZ-5
-- | --
Zahtjev | Sustav će omogućiti prikaz lokacije autobusa na razini posljednje stanice.
Obrazloženje | Sustav mora omogućiti zaposlenicima i putnicima prikaz lokacije autobusa kako bi se povećala sigurnost i zaposlenicima olakšalo planiranje mogućih kašnjenja autobusa. Također, prikazom lokacije autobusa omogućiti će se putnicima lakše čekanje na autobusnim stanicama i olakšati odabir hoće li pričekati autobus ili krenuti pješice. 
Način   provjere | Korisnik bi putem aplikacije ili web sučelja dobio informaciju o zadnjoj stanici na koju je autobus stigao. Tijekom vožnje na određenoj liniji mogao bi provjeriti točnost prikaza na aplikaciji ili web sučelju.  
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Lokacija autobusa](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/1e7a99f2-36b3-4839-bf4a-1815b1ac4253)



Identifikator | FZ-6
-- | --
Zahtjev | Sustav će omogućiti kupnju autobusnih karata putem kioska na autobusnim stanicama.
Obrazloženje | Sustav mora omogućiti putnicima kupnju autobusnih karata putem kioska na autobusnim stanicama što će omogućiti fleksibilnost putnicima i olakšati proces kupovine karata. Uvođenjem ove funkcionalnosti povećava se korisničko iskustvo i dostupnost usluga javnog prijevoza. 
Način   provjere | Korisnik bi putem kioska odabrao kartu te izvršio plaćanje. Sustav mora izdati kupljenu kartu u fizičkom obliku i izdati račun za obavljenu kupnju.  
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene

Identifikator | FZ-7
-- | --
Zahtjev | Sustav će omogućiti ispis izvještaja o voznom parku, autobusnim stanicama, voznim linijama i voznom redu.
Obrazloženje | Sustav mora omogućiti zaposlenicima ispis podataka o voznom parku, autobusnim stanicama, voznim linijama i voznom redu zbog korištenja ispisanih podataka na poslovnim sastancima ali također i pružanju informacija korisnicima koji preferiraju fizičke kopije ili nemaju pristup digitalnim uređajima. 
Način   provjere | Korisnik će moći putem sučelja za ispis odabrati željene informacije za ispis. Sustav mora ispisati odabrane informacije na papir u formatu A4.  
Prioritet   [1-5] | 1
Izvor/Porijeklo | Dokument opisa problemske domene

![Ispis izvještaja](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/de5dd5ad-b48d-40c0-b45c-75bd2a80d47f)


Identifikator | FZ-8
-- | --
Zahtjev | Sustav će omogućiti integraciju čitača karata u autobuse radi provjere valjanosti karata.
Obrazloženje | Sustav mora omogućiti integraciju čitača karata u autobuse kako bi se smanjio broj neovlaštenih korištenja javnog gradskog prijevoza, ubrzao proces ukracaja putnik i rasteretilo vozača autobusa.
Način   provjere | Korisnik će moći skenirati autobusnu kartu i putem sučelja na čitaču dobiti potvrdnu informaciju ako je karta valjana. U slučaju nevaljanosti karte čitač mora izdati upozorenje u obliku zvuka i teksta na sučelju.  
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene

Identifikator | FZ-9
-- | --
Zahtjev | Sustav će omogućiti praćenje broja putnika u autobusima.
Obrazloženje | Sustav mora omogućiti zaposlenicima praćenje broja putnika u autobusima radi planiranja kapaciteta vozila, poboljšanja usluge, smanjenja gužve, učinkovitosti prijevoza i statističkog prikaza radi kasnijih analiza.
Način   provjere | Sustav mora koristiti ugrađene senzore na vratima autobusa. Tijekom vožnje će se provjeriti točnost prikupljenih podataka o broju putnika te će se provjeriti ispravnost sustava za obradu i pohranu informacija o broju putnika na aplikaciji ili web sučelju.  
Prioritet   [1-5] | 2
Izvor/Porijeklo | Dokument opisa problemske domene

![Prikupljanje podataka o broju putnika](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/4c0e80e9-f9ea-4db8-951c-36855cf01a44)


Identifikator | FZ-10
-- | --
Zahtjev | Sustav će omogućiti prikaz informacija o linijama na autobusnim stanicama.
Obrazloženje | Sustav mora omogućiti putnicima prikaz informacija o linijama na autobusnim stanicama kako bi se putnici mogli informirati kako doći do određene lokacije u gradu, moraju li presjedati i koliko bi to putovanje trajalo. Funkcionalnost će pridonjeti u odluci putnika hoće li pričekati autobus ili će do svojeg odredišta krenuti pješice. 
Način   provjere | Sustav u stvarnom vremenu na autobusnim stanicama u obliku informacijskog panela ili putem mobilne aplikacije mora prikazivati točne informacije o linijama i vremenima dolaska autobusa koje su unaprijed definirane u rasporedima vožnje.
Prioritet   [1-5] | 3
Izvor/Porijeklo | Dokument opisa problemske domene

### 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi sa najvećim prioritetom. To uključuje:

* **FZ-1** - Sustav će omogućiti pristup podacima samo autentificiranim korisnicima
* **FZ-2** - Sustav će omogućiti definiranje vozila u voznom parku poduzeća
* **FZ-3** - Sustav će omogućiti definiranje autobusnih stanica
* **FZ-4** - Sustav će omogućiti definiranje voznih linija i voznih redova
* **FZ-5** - Sustav će omogućiti prikaz lokacije autobusa na razini posljednje stanice
* **FZ-7** - Sustav će omogućiti ispis podataka o voznom parku, autobusnim stanicama, voznim linijama i voznom redu

U narednim verzijama planirana je realizacija ostalih zahtjeva:

* **FZ-6** - Sustav će omogućiti kupnju autobusnih karata putem kioska na autobusnim stanicama
* **FZ-8** - Sustav će omogućiti integraciju čitača karata u autobuse radi provjere valjanosti karata
* **FZ-9** - Sustav će omogućiti praćenje broja putnika u autobusima
* **FZ-10** - Sustav će omogućiti prikaz informacija o linijama na autobusnim stanicama

## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

**NFZ-1** - Sustav će osigurati korporativni stil koristeći dizajn prilagođen simbolima i bojama grada Varaždina.

### 4.2. Performanse softvera

**NFZ-2** - Sustav će osigurati brz odaziv tijekom prikaza informacija s maksimalnim vremenom odaziva do 3 sekunde.

### 4.3. Sigurnost i privatnost

**NFZ-3** - Sustav će osigurati visoku razinu zaštite korisničkih podataka koristeći smjernice GDPR-a.

### 4.4. Upotrebljivost softvera

**NFZ-4** - Sustav će osigurati jednostavnost i intuitivnost korisničkog sučelja za korištenje.

## 5. Skice zaslona

### 5.1. Skica zaslona za prijavu korisnika u sustav

![Prijava u sustav](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/c500c32c-38f3-4667-a6c9-c0cc3be55336)

### 5.2. Skica zaslona za definiranje vozila u voznom parku

![Vozni red](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/6d0aca1d-fa11-4193-971f-426ea13402d1)

### 5.3. Skica zaslona za definiranje autobusnih stanica

![Autobusne stanice](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/7fd08582-fde9-49ed-ab8b-468dd282e54c)

### 5.4. Skica zaslona za definiranje voznih linija i voznog reda

![Vozni red](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/6d4cb86b-b150-4aa9-b17b-1718544bc95a)

### 5.5. Skica zaslona za prikaz lokacije autobusa na razini posljednje stanice

![Lokacija autobusa](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/6249948c-d25f-4f4d-ad1c-a254bc61940e)

### 5.6. Skica zaslona za ispis izvještaja 

![Ispis izvještaja](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/6f51136a-5a9e-4349-8b35-4c2575a979de)

### 5.7. Skica zaslona za statistički prikaz broja putnika u autobusu 

![Prikupljanje podataka o broju putnika](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/22850696-36d6-47e7-ba84-b7218c86ab45)







