# Specifikacija dizajna programskog proizvoda za sustav za upravljanje gradskim prijevozom putnika

## 2.1. Opis slučajeva korištenja
U ovom dijelu prikazan je dijagram slučajeva korištenja svih identificiranih funkcionalnih zahtjeva softverskog rješenja Sustav za upravljanje gradskim prijevozom putnika. Dijagram se sastoji od dvije uloge (zaposlenik, putnik) i 10 slučaja korištenja (funkcionalni zahtjevi). Od prikazanih 10 slučajeva korištenja u nastavku će biti prikazana detaljna specifikacija za dva slučajeva korištenja.

### 2.1.1. Dijagram slučajeva korištenja 

![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/95ecbae6-ad82-4cd4-97d8-5942483edf7d)

## 2.2. Specifikacija slučajeva korištenja _Definiranje vozila u voznom parku poduzeća_
### 2.2.1. Detaljna specifikacija _Definiranje vozila u voznom parku poduzeća_
U ovom dijelu navedena je detaljna specifikacija za slučaj korištenja _Definiranje vozila u voznom parku poduzeća_. Unutar tablice opisa navedeni su naziv, kratak opis, sudionici, okidač, preduvjet, stanje sustava nakon izvršenja, iznimke, stanje sustava nakon pojave iznimke, standardni proces te alternativni proces.

Naziv | Opis
-- | --
Naziv | Definiranje vozila u voznom parku poduzeća
Kratki opis | Zaposlenik unosi, mijenja ili briše vozila u voznom parku poduzeća unutar sustava. 
Sudionici | Zaposlenik
Okidač | Zaposlenik pristupa definiranju vozila u voznom parku.
Preduvjet | Zaposlenik je prijavljen u sustav svojim korisničkim podacima.
Stanje sustava nakon uspješnog izvršenja | Vozilo je uneseno u vozni park unutar sustava.
Iznimke | Unesena registracija ili broj vozila je već unesena.
Stanje sustava nakon pojave iznimke | Vozilo nije definirano unutar sustava.
Standardni proces |(1) Zaposlenik pristupa formi za definiranje vozila u vozni park. <br /> (2) Sustav prikazuje formu za unos vozila u vozni park. <br />(3) Vlasnik unosi  podatke o vozilu u formu. <br /> (4) Zaposlenik traži pohranu podataka o vozilu pritiskom na gumb Upiši. <br />(5) Sustav provjerava ispravnost unesenih podataka. <br /> (6) Sustav bilježi promjene i sprema podatke u svoju bazu podataka. <br /> (7) Sustav šalje obavijest o uspješnom spremanju podataka. <br /> (8) Zaposlenik zaprima obavijest. <br /> (9) Sustav zatvara formu za definiranje vozila u vozni park.
Alternativni proces | **A** <br />(1-2) Kao i standardni proces. <br /> (3) Zaposlenik mijenja ili briše vozilo iz voznog parka. <br /> (4 -9) Kao i standardni proces. <br /> **B** <br /> (1-3) Kao i standardni proces. <br /> (4) Zaposlenik odustaje od spremanja promjena. (5) Sustav zatvara formu bez spremanja promjena. <br /> **C** <br /> (1-3) Kao i standardni proces. <br /> (4) Zaposlenik unosi neispravne podatke o vozilu u formu. <br /> (5) Sustav prikazuje poruku pogreške. (6-10) Kao i standardni procese ( uvjet : zaposlenik je ispravio podatke o vozilu). 

### 2.2.2. Skice ekrana uključenih u _Definiranje vozila u voznom parku poduzeća_

