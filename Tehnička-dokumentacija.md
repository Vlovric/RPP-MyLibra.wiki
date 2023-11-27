Autori:
- Viktor Lovrić
- David Matijanić

# Tehnička dokumentacija

## 1. Specifikacija korisničkih zahtjeva

### 1.1. Uvod
Autor: _David Matijanić_

#### 1.1.1. Svrha

Sljedeći dokument je specifikacija korisničkih zahtjeva za softver koji ima namjenu pomoći knjižničarima i korisnicima knjižnice. Knjižničari će imati uvid u inventar, članove knjižnice te će im općenito softver olakšavati posao vođenja knjižnice. Korisnici će moći pregledavati, rezervirati i posuđivati knjige te imati uvid u svoju članarinu. Dokument sadrži detaljno obrazložene funkcionalne i nefunkcionalne zahtjeve za softver koji su namijenjeni da budu razumljivi projektnom timu za izradu softvera, odnosno našem timu od 4 osobe:
- Domagoj Hegedušić
- Viktor Lovrić
- Magdalena Markovinović
- David Matijanić

Dokument također služi kao daljnja provjera izrađenog softvera, u fazi validacije i verifikacije, tako što opisuje i provedbu testiranja te sadrži potrebne podatke o testiranju.
Dokument je pisan tako da bude razumljiv i krajnjim korisnicima, odnosno zaposlecima knjižnica i njezinim članovima, koji će koristiti ovaj softver.

Dokument je temeljen na predlošku definiranom u dokumentu _IEEE 830-1998 Recommended Practice for Software Requirements Specifications_.

#### 1.1.2. Opseg

Softver zvan _MyLibra_ namijenjen je kao rješenje općenito za probleme vođenja knjižnica i upravljanja članovima i inventarom. Iako već postoje softveri za upravljanje knjižnicom te neke knjižnice imaju vlastitu unikatnu aplikaciju za svoje članove, ovo softversko rješenje pokušava te dvije strane objediniti u jedno rješenje, koje je skalabilno, modularno i prilagodljivo specifičnim zahtjevima svake knjižnice i njezinih članova.
Kada je uočen naveden problem, predložena je izgradnja softverskog rješenja koji će sve gore navedeno realizirati. Softver, nazvan _MyLibra_ automatizira rad knjižnice te uvodi one knjižnice koje koriste taj softver u digitalni svijet. Softver zamjenjuje ručno vođenje inventara i popis zaposlenika. Softver također omogućuje članovima knjižnice bolju povezanost sa knjižnicom, na taj način da je lakše upravljanje sa svojom članarinom te oni mogu stalno pregledavati sve knjige, obavijesti knjižnice i posudbe.

#### 1.1.3. Definicije, akronimi, skraćenice

- _MyLibra_ - naziv softverskog rješenja
- _Administrator_ - naš projektni tim, jedini može dodavati nove knjižnice i zaposlenike knjižnice, ima uvid u sve knjižnice i njihove zaposlenike
- _Zaposlenik_ - zaposlenik određene knjižnice, može upravljati inventarom samo knjižnice u kojoj je zaposlen
- _Član_ - član knjižnice, vezan je uz samo jednu knjižnicu
- _Korisnik (aplikacije)_ - odnosi se na administratore, zaposlenike i članove (ako je neka funkcionalnost primjenjiva na sve uloge)

#### 1.1.4. Reference

1. "830-1998 - IEEE Recommended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. 
Dostupno: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
- Smjernice za izradu dokumentacije na kolegiju 
_Razvoj programskih proizvoda_ [Online]. Dostupno: https://elf.foi.hr/pluginfile.php/195419/mod_resource/content/2/Smjernice%20za%20izradu%20dokumentacije.pdf

#### 1.1.5. Struktura dokumenta

_Poglavlje 1.2._ detaljno opisuje povezanost MyLibra sa ostalim sustavima, softverima i tehnologijama. Poglavlje također sadrži sažeto opisane funkcionalnosti i korisnike kojima je softver namijenjen te njihove karakteristike, a korisnici su oni navedeni u 3 uloge:
- Administratori
- Zaposlenici knjižnice
- Članovi knjižnice

