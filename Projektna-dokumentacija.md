# Projektna dokumentacija

## 1. O projektu
Autori: Magdalena Markovinović, David Matijanić

Ovaj projekt je nastao kao ideja da se napravi aplikacija za knjižnicu koja će koristiti zaposlenicima za obavljanje posla, ali i članovima knjižnice koji će moći vidjeti neke informacije kao što su dostupnost knjiga. Ova aplikacija je zapravo klasična stolna aplikacija za knjižnice s proširenjem na javnu stranu tj. na članove knjižnice. Bitno je napomenuti da je aplikacija namijenjena da je koristi više naručitelja(knjižnica) iako će za ovaj projekt biti definiran samo jedan. Radi toga nam je potrebna uloga administratora kao korisničke podrške.
Shodno tome, aplikacija ima 3 vrste korisnika: običan korisnik (član knjižnice), zaposlenika i administratora sustava.
* Administrator - administratori su razvojni tim aplikacije (u sklopu ovog projekta naš tim) te korisnička podrška. Uloga administratora jedina može registrirati nove zaposlenike knjižnice na sljedeći način: kupnjom našeg softvera administratori dodaju knjižnicu i njene zaposlenike u bazu podataka. Ako postojeća knjižnica zaposli novog zaposlenika ili otpusti postojećeg, kontaktira administratore koji podešavaju stanje u bazi podataka.
* Zaposlenik knjižnice - uloga koja upravlja podacima o knjižnici tako da unosi informacije o knjigama i njihovu količinu, pregledava stanje posuđenih knjiga, posudbe i količinu. Također vide recenzije na knjige što pišu članovi knjižnice. Zaposlenici knjižnice jedini mogu registrirati nove članove tako što ti članovi moraju fizički doći u knjižnicu kako bi se izbjeglo lažno registriranje članova.
* Član knjižnice - uloga i korisnički podaci za svakog člana se dobivaju u knjižnici. Članovi mogu pregledavati sve knjige, posuđivati, rezervirati ukoliko knjiga nije na stanju, pisati recenzije, primati obavijesti i pisati zapisnik.


## 2. Projektni tim
Autori: Magdalena Markovinović

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime | Zaduženja
------------  | ------------------- | ----- | --------------------- | ----------------
David Matijanić | dmatijani21@student.foi.hr | 0016153844 | dmatijani | Administriranje sustava, Posudba knjiga, Vraćanje knjige.
Viktor Lovrić | vlovric21@student.foi.hr | 0016154953 | vlovric21 | Pretraživanje i filtriranje knjiga, Rezervacija knjige, Upravljanje katalogom knjiga
Domagoj Hegedušić | dhegedusi21@student.foi.hr | 0016153732 | dhegedusi21 | Pisanje i pregled recenzija, Statistika poslovanja, Digitaliziranje knjiga.
Magdalena Markovinović  | mmarkovin21@student.foi.hr | 0016155896 | mmarkoovin21 | Prijava i odjava, Upravljanje članstvom, Pisanje i čitanje obavijesti.
## 3. Plan projekta

### 3.1. Metodološki pristup
Autori: Magdalena Markovinović

Pregledavanjem korisničkih zahtjeva i dogovorom između članova tima zaključeno je da je najbolje odabrati vodopadni pristup kako bismo prvo razradili dokumentaciju, sve zahtjeve i skice i dobili detaljnu sliku sustava kojeg čemo razviti. Za pristup dizajniranju odabrali smo bottom-up pristup jer već u fazi planiranja imamo viziju entiteta koji će nam biti potrebni za izradu projekta. Faze vodopadnog pristupa kojeg ćemo provesti su: planiranje, analiza, dizajn, implementacija i testiranje.

### 3.2. Terminski plan projekta
Autori: Magdalena Markovinović

