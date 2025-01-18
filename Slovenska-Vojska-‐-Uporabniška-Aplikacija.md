# Opis Projekta
Aplikacija Slovenska Vojska je spletna aplikacija, zasnovana za upravljanje gradiv, testov in obvestil v vojaškem okolju. Namenjena je poenostavitvi administrativnih nalog ter omogočanju enostavnejše interakcije med različnimi uporabniškimi vlogami, kot so uporabniki, profesorji in administratorji.

# Tehnologije
* Frontend: Vue.js 3
* Backend: Supabase
* Baza podatkov: PostgreSQL (Supabase)
* Slogovna predloga: CSS (Scoped Styles)

# Struktura Projektnih Funkcionalnosti

## 1. Uporabniške strani

Home Page: Prikaz gradiv z možnostjo dodajanja novih gradiv (profesorji) in spreminjanja statusa (administratorji).
Obvestila Page: Real-time prikaz obvestil, ki so povezana z dodajanjem novih gradiv ali spremembami statusov.
Testi Page: Prikaz vseh testov iz baze podatkov z imenom testa in datumom izvedbe.

## 2. Admin Dashboard

Prikaz vseh uporabnikov z možnostjo urejanja njihovih metapodatkov (tip, čin).
Omogoča funkcije za dodajanje, brisanje ali posodabljanje podatkov.

## 3. Real-time Funkcionalnosti

Aplikacija uporablja Supabase Realtime za obveščanje o spremembah v tabelah obvestila in gradiva.

# Uporabniške Vloge
* Gost: Ogled javnih strani.
* Profesor: Dodajanje novih gradiv.
* Administrator: Spreminjanje statusa gradiv, urejanje uporabnikov in dostop do Admin Dashboarda.