Također su opisana ograničenja proizvoda i neke pretpostavke i ovisnosti o proizvodu.

_Poglavlje 1.3._ detaljno definira funkcionalne zahtjeve softvera MyLibra, na taj način da dizajneri i programeri softvera mogu krenuti raditi na softveru, samo na temelju tih zahtjeva. Funkcionalni zahtjevi ovdje NISU funkcionalnosti softvera, nego potrebne funkcionalnosti zahtijevane od strane korisnika softvera.

_Poglavlje 1.4._ definira nefunkcionalne zahtjeve za MyLibra, što uključuje izgled softvera, upotrebljivost, performanse, okružje i sigurnost softvera.

_Poglavlje 1.5._ sadrži skicu budućeg softvera koja pomaže dizajnerima i programerima pri vizualizaciji konačnog softverskog rješenja MyLibra, a i krajnjim korisnicima da mogu predočiti kako će softver izgledati.

_Poglavlje 2._ sadrži opis dizajna programskog sustava koji će ispunjavati specifične korisničke zahtjeve. Funkcionalnosti ovdje konkretno se odnose na funkcionalnosti softvera, a ne na funkcionalne zahtjeve navedene u poglavlju 1.3.

_Poglavlje 3._ sadrži opis načina provedbe testiranja aplikacije. Navedene su metode testiranja i dijelovi aplikacije koji su testirani. Prikazani su podaci za prijavu u aplikaciju za sve tri uloge (admin, zaposlenik, član knjižnice).

_Poglavlje 4._ sadrži opis podešavanja razvojne okoline te potrebne podatke i tehnologije.

_Poglavlje 5._ opisuje uvođenje programa u rad. Konkretno, odnosi se na instaliranje programskog proizvoda kod korisnika aplikacije.

### 1.2. Općeniti opis
Autor: _Viktor Lovrić_

#### 1.2.1. Perspektiva proizvoda

MyLibra je u potpunosti samostalno softversko rješenje koje se ne integrira u neki veći posteći sustav već se implementira kao novi sustav ili sustav koji u potpunosti mijenja prethodni sustav upravljanja knjižnicom i pružanja vrijednosti članovima knjižnica. Softversko rješenje dolazi u obliku računalne aplikacije za tri vrste korisnika: administratore, zaposlenike knjižnice i članove knjižnice. Softversko rješenje koristi MS SQL bazu podataka, a koristiti će se na Microsoft Windows operacijskom sustavu.

#### 1.2.2. Funkcije proizvoda

