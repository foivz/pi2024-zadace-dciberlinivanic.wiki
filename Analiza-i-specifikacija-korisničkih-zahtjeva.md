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

Softversko rješenje zamijenit će upravljanje, evidentiranje, analiziranje poslovanja "na papiru" i omogućiti naprednije i kvalitetnije analize, izvještaje i mogućnosti za unapređenje kvalitete poslovanja. Predlaže se izrada novog softverskog rješenja _Sustav upravljanja gradskim prijevozom putnika_. Na temelju opisanog problema i očekivanja korisnika, softversko rješenje biti će orijentirano na dvije skupine korisnika. Prva skupina korisnika biti će zaposlenici koji će korištenjem softvera moći evidentirati, definirati, pratiti, pregledavati podatke o voznim linijama, redu, stanicama, voznom parku te pratiti stanje putnika unutar autobusa na određenima autobusnim linijama. Također, softver će imati implementirane funkcionalnosti vezane za sigurnost i logistiku koje će u svakom trenutku zaposleniku biti spremne dati podatke o lokaciji autobusa i broju putnika. Druga skupina korisnika su putnici kojima ce softver olakšati prikaz autobusnih linija i vremena dolaska, informacije o odredišnim stanicama. Softver će imati implementiranu mogućnost kupnje autobusnih karata na postavljenim kioscima u svrhu ubrzavanja procesa kupnje karata i rasterećivanja vozača autobusa. Softver će u svakom autobusu implementirati mogućnosti upotrebe čitača kartica koji će pridonjeti lakšem i bržem načinu kontrole putnika.

Implementacijom i korištenjem softverskog rješenja očekuje se olakšani, kvalitetniji i moderniji svakodnevni rad zaposlenika te bolja i kvalitetnija usluga za korisnike gradskih autobusa Varaždin.

### 1.3. Definicije, akronimi i skraćenice

