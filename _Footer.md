# Dokumentacija Tehnologija i Alata za Razvoj Aplikacije

## 1. Programski jezici

### Java (verzija 22)
Java je odabrana za razvoj backend-a aplikacije radi toga što je:
- Jako raširena, stabilna, efikasna i nudi visoke performanse.
- Ima široku podršku za razvoj velikih aplikacija, omogućujući laku i jednostavnu integraciju s različitim tehnologijama i alatima.
- Pruža mnoštvo biblioteka i alata koji ubrzavaju razvoj i olakšavaju održavanje koda aplikacije.
- Objektno orijentirana priroda Java-e omogućuje modularnost i izradu lako proširivog koda.

### JavaScript (verzija 20.14)
JavaScript je korišten za razvoj frontend-a aplikacije:
- Omogućuje dinamičko upravljanje korisničkim sučeljem i brzu interakciju s korisnikom.
- Široka podrška za različite radne okvire, poput React-a, povećava primjenjivost i olakšava rad nad kompleksnim aplikacijama.
- Fleksibilnost JavaScript-a čini ga idealnim za implementaciju interaktivnih funkcionalnosti, poput animacija, validacija obrazaca i manipulacije DOM elementima.

---

## 2. Radni okviri i biblioteke

### Spring Boot (verzija 3.3.5)
- Moderan radni okvir za razvoj backend aplikacija, pojednostavljuje kreiranje RESTful web servisa.
- Prednost: automatizacija konfiguracija, što omogućuje brzi početak rada i smanjuje kompleksnost tokom razvoja.
- Ugrađena podrška za integraciju s bazama podataka, sigurnost, autentifikaciju i upravljanje sesijama.
- Fleksibilna prilagodba aplikacije specifičnim potrebama projekta.

### React (verzija 18.3.1)
- Široko korištena JavaScript biblioteka za izgradnju interaktivnog korisničkog sučelja s višekratno upotrebljivim komponentama.
- Modularnost olakšava upravljanje kodom i doprinosi bržem testiranju pojedinačnih funkcionalnosti komponenti.
- Jednostavna sintaksa pogoduje razvoju i održavanju većih i kompleksnijih aplikacija.

### JPA (verzija 6.5.3)
- Omogućuje jednostavno mapiranje podataka između Java objekata i relacijskih baza podataka.
- Smanjuje potrebu za pisanjem složenih SQL upita, što ubrzava razvoj i smanjuje mogućnost grešaka.

---

## 3. Baza podataka

### PostgreSQL (verzija 16)
- Relacijska baza podataka poznata po pouzdanosti, skalabilnosti i podršci za napredne značajke.
- Tim je najbolje upoznat s PostgreSQL-om od svih drugih baza podataka.
- Pruža visoku razinu kompatibilnosti sa SQL standardima, što pojednostavljuje integraciju sa Spring Boot aplikacijom.
- Otpornost na kvarove i podrška za složene transakcije čine je idealnom za aplikacije koje obrađuju velike količine podataka.

---

## 4. Razvojni alati

### Visual Studio Code (verzija 1.96)
- Lagan za korištenje i brz IDE s podrškom za veliki broj proširenja i prilagodbi.
- Ključne značajke:
  - Integrirani terminal.
  - Podrška za Git.
  - Veliki izbor dodataka za prilagodbu radnog okruženja.
- Besplatan alat koji uvelike ubrzava i pojednostavljuje razvoj aplikacija.

### Git (verzija 2.39)
- Alat za upravljanje i dokumentiranje koda:
  - Omogućuje učinkovitu suradnju tima i praćenje povijesti razvoja projekta.
  - Podrška za paralelni rad na različitim značajkama bez preklapanja koda.
  - Upravljanje granama omogućuje jednostavno spajanje i razdvajanje verzija aplikacije.

---

## 5. Alati za ispitivanje

### Selenium (verzija 4.12)
- Alat za automatizirano testiranje web aplikacija pomoću simulacije korisničkog ponašanja.
- Ključne prednosti:
  - Omogućuje pisanje testova za različite preglednike.
  - Podržava razne programske jezike, uključujući Javu i JavaScript.
  - Automatizacija rutinskih testova smanjuje vrijeme potrebno za ručno testiranje i povećava efikasnost.
  - Integracija s alatima poput TestNG i Jenkins omogućuje kontinuiranu integraciju i isporuku.

---

## 6. Cloud platforma

*treba još nadodati*

---

## 7. Obrazloženje izbora tehnologija

- **Java i Spring Boot:** Stabilnost, pouzdanost, široka upotreba u industriji i veliki broj resursa i razvijene literature. Idealni za razvoj enterprise aplikacija s velikim brojem korisnika.
- **React:** Modularni razvoj i optimizacija pružaju izvrsno korisničko iskustvo. Široka zajednica programera osigurava stalnu podršku i nove značajke.
- **PostgreSQL:** Pouzdanost, napredne SQL mogućnosti i mogućnost rukovanja velikim količinama podataka čine je idealnom za velike aplikacije koje zahtijevaju integritet podataka.

---

## 8. Specifične postavke konfiguracije

### Backend
- Servis je konfiguriran za rad na portu **8080** (standardni port za web aplikacije).
- Omogućuje jednostavno povezivanje s drugim servisima i alatima za ispitivanje.

### Frontend
- Aplikacija radi na portu **3000** (standardni port za frontend aplikacije).
- Konfiguracija uključuje poveznice na REST API endpoint-ove backend servisa, omogućujući besprijekornu komunikaciju između korisničkog sučelja i serverske logike.