Glavne funkcije softverskog rješenja i njihovi opisi:
- **Administriranje sustava** - Administratori mogu dodavati knjižnice i zaposlenike knjižnica u sustav te ažurirati zaposlenike u slučaju zapošljenja ili odlaska zaposlenika.
---
- **Prijava i odjava** - Svi korisnici imaju mogućnost prijave u aplikaciju sa svojim podatcima za prijavu kao i mogućnost odjave iz aplikacije.
---
- **Upravljanje katalogom knjiga (zaposlenik)** - Zaposlenici knjižnice imaju mogućnost dodavanja novih knjiga na zalihe, pregledavanja postojećeg kataloga knjiga i micanja knjiga iz kataloga knjižnice što ih arhivira te mogućnost pregleda arhiviranih knjiga.
---
- **Posudba knjiga (zaposlenik)** - Zaposlenik knjižnice vidi rezervaciju člana knjižnice ako ju je član postavio. Kada član dođe podići knjigu, zaposlenik unosi posudbu u aplikaciju. Zaposlenik ima pregled svih posudbi i njihovih informacija. Član ima pregled svoje posudbe i informacija vezanih uz nju.
---
- **Vraćanje knjiga** - Nakon vraćanja knjige od strane člana, zaposlenik evidentira vraćanje i eventualno rješava kašnjenje vraćanja knjige.
---
- **Upravljanje članstvom (zaposlenik)** - Zaposlenik knjižnice može upisati novog člana u knjižnicu te izdaje novom članu člansku iskaznicu. Postoječi članovi mogu produžiti ili prekinuti članstvo. U slučaju upisa novog člana ili produžavanja članstva zaposlenik članu izdaje račun.
---
- **Pisanje i čitanje obavijesti** - Na početnoj stranici će se nalaziti panel s obavijestima (eng. News feed) za članove.
---
- **Pretraživanje i filtriranje knjiga (član)** - Članovi knjižnice mogu pretraživati knjige i filtrirati ih po raznim kriterijima. Zatim može pregledati informacije o knjizi i spremiti ju u svoj popis "Želim pročitati".
---
- **Rezervacija knjiga (član)** - Član može rezervirati knjigu ukoliko nije trenutno dostupna te dobiva obavijest kada se pojavi na zalihi ako je prvi na listi rezervacije. 
---
- **Pisanje i pregled recenzija (član, zaposlenik)** - Član knjižnice nakon vraćanja knjige sa posudbe može ostaviti recenziju koja se sastoji od ocjene 1-5 i opcionalnog komentara. Recenzija je vidljiva svim ostalim zaposlenicima i članovima knjižnice. 
---
- **Statistika poslovanja (zaposlenik)** - Zaposlenik knjižnice može pregledati statistike poslovanja po raznim kriterijima i pogledima.
---
- **Čitanje digitaliziranih knjiga** - Knjižnica nudi članovima mogućnost čitanja određenih digitalnih knjiga unutar aplikacije.
---

#### 1.2.3. Karakteristike korisnika
Razlikujemo **tri** uloge korisnika:

- **Administrator**
    - *Karakteristike*: Visoka tehnička pismenost i široko razumijevanje funkcionalnosti softverskog sustava
    - *Razlike*: Najviše ovlasti i pristup, upravljaju korisničkim računima i pružaju podršku
- **Zaposlenik**
    - *Karakteristike*: Uobičajeno knjižničari sa visokim obrazovanjem i različitim razinama računalne pismenosti
    - *Razlike*: Srednja razina ovlasti i pristupa, upravljaju računima članovima i knjigama
- **Član**
    - *Karakteristike*: Sve dobne skupine i različite razine obrazivanja. Računalna pismenost varira od osnovne do napredne.
    - *Razlike*: Ograničen pristup funkcionalnostima, pretražuju, rezerviraju, recenziraju knjige i slično

#### 1.2.4. Ograničenja

Aplikacija implementira kontroliranje pristupa sistemom prijave i registracije knjižnica/zaposlenika/članova te ju to čini zatvorenim sustavom. Aplikacija je dostupna samo na desktop uređajima. Aplikacija je ograničena GDPR regulativom na način da samo zaposlenici imaju uvid u popis članova i njihove osobne podatke te se članovima nigdje je pokazuju podatci ostalih članova s iznimkom recenzija koje su opcionalne. S obzirom da je aplikacija dostupna samo na desktop uređajima nema znatna hardverska ograničenja. Softversko rješenje u potpunosti zamjenjuje dosadašnji sustav te stoga nema interakciju s postojećim sustavom niti potrebu za prilagodbom.

#### 1.2.5. Pretpostavke i ovisnosti

Aplikacija MyLibra nije podložna većim promjenama u kontekstu zakonske regulative ili rada knjižnica.

#### 1.2.6. Ostalo

Nema ostalih aspekata problemske domene i softverskog rješenja koje treba elaborirati.

### 1.3. Funkcionalni zahtjevi

Navedeni funkcionalni zahtjevi **ne predstavljaju** funkcionalnosti softverskog rješenja, nego potrebne funkcionalnosti zahtijevane od strane korisnika sustava te one uočene na temelju čestih problema pri vođenju knjižnica i članova.

#### 1.3.1. Funkcionalni zahtjev 1