Skice ekrana za slučaj korištenja _Definiranje vozila u voznom parku poduzeća_ sastoji se od forme koja u sebi sadrži podatke o vozilu koji se unosi, gumba za unos vozila ili za odustajanje od upisa, te rednog broja vozila koji se se unosi. Sustav tijekom unosa podataka provjerava njihovu točnost i postoji li navedeno vozilo u sustavu od ranije. Na kraju upisa sustav prikazuje poruku o uspješnosti upisa vozila u vozni park poduzeća. <br />
![Forma](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/fe984cd8-4d8c-4453-99a1-3577e6e21db8) <br />
![Popunjena forma](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/8dce3510-1cbf-4147-8372-c515a758056a)
![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/a3e63c44-31d9-4053-a777-a23fbb21876f)



### 2.2.3. Dijagram slijeda _Definiranje vozila u voznom parku poduzeća_

U ovom dijelu prikazan je dijagram slijeda razine dizajna za slučaj korištenja Definiranje vozila u vozni park. Dijagram prikazuje interakciju zaposlenika i sustava uz prikaz interne komunikacije između objekata sustava. Dijagram se sastoji od instanci Zaposlenik(uloga), FormaZaDefiniranjeVozila (stereotip sustava), RepozitorijVozilo(stereotip kontrole), Vozilo (stereotip entiteta) i PristupBazaPodataka (stereotip granice). Svi stereotipi i uloga povezani su porukama i odgovorima između njih. Zaposlenik komunicira s formom za unos podataka o vozilu, dok se sve ostale radnje poput dodavanja vozila, provjere ispravnosti, spremanja podataka događaju interno unutar samog sustava. Nakon provjere unesenih podataka, stvara se objekt Vozio koji se sprema u bazu podataka. Obavijest o uspješnom spremanju podataka vraća se zaposleniku pomoću entiteta Vozilo. U slučaju da zaposlenik pritisne gumb "Odustani"podaci se neće spremiti te će se forma zatvoriti.

![Definiranje vozila u vozni park](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/8a16b91d-feea-4102-ae61-f8fa43e3b131)


### 2.2.4. Dijagram aktivnosti _Definiranje vozila u voznom parku poduzeća_

U ovom dijelu prikazan je dijagram aktivnosti srednje razine detalja za slučaj korištenja _Definiranje vozila u vozni park_. U dijagram aktivnosti uključeni su zaposlenik i sustav za upravljanje gradskim prijevozom putnika. Slučaj započinje aktivnosti zaposlenika koji pristupa formi za definiranje  vozila. Nakon toga, zaposlenik unosi podatke i traži njihovo spremanje pomoću gumba "Upiši". Ukoliko je gumb pritisnut, uspostavlja se veza sa sustavom a u suprotnom zaposlenik pritišće gumb "Odustani" i forma za upis se zatvara. Sustav stupa u kontakt s bazom podataka te se vrši unos podataka o vozilu u sustav. Ukoliko su uneseni podaci ispravni, sustav sprema podatke , provjerava jesu li se podaci spremili te šalje povratnu poruku zaposleniku o uspješnosti spremanja.

![Dijagram aktivnosti - definiranje vozila ](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/98cee006-a2e1-4dcd-bcb8-d4fdc11bdf79)



### 2.2.5 Dijagram klasa _Definiranje vozila u voznom parku poduzeća_

U ovom dijelu prikazan je dijagram klasa za slučaj korištenja _Definiranje vozila u vozni park_. Na dijagramu definirano je četiri klase od kojih je jedna apstrakna. Apstraktna klasa PodacioVozilu sadrži sve ono što općenito vrijedi za svako vozilo. Klasa Vozilo nsaljeđuje atribute od klase PodacioVozilu te također sadrži svoje vlastite atribute. Klase Zaposlenik i TipVozila povezane su s klasom Vozilo vezom agregacije te one služe kao pomoćne klase iz kojih se uzimaju atributi Tip i Korime te se povezuju s istoimenim atributimau klasi Vozilo. Na dijagramu klasa prikazani su i repozitoriji koji služe za definiranje metoda koje omogućavaju pravilan rad s bazom podataka te potrebne funkcionalnosti za definirani slučaj korištenja.

