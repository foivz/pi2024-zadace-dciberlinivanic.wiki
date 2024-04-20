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

U ovom dijelu prikazan je dijagram aktivnosti srednje razine detalja za slučaj korištenja _Definiranje vozila u vozni park_. U dijagram aktivnosti uključeni su zaposlenik i sustav za upravljanje gradskim prijevozom putnika. Slučaj započinje aktivnosti zaposlenika koji pristupa formi za definiranje  vozila. Nakon toga, zaposlenik unosi podatke i traži njihovo spremanje pomoću gumba "Upiši". Ukoliko je gumb pritisnut, uspostavlja se veza sa sustavom a u suprotnom zaposlenik pritišće gumb "Odustani" i forma za upis se zatvara. 

### 2.2.5 Dijagram klasa _Definiranje vozila u voznom parku poduzeća_

## 2.3. Specifikacija slučaja korištenja <naziv UC2>
### 2.3.1. Detaljna specifikacija UC2
### 2.3.2. Skice ekrana uključenih u UC2
### 2.3.3. Dijagram slijeda UC2
### 2.3.4. Dijagram aktivnosti UC2
### 2.3.5 Dijagram klasa UC2

## 2.4. Kompletan dijagram klasa

## 2.5. Kompletan model podataka (ERA dijagram