| **Identifikator** | **F01** |
| - | - |
| **Zahtjev** | Sustav će omogućiti administratoru dodavanje i brisanje zaposlenika knjižnice i njegovih korisničkih podataka te dodavanje i brisanje knjižnica. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Naziv dokumenta kojim je zahtjev propisan ili dionika. |

#### 1.3.2. Funkcionalni zahtjev 2
Autor: _Magdalena Markovinović_

| **Identifikator** | **F02** |
| - | - |
| **Zahtjev** | Sustav će omogućiti svim korisnicima prijavu u aplikaciju na takav način da svaki korisnik vidi samo funkcionalnosti svoje uloge. |
| **Obrazloženje** | Za pristup funkcionalnostima aplikacije korisnik se prethodno mora prijaviti. Aplikacija će nuditi drugačiju vrstu pristupa ovisno o ulozi korisnika. Uloge koje se razlikuju su: administrator, zaposlenik knjižnice i član knjižnice. Članovi knjižnice svoje podatke(korisničko ime i lozinku) za prijavu dobivaju nakon registracije u knjižnici. Zaposlenika registrira administrator na zahtjev voditelja knjižnice. Zaposlenik svoje podatke za registraciju daje voditelju knjižnice u pisanom obliku na prijavi za posao. Voditelj tada šalje te podatke administratoru sustava(nama) kako bi ga stavili u bazu zaposlenika. Nakon što je registriran, zaposlenik može pristupiti svojem dijelu aplikacije. Administrator mora biti dodan na samom početku izrade aplikacije u bazu te mu se mora znati korisničko ime i lozinka. Svaki korisnik mora imati mogućnost odjave iz aplikacije. |
| **Način provjere** | Unos valjanih korisničkih podataka trebao bi rezultirati uspješnom autentifikacijom, odnosno korisnici bi se trebali vidjeti u sustavu i trebali bi se moći prijaviti u sustav pomoću šifre. Svako korisnik, ovisno o svojoj razini pristupa, trebao bi vidjeti odgovarajući početni zaslon. |
| **Prioritet** | 1 |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.3. Funkcionalni zahtjev 3

| **Identifikator** | **F03** |
| - | - |
| **Zahtjev** | Sustav će omogućiti upravljanje katalogom knjiga knjižnice. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.4. Funkcionalni zahtjev 4

| **Identifikator** | **F04** |
| - | - |
| **Zahtjev** | Sustav će omogućiti zaposlenicima upravljanje posudbama knjiga. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.5. Funkcionalni zahtjev 5

| **Identifikator** | **F05** |
| - | - |
| **Zahtjev** | Sustav će omogućiti zaposlenicima upravljanje vraćanjem knjiga. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.6. Funkcionalni zahtjev 6

| **Identifikator** | **F06** |
| - | - |
| **Zahtjev** | Sustav će omogućiti zaposlenicima upravljanje svojim članovima i dodavanjem novih članova ili brisanjem. |
| **Obrazloženje** | Kada se osoba fizički pojavi u knjižnici i zatraži članstvo, zaposlenik tu osobu registrira u sustav nakon čega osoba postaje član knjižnice i dobiva svoj profil s podacima koje je zaposlenik prethodno definirao. Zaposlenik unosi novog člana putem forme na računalu unosom slijedećih podataka: identifikacijski broj člana, ime, prezime, datum rođenja, datum učlanjivanja, korisničko ime, lozinka, pripadni, pripadni bar kod kartice. Izdaje mu se članska iskaznica sa unikatnim barkodom koja se skenira pri posuđivanju i vraćanju knjiga. Postojeći članovi mogu produžiti članstvo. Pri otvaranju novog računa ili produljivanju postojećeg izdaje se račun. Ukoliko neki član odluči prestati biti član knjižnice, knjižnica ga može ukloniti iz sustava. |
| **Način provjere** | Zaposlenik bi trebao imati zaslon sa svim članovima knjižnice. Nakon registracije, novo nastali član bi se trebao vidjeti na zaslonu. Novo nastali član knjižnice trebao bi biti upisan u bazu članova i trebao bi se moći prijaviti sa pripadajućim podatcima. Članu koji želi produljiti članstvo treba isplatiti račun za određeni mjesec. Za sve članove treba postojati gumb za brisanje. |
| **Prioritet** | 1 |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.7. Funkcionalni zahtjev 7

