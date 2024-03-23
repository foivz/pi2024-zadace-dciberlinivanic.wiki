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

Softversko rješenje zamijenit će upravljanje, evidentiranje, analiziranje poslovanja "na papiru" i omogućiti naprednije i kvalitetnije analize, izvještaje i mogućnosti za unapređenje kvalitete poslovanja. Predlaže se izrada novog softverskog rješenja _Evaluation Manager_. Na temelju opisanog problema i očekivanja korisnika, softversko rješenje biti će orijentirano na dvije skupine korisnika. Prva skupina korisnika biti će zaposlenici koji će korištenjem softvera moći evidentirati, definirati, pratiti, pregledavati podatke o voznim linijama, redu, stanicama, voznom parku te pratiti stanje putnika unutar autobusa na određenima autobusnim linijama. Također, softver će imati implementirane funkcionalnosti vezane za sigurnost i logistiku koje će u svakom trenutku zaposleniku biti spremne dati podatke o lokaciji autobusa i broju putnika. Druga skupina korisnika su putnici kojima ce softver olakšati prikaz autobusnih linija i vremena dolaska, informacije o odredišnim stanicama. Softver će imati implementiranu mogućnost kupnje autobusnih karata na postavljenim kioscima u svrhu ubrzavanja procesa kupnje karata i rasterećivanja vozača autobusa. Softver će u svakom autobusu implementirati mogućnosti upotrebe čitača kartica koji će pridonjeti lakšem i bržem načinu kontrole putnika.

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

### 2.2. Funkcije proizvoda

### 2.3. Karakteristike korisnika

### 2.4. Ograničenja

### 2.5. Pretpostavke i ovisnosti

### 2.6. Ostalo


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