Faza razvoja | Opis | Rok
------------  | ------------------- | ----- 
Planiranje projekta | Analizirati i dokumentirati potrebe naručitenja, definirati početne funkcionalne zahtjeve kako bi se izradila detaljnija analiza | 24.10.2023.
Detaljna analiza zahtjeva | Detaljnije dokumentirati funkcionalne zahtjeve, popratiti zahtjeve dijagramima i naručitelju dostaviti okvirnu ponudu za projekt.  | 3.12.2023.
Dizajn arhitekture sustava | Izrada modela i dijagrama koji opisuju arhitekturu i rad programskog rješenja | 3.12.2023.
Implementacija programskog proizvoda i dizajn korisničkog sučelja  | Izgraditi arhitekturu sustava definiranu u projektnoj dokumentaciji i dizajnirati izgled aplikacije | 23.1.2024.
Testiranje aplikacije | Testirati sve slučajeve svih funkcionalnosti aplikacije | 28.1.2024.

### 3.3. Zaduženja članova tima
Autori: Magdalena Markovinović

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime | Zaduženja
------------  | ------------------- | ----- | --------------------- | ----------------
David Matijanić | dmatijani21@student.foi.hr | 0016153844 | dmatijani | Administriranje sustava, Posudba knjiga, Vraćanje knjige.
Viktor Lovrić | vlovric21@student.foi.hr | 0016154953 | vlovric21 | Pretraživanje i filtriranje knjiga, Rezervacija knjige, Upravljanje katalogom knjiga
Domagoj Hegedušić | dhegedusi21@student.foi.hr | 0016153732 | dhegedusi21 | Pisanje i pregled recenzija, Statistika poslovanja.
Magdalena Markovinović  | mmarkovin21@student.foi.hr | 0016155896 | mmarkoovin21 | Prijava i odjava, Upravljanje članstvom, Pisanje i čitanje obavijesti.

### 3.4. Izračun troškova
Autori: Magdalena Markovinović

Izračun troškova za aplikaciju MyLibra temelji se na broju potrošenih sati za svaku fazu razvoja.
Imamo 4 člana tima, svaki od njih ima 15 eura satnicu. Faze u razvoju aplikacije su trajale određeni broj sati: <br>
Planiranje projekta trajalo je 10 sati. <br>
Detaljna analiza zahtjeva trajala 30 sati. <br>
Dizajn arhitekture sustava trajao je 30 sati. <br>
Implementacija programskog proizvoda i dizajn korisničkog sučelja je trajalo 200 sati. <br>

Dakle, za cjelokupnu izradu aplikacije potrebno je 270 sati rada.
Kada pomnožimo satnicu jednog programera dobijemo 4.050 eura za svakoga programera. Konačna cijena rada naših programera je 16.200 eura što je također i cijena našega proizvoda. U cijenu ne ulazi fizička edukacija jer se uz aplikaciju dolaze upute.

Cijena za održavanje i administraciju sustava ovisi o satnici našega administratora koja iznosi 7 eura po satu. Ukupna cijena održavanja iznositi će 1.120 eura mjesečno. Hitne intervencije (izvan radog vremena) se naplaćuju se 100 eura.

### 3.5. Ponuda naručitelju
Autori: Magdalena Markovinović

Naš naručitelj je Gradska knjižnica Varaždin. Naručitelj će koristiti ovu aplikaciju u jedinoj poslovnici koju ima. Shodno tome napravljena je ponuda:

Naziv proizvoda/usluge | Količina | Cijena | Ukupna cijena
------------  | ------------- | ----- | ------------
Stolna aplikacija MyLibra | 1 | 16.200 | 16.200 
Mjesečno održavanje aplikacije MyLibra | 1 | 1.120 | 1.120 
| | |Ukupno: | 17.320 eur
| | |PDV(25%) | 4.330 eur
| | |Ukupno za platiti | 21.650 eur

## 4. Izvješće o provedbi
Autori: 

NAPOMENA: Ovo pišemo kako radimo aplikaciju, ne odmah! Kao neke bilješke tokom izrade projekta.