| **Identifikator** | **F07** |
| - | - |
| **Zahtjev** | Sustav će omogućiti pisanje i čitanje obavijesti vezanih uz knjižnicu. |
| **Obrazloženje** | Knjižnica redovito objavljuje novosti o događajima u knjižnici. Članovi knjižnice trebali bi vidjeti objave napisane od strane zaposlenika. Zaposlenik bi trebao imati mogućnost upisa novosti koja bi sadržavala naslov i opis objave. |
| **Način provjere** | Napisana objava bi se trebala vidjeti u aplikaciji na zaposleničkoj i članskoj strani. Objava bi trebala biti u bazi podataka. |
| **Prioritet** | 3 |
| **Izvor/Podrijetlo** |Uprava knjižnice |

#### 1.3.8. Funkcionalni zahtjev 8

| **Identifikator** | **F08** |
| - | - |
| **Zahtjev** | Sustav će omogućiti članovima pretraživanje i filtriranje knjiga. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.9. Funkcionalni zahtjev 9

| **Identifikator** | **F09** |
| - | - |
| **Zahtjev** | Sustav će omogućiti članovima rezervaciju posudbe knjige. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.10. Funkcionalni zahtjev 10

| **Identifikator** | **F10** |
| - | - |
| **Zahtjev** | Sustav će omogućiti članovima pisanje i pregled recenzija na pročitane knjige. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.11. Funkcionalni zahtjev 11

| **Identifikator** | **F11** |
| - | - |
| **Zahtjev** | Sustav će omogućiti zaposlenicima uvid u statistiku poslovanja (pregled najpopularnijih knjiga, pregled korisnika, posudbi) i generiranje izvještaja. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

#### 1.3.12. Funkcionalni zahtjev 12

| **Identifikator** | **F12** |
| - | - |
| **Zahtjev** | OSustav će omogućiti članovima čitanje digitaliziranih knjiga unutar aplikacije. |
| **Obrazloženje** | Obrazloženje. |
| **Način provjere** | Način provjere, testni scenariji. |
| **Prioritet** | Od 1 (najveći) do 5 (najmanji) |
| **Izvor/Podrijetlo** | Uprava knjižnice |

### 1.4. Nefunkcionalni zahtjevi
Autor: _David Matijanić_

#### 1.4.1. Izgled softvera

- **NFZ-1** - Sustav će interakciju s korisnicima provoditi preko grafičkog sučelja.
- **NFZ-2** - Sustav će imati profesionalan izgled na strani zaposlenika i admina, a na strani člana knjižnice neće biti natrpan viškom informacija.

#### 1.4.2. Upotrebljivost softvera

- **NFZ-3** - Sustav će biti jednostavan za korištenje zaposlenicima knjižnice i članovima.
- **NFZ-4** - Sustav će imati funkcionalnosti raspoređene po različitim ulogama.

#### 1.4.3. Performanse softvera

- **NFZ-5** - Sustav će biti dostupan 24 sata na dan.

#### 1.4.4. Izvođenje softvera i okruženje

- **NFZ-6** - Sustav će trebati raditi na računalima sa instaliranim Windows 10 operacijskim sustavom ili novijom verzijom.

#### 1.4.5. Sigurnost i privatnost

- **NFZ-7** - Korisničke uloge bit će izolirane tako da niti jedna uloga ne može vidjeti ono što nije toj ulozi namijenjeno.
- **NFZ-8** - Knjižnice će biti izolirane tako da svi korisnici vezani uz određenu knjižnicu čitaju, mijenjaju, pišu i brišu samo one podatke vezane uz tu knjižnicu. Samo admini imaju uvid u sve knjižnice u sustavu. Svi ostali korisnici imaju osjećaj kao da se u sustavu nalazi samo njihova knjižnica.

### 1.5. Skice zaslona