* **Javni prijevoz** - prijevoz koji je pristupačan svim korisnicima prijevoznih usluga pod jednakim uvjetima
* **Autobusna stanica** - mjesto za zaustavljanje autobusa koje služi ukrcavanju ili iskrcavanju putnika
* **Vozni park** - skup svih transportnih sredstava autotransportne organizacije (autobusi, teretna motorna vozila, tegljači, prikolice...)
* **Vozna linija** - linija na kojoj se obavlja prijevoz između početnog i završnog autobusnog stajališta
* **Vozni red** - akt koji sadrži:naziv prijevoznika, liniju na kojoj se obavlja linijski prijevoz u cestovnom prometu, vrstu linije, redoslijed autobusnih kolodvora i autobusnih stajališta i njihovu udaljenost od mjesta gdje počinje linija, vrijeme dolaska na autobusne kolodvore i vrijeme polaska s autobusnih kolodvora, odnosno autobusnih stajališta, režim održavanja linija, razdoblje u kojem se održava linija, te rok važenja voznog reda
* **Čitač autobusnih karata** - uređaj za kontrolu karata koji omogućuje kontrolu valjanosti autobusnih karata
* **Kiosk** - objekt na autobusnoj stanici namijenjen za prodaju karata za javni prijevoz. 
* **Jedinstvena vozna karta** - vozna karta koja putniku omogućava korištenje javnog linijskog prijevoza putnika u različitim granama prometa na području Republike Hrvatske
* **Softversko rješenje** - programski proizvod ili skup programa dizajniranih i razvijenih kako bi zadovoljio određene potrebe ili probleme korisnika
### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998.
[Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2. Dokument opisa problemske domene
3. Zakon o prijevozu u cestovnom prometu, 2022, [Online], Available: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu

### 1.5. Struktura dokumenta

U **poglavlju 2** softversko rješenje stavljamo u kontekst i opisujemo interakciju s korisnicima, sustavima, hardverom i komunikacijskim tehnologijama. Opisujemo osnovne funkcije, karakteristike korisnika, ograničenja te pretpostavke i ovisnosti koje mogu utjecati na softversko rješenje.

U **poglavlju 3** specificiramo i definiramo funkcionalne zahtjeve rješenja na razini prikladnoj za dizajnere i programere u svrhu osmišljavanja i implementiranja rješenja te timu testera ua osmišljavanje testnih slučajeva.

U **poglavlju 4** specificiramo i definiramo nefunkcionalne zahtjeve za softversko rješenje koje razvojni tim mora uzeti u obzir prilikom osmišljavanja arhitekture te odabira tehnologija i pristupa.

U **poglavlju 5** vizualiziramo način interakcije korisnika i softverskog rješenja skiciranjem korisničkog sučelja.



## 2. Općeniti opis

### 2.1. Perspektiva proizvoda
Softversko rješenje nije u potpunosti samostalno i neovisno već je u određenim funkcionalnostima ovisan o tehnologijama i vanjskim sustavima. Softversko rješenje bi zajedno s funkcionalnostima tvorio sustav u kojem postoje razna sučelja i odnosi između njih. Dio rješenja vezanih za rad zaposlenika bio bi povezan s bazom podataka za pohranu informacija o vozilima, stanicama, voznim linijama i redu, putnicima...  Sigurnost je ključan element sustava, tako da bi rješenje moralo biti povezano s sigurnosnim sustavima kao što su kontrola pristupa, video nadzor te prikaz u stvarnom vremenu, web servisa ili API-ja za komunikaciju s GPS uređajima u autobusima. Za praćenje lokacija autobusa i prikaza u korisničkom sučelju sustav mora postići integraciju s nekim od pružatelja usluga za praćenje vozila (GPS). Korisničko sučelje jedan je od najbitnijih dijelova softverskog rješenja. Sučelje se može realizirati u obliku  mobilne aplikacije ili web sučelja za korisnike koji će sadržavati informacije o ključnim elementima vezanim za gradski prijevoz. Rješenje mora sadržavati sustav za naplatu karata koji će osigurati provedbu, evidenciju i pohranu transkacija u skladu s pravilima i zakonom.

Softversko rješenje mora koristiti hardver i komunikacijske tehnologije za uspješno izvođenje svih funkcionalsnosti. Svako vozilo moralo bi sadržavati GPS prijemnik preko kojeg bi vozilo slalo svoje lokacijske podatke u određenom formatu (JSON,XML) putem protokola (HTTP, HTTPS) na server pomoću određene mreže (3G, 4G, LTE). Sustav za naplatu unutar kioska na autobusnim stanicama moram bi sadrđavati tablet ili terminal s ekranom osjetljivim na dodir, skenerima za plaćanje (NFC) i POS uređajima. Komunikacija kioska s serverom odvijala bi se bežičnim putem, upotrebom Wi-Fi ili neke druge mreže(3G, 4G, LTE) koristeći HTTPS protokol. Čitač karata koristio bi RFID čitač koji bi omogućio putnicima očitavanje karte prilikom ulaska. Komunikacija između karata i čitača odvijala bi se putem radio frekvencijskog signala prislanjanjem karte na čitač. Obrada informacije o karti i potvrđivanje pristupa odrađivalo bi softversko rješenje. Korištenjem enkripcije podataka tijekom prijenosa podataka osiguralo bi dodatnu sigurnost u cjelokupnom procesu provjere karata. Korisnička sučelja za putnike bila bi realizirana kroz mobilne aplikacije koristeći pametne telefone ili tablete. Komunikacija između servera i aplikacije odvijala bi se putem interneta koristeći HTTPS protokol. Podaci bi se slali u JSON ili XML formatu.

### 2.2. Funkcije proizvoda

Naručitelji sustava za upravljanje gradskim prijevozom putnika očekuju od softverskog rješenja sljedeće mogućnosti:
* Ograničavanje pristupa informacijama
* Definiranje vozila u voznom parku
* Definiranje autbusnih stanica
* Definiranje voznih linija i voznog reda
* Pregled definiranih linija i voznih redova
* Praćenje  broja putnika u autobusima
* Prikaz lokacije autobusa na razini stanica (posljednja stanica)
* Ispis informacija o voznom parku, stanicama, linijama i voznom redu
* Informacije o linijama i vremenu dolaska na autobusnim stanicama
* Kupnja autobusnih karata na postavljenim kioscima
* Čitač karata u autobusima


### 2.3. Karakteristike korisnika

Korisnici softverskog rješenja su zaposlenici javnog prijevoza grada Varaždina i njihovi putnici.Softversko rješenje mora definirati prava korištenja i pristupa za svaku od navedenih uloga. Zaposlenici posjeduju nisku razinu računalne i tehničke pismenosti ali će sustav morati koristiti svakodnevno. Potrebno je osigurati jednostavnost i razumljivost cjelokupnog sustava kako sam sustav nebi narušavao efikasnost i kvalitetu rada zaposlenika. Druga uloga su putnici koji su u najvećoj mjeri umirovljenici. Putnici sustav neće korisiti svakodnevno poput zaposlenika ali također je nužno očuvati jednostavnost i jasnoću dosptupnih informacija. Putnici mogu sadržavati visoku, srednju ili nisku razinu računalne i tehničke pismenosti. Prava pristupa i korištenja podijeljena su na te dvije uloge. Zaposlenici moraju imati najveću razinu prava u samom sustavu dok se putnicima razina prava 
mora ograničiti.  

### 2.4. Ograničenja

Softversko rješenje mora prikupljati, pohranjivati i obrađivati osobne podatke putnika što zahtjeva implementaciju sustava za zaštitu privatnosti. GDPR odredbe definiraju način korištenja i zaštite osobnih podataka kojih se razvojni tim mora pridržavati. Od softverskog rješenja očekuje se implementacija funkcionalnosti za pristup osjetljivim podacima.Zbog komunikacije sustava s drugim sustavima i korištenja hardvera pojavljuju se ograničenja u toj domeni. Ograničenja se pojavljuju u obliku ograničenja memorije ili procesora zbog hardverskih kapaciteta. Ograničenja povezivosti se pojavljuju u obliku ovisnosti o mobilnoj mreži, koja je nužna za komunikaciju s autobusima, u dijelovima grada s lošim signalom. Ograničenja se također pojavljuju u prilagodbi s zastarjelim ili nekompatibilnim teknologijama poput sustava za navigaciju, naplatu, kontrolu karata... Ograničenja se također pojavljuju u domeni sigurnosti zbog prijenosa osjetljivih podataka.Kod dijela sustava za kupovinu karata na kioscima pojavljuju se ograničenja fiskalizacije koje sustav treba integrirati radi ispravne naplate i evidentiranja prihoda. Zbog korisnika softverskog rješenja, pojavljuju se ograničenja u domenama korištenja, jednostavnosti i preglednosti tijekom korištenja. Od izvođača se očekuje da softversko rješenje bude u skladu sa dobrim praksama struke. Naručitelj ne postavlja specifična ograničenja s obzirom na metodološki pristup, alate i tehnologiju izrade.


### 2.5. Pretpostavke i ovisnosti

Zahtjevi navedeni u ovom dokumentu podložni su promjenam u slučaju promjena zakonskih regulativa u navedenim domenama funkicionalnosti sustava. Zbog korištenja tehnologija i vanjskih sustava u slučaju izmjene u odabranoj tehnologiji zbog utjecaja digitalne transformacije, multimodalne integracije, autonomnih vozila, sigurnosti, urbanog planiranja i pametnih gradova mogu se očekivati promjene na razini softverskih zahtjeva.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. Funkcionalni zahtjevi

Identifikator | Jedinstveni identifikator zahtjeva.
-- | --
Zahtjev | Opis zahtjeva u obliku „Sustav će   omogućiti <funkcionalnost> <objekt> uz <ograničenja>“.   Stil pisanja treba biti ujednačen. Prilikom formulacije vodite se prihvaćenim   smjernicama za definiranje zahtjeva, kao npr. onima navedenim u INCOSE   Smjernicama za pisanje zahtjeva.
Obrazloženje | Obrazloženje zašto zahtjev   postoji/zašto je potreban.
Način   provjere | Kriterij provjere ili testni scenarij   koji će omogućiti utvrđivanje je li zahtjev ispunjen ili nije.
Prioritet   [1-5] | Prioritet zahtjeva (1 – najveći   prioritet, 5 najmanji prioritet)
Izvor/Porijeklo | Naziv dokumenta kojim je zahtjev   propisan ili dionika koji je podnio zahtjev.



### 3.1. Dinamika realizacije zahtjeva


## 4. Nefunkcionalni zahtjevi

### 4.1. Izgled softvera

### 4.2. Upotrebljivost softvera

### 4.3. Performanse softvera

### 4.4. Izvođenje softvera i okruženje

### 4.5. Sigurnost i privatnost

### 4.6. Ostalo

## 5. Skice zaslona