![Dijagram klasa](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/4661a24d-3e92-463a-9eec-4a098e0fe0b2)



## 2.3. Specifikacija slučaja korištenja _Ispisivanje statističkog izvještaja autobusnih linija_
### 2.3.1. Detaljna specifikacija _Ispisivanje statističkog izvještaja autobusnih linija_

U ovom dijelu navedena je detaljna specifikacija za slučaj korištenja _Ispisivanje statističkog izvještaja autobusnih linija_. Unutar tablice opisa navedeni su naziv, kratak opis, sudionici, okidač, preduvjet, stanje sustava nakon izvršenja, iznimke, stanje sustava nakon pojave iznimke, standardni proces te alternativni proces.

Naziv | Opis
-- | --
Naziv | Ispisivanje statističkog izvještaja autobusnih linija.
Kratki opis | Sustav će omogućiti ispis statističkog izvještaja za autobusne linije.
Sudionici | Zaposlenik
Okidač | Zaposlenik pristupa generiranju izvještaja.
Preduvjet | Zaposlenik je prijavljen u sustav. <br /> Vozila su evidentirana u sustavu. <br /> Autobusne stanice su evidentirane u sustavu.
Stanje sustava nakon uspješnog izvršenja | Generiran je statistički izvještaj o autobusnoj liniji.
Iznimke | Nije primjenjivo.
Stanje sustava nakon pojave iznimke | Nije primjenjivo.
Standardni proces | (1) Zaposlenik traži generiranje izvještaja za određenu autobusnu liniju. <br /> (2) Sustav pokreće generiranje izvještaja. <br /> (3) Sustav dohvaća podatke za odabranu autobusnu liniju. <br /> (4) Sustav prikazuje podatke autobusne linije. <br /> (5) Zaposlenik traži zatvaranje statističkog izvještaja. <br /> (6) Sustav zatvara statistički izvještaj. 
Alternativni proces |  Nije primjenjivo

### 2.3.2. Skice ekrana uključenih u _Ispisivanje statističkog izvještaja autobusnih linija_.

Skice ekrana za slučaj korištenja _Ispisivanje statističkog izvještaja autobusnih linija_ sastoji se od forme koja u sebi sadrži okvir za odabir autobusne linije i mjeseca za koje zaposlenik želi prikaz statističkih podataka te prikaza podataka o broju operativnih autobusa na toj liniji, broju stanica,  podatke o najprometnijim stanicama, prosječnom broju putnika, prihodu i troškovima autobusa na toj liniji. Forma se sastoji od gumba "Generiraj izvještaj" koji služi za prikaz statističkih podataka odabrane linije. Nakon generiranja sadržaja, gumb se mijenja u "Ispis" koji pruža mogućnost ispisa dobivenih statističkih podataka u papirnati oblik.

![Forma](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/6c950954-74ca-446e-a233-921e8ea02919)

![Ispunjena forma](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/1e835d23-52b9-4b35-bb46-a58aaf369063)

### 2.3.3. Dijagram slijeda  _Ispisivanje statističkog izvještaja autobusnih linija_

U ovom dijelu prikazan je dijagram slijeda razine dizajna za slučaj korištenja _Ispisivanje statističkog izvještaja autobusnih linija_. Dijagram prikazuje interakciju zaposlenika i sustava uz prikaz interne komunikacije između objekata sustava. Dijagram se sastoji od instanci Zaposlenik(uloga), FormaZaGeneriranjeIzvještaja (stereotip sustava), KreatoraIzvještaja (stereotip sustava), RepozitorijPodataka(stereotip kontrole), Izvještaj (stereotip entiteta) i PristupBazaPodataka (stereotip granice) te poruka i odgovora između instanci. Zaposlenik komunicira sa sustavom preko forme za generiranje izvještaja. Nakon odabira autobusne stanice, unutar sustava se kreira statistički izvještaj podatka za odabranu liniju. RepozitorijPodataka čita podatke i baze podataka o odabranoj liniji za odabrani mjesec i pomoću tih podataka stvara objekt s tim podacima. KreatorIzvještaja primjenjuje matematičke formule za izračun statističkih podataka na temelju dohvaćenih podatka iz baze. Izvještaj se na kraju prikazuje zaposleniku koji može dobiveni sadržaj ispisati u papirnatom obliku.

![SD - Statistički izvještaj](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/30d71aef-277b-433e-89f2-c19907a90b65)


### 2.3.4. Dijagram aktivnosti _Ispisivanje statističkog izvještaja autobusnih linija_

U ovom dijelu prikazan je dijagram aktivnosti srednje razine detalja za slučaj korištenja _Ispisivanje statističkog izvještaja autobusnih linija_. U dijagram aktivnosti uključeni su zaposlenik i sustav za upravljanje gradskim prijevozom putnika. Slučaj započinje aktivnosti zaposlenika koji pristupa formi za generiranje izvještaja. Nakon toga, zaposlenik unosi željenu autobusnu stanicu i mjesec uz pomoć gumba "Generiraj izvještaj". Ukoliko je gumb pritisnut, uspostavlja se veza sa sustavom. Sustav stupa u kontakt s bazom podataka te se vrši dohvaćanje podataka o odabranoj autobusnoj stanici. Nakon dohvata podataka, KreatorIzvještaja kreira izvještaj i šalje ga formi za generiranje izvještaja koja ga prikazuje zaposleniku. Zaposlenik ima opciju odabrati gumb "Ispiši" kojim pokreće akciju ispisa izvještaja u papirnati oblik. Nakon završenog ispisa, sustav šalje poruku o uspješnom ispisu zaposleniku koji ju zaprima.

![Statistički izvještaj](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/f27c4c30-556b-4206-b242-c5f46e3e3a25)




### 2.3.5 Dijagram klasa _Ispisivanje statističkog izvještaja autobusnih linija_

U ovom dijelu prikazan je dijagram klasa za slučaj korištenja _Ispisivanje statističkog izvještaja autobusnih linija_. Dijagram sadrži 6 klasa i veze između svake od njih. Vezom kompozicije povezane su klase RepozitorijPodataka i klasa Podaci te klasa KreatorIzvještaja s klasom Izvještaj. Vezom agregacije povezane su klase RepozitorijPodataka s PristupBaziPodataka i klasom KreatorIzvještaja. Klasa Kreatorizvještaja povezana je s klasom FormaZaGeneriranjeIzvještaja vezom agregacije. 

![Statistički izvještaj](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/0dac40a8-0b6b-4acc-9ccd-c6188a682d9a)



## 2.4. Kompletan dijagram klasa

U ovom dijelu prikazan je kompletan dijagram klasa koji prikazuje sve klase definirane za analizirane slučajeve korištenja _Definiranje vozila u voznom parku poduzeća_ i _Ispisivanje statističkog izvještaja autobusnih linija_. Definiranje vozila u voznom parku i generiranje statističkog izvještaja za autobusne linije povezani su vezom agregacije  preko klase PristupBaziPodataka koju i jedan i drugi koriste putem RepozitorijVozila i RepozitorijaPodaci za ostvarivanje svojih funkcionalnosti. 

![Kompletan CD](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/c77be431-1259-49ed-ba90-559f0ec830fa)


## 2.5. Kompletan model podataka (ERA dijagram)

U ovom dijelu, prikazan je kompletan ERA model za slučajeve korištenja koji su bili detaljno analizirani. ERA model prikazuje entitete, njihove atribute i veze između entiteta. Sastoji se od  6 entiteta, a to su zaposlenik, obrazac za unos vozila, forma za generiranje izvještaja, baza podataka,  vozila i izvještaji.

![ERA](https://github.com/foivz/pi2024-zadace-dciberlinivanic/assets/162130804/d1715386-d166-4885-a9c2-2521362e2b54)