## 2. Dizajn softverskog sustava

### 2.1. Funkcionalnost 1...

#### 2.1.2. Specifikacija slučaja korištenja "Prijava i odjava"
| **Prijava i odjava** | **F02** |
| - | - |
| **Kratki opis** | Aplikacija će omogućiti da se sudionici mogu prijaviti u sustav te će prijava omogućiti pristup svim postojećim funkcionalnostima softverskog rješenja ovisno o ulozi. Nakon korištenja, korisnik se može odjaviti što ga vraća na zaslon za prijavu. |
| **Sudionici** | Član knjižnice,  Zaposlenik knjižnice, Administrator |
| **Okidač** | Bilo koji od sudionika želi koristiti aplikaciju |
| **Iznimke** | Nije primjenjivo |
| **Stanje sustava nakon pojave iznimke** | Nije primjenjivo |
| **Standardni proces** | (1) Korisnik(sudionik) otvara aplikaciju, (2) Sustav prikazuje formu za prijavu, (3) Korisnik(sudionik) unosi ispravne podatke za prijavu i klikne gumb, (4) Sustav zatvara formu za prijavu i prikazuje početni izbornik |
| **Alternativni proces 1** | (1-2) Isto kao i standardni proces, (3) Korisnik(sudionik) unosi neispravne podatke za prijavu i klikne na gumb, (4) Sustav javlja pogrešku o neispravnim podacima, (5) Korisnik(sudionik) unosi ispravne podatke, (6) Sustav zatvara formu za prijavu i prikazuje početni izbornik |
| **Preconditions** | Korisnik(sudionik) ima podatke za pristup aplikaciji |
| **Post-conditions** | Mogućnost korištenja aplikacije |

#### 2.1.3. Dijagram za fz02 (neki dijagram)

#### 2.1.4. Specifikacija slučaja korištenja "Upravljanje članstvom"
| **Upravljanje članstvom** | **F06** |
| - | - |
| **Kratki opis** | Aplikacija će zaposleniku knjižnice omogućiti registraciju, produljenje i brisanje članstva u knjižnici. |
| **Sudionici** | Zaposlenik knjižnice |
| **Okidač** | Zelja osobe da se registrira, produlji članstvo ili izbriše članstvo  |
| **Iznimke** | Nije primjenjivo |
| **Stanje sustava nakon pojave iznimke** | Nije primjenjivo |
| **Standardni proces** | (1)Osoba izražava želju za učlanjenjem u knjižnicu, (2)Zaposlenik knjižnice upisuje sve potrebne podatke u formu, (3)Pri unosu podataka skenira bar kod nove kartice, (4)  Osoba dobiva svoju karticu i korisničke podatke |
| **Alternativni proces 1** | (1) Osoba ima želju za produljenjem članstva u knjižnici, (2) Zaposlenik ulazi u profil korisnika pritišće gumb za prosuljenje članstva, (3) Proces generira račun za produljenje i mijenja datum članstva |
| **Alternativni proces 2** | (1) Osoba ima želju za brisanjem u knjižnici, (2) Zaposlenik ulazi u profil korisnika pritišće gumb za brisanje članstva, (3) Osoba više nije član knjižnice i ne prikazuje se na zaslonu s članovima |
| **Preconditions** | Korisnik(sudionik) nije član knjižnice, želi produljiti članstvo ili ga želi obrisati |
| **Post-conditions** | (Ne)Korištenje usluga knjižnice |

#### 2.1.5. Dijagram za fz06 (neki dijagram)

#### 2.1.2. Specifična tema 2...

Ovo svatko "copy-pastea" naslove te piše svoje.

## 3. Podaci o testiranju

Ovdje navodimo i opisujemo podatke o testiranju.

## 4. Podešavanje razvojne okoline

Ovdje opisujemo podešavanje razvojne okoline.

## 5. Uvođenje programa u rad

Ovdje opisujemo uvođenje programa u rad.

### 5.1. Deinstalacija programa

Ovdje opisati deinstalaciju programa.