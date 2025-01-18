# COBIT 2019: Podprtost cilja BAI06 - Upravljane IT spremembe

## 1. Katere prakse cilja BAI06 so podprte s storitvijo GitHub in v kolikšni meri so podprte?

### BAI06.01: Evaluacija, prioritizacija in avtorizacija zahtev za spremembe
- **Podprto**:
  - **Issues**: Beleženje in kategorizacija zahtev za spremembe.
  - **Project boards**: Vizualno spremljanje in prioritizacija zahtev.
  - **Pull requests**: Uporabljajo se za avtorizacijo in pregled sprememb.
  - **Status checks**: Podpirajo avtomatizirano preverjanje pred združitvijo sprememb.
- **Stopnja podpore**: **Visoka**
  - GitHub omogoča avtomatizacijo ocenjevanja, prioritizacije in odobritve sprememb z uporabo integracij, kot so GitHub Actions.

---

### BAI06.02: Upravljanje nujnih sprememb
- **Podprto**:
  - **Issues**: Beleženje in kategorizacija nujnih sprememb.
  - **Pull requests**: Služijo za hitro uvedbo sprememb in pregled pred združitvijo.
  - **GitHub Actions**: Avtomatizacija postopkov za nujne spremembe, vključno s CI/CD procesi.
- **Stopnja podpore**: **Srednja**
  - GitHub podpira nujne spremembe, vendar zahteva dodatno ročno upravljanje in dokumentiranje, da se zagotovi skladnost z BAI06.02.

---

### BAI06.03: Sledenje in poročanje o statusu sprememb
- **Podprto**:
  - **Issues**: Omogočajo sledenje odprtim, zavrnjenim in zaključenim spremembam.
  - **Project boards**: Vizualno spremljanje stanja sprememb.
  - **Reports & logs**: GitHub omogoča beleženje vseh sprememb in ustvarjanje avtomatiziranih poročil z uporabo integracij.
- **Stopnja podpore**: **Visoka**
  - GitHub omogoča avtomatsko sledenje in poročanje o statusu sprememb s pomočjo metrik, kot so status pull requests, čas obdelave in zapiranja issues.

---

### BAI06.04: Zaključevanje in dokumentiranje sprememb
- **Podprto**:
  - **Pull request logs**: Beležijo spremembe in omogočajo pregledovanje.
  - **Release notes**: Avtomatizirana dokumentacija sprememb z uporabo oznak (tags) in opisov.
  - **Wiki**: Uporaba za dodatno dokumentacijo in postopke za uvedbo sprememb.
- **Stopnja podpore**: **Visoka**
  - GitHub zagotavlja robustno podporo za beleženje in dokumentiranje sprememb.

---

## 2. Katere metrike cilja BAI06 so na storitvi GitHub podprte samodejno?

### BAI06.01: Evaluacija, prioritizacija in avtorizacija zahtev za spremembe
- **Metrika 1**: Število neuspešnih sprememb zaradi neustrezne ocene vpliva.
  - **Podprto**: GitHub omogoča spremljanje neuspešnih sprememb prek pull request statusov.
  - **Stopnja podpore**: **Delna**

---

### BAI06.02: Upravljanje nujnih sprememb
- **Metrika 1**: Število nujnih sprememb, ki niso bile avtorizirane.
  - **Podprto**: GitHub omogoča sledenje spremembam, vendar zahteva ročno preverjanje avtorizacij.
  - **Stopnja podpore**: **Delna**

---

### BAI06.03: Sledenje in poročanje o statusu sprememb
- **Metrika 1**: Število odprtih sprememb in njihov čas obdelave.
  - **Podprto**: GitHub avtomatsko beleži čas odprtja in zaprtja issues ter pull requests.
  - **Stopnja podpore**: **Visoka**

---

### BAI06.04: Zaključevanje in dokumentiranje sprememb
- **Metrika 1**: Število napak v dokumentaciji.
  - **Podprto**: GitHub omogoča sledenje pripomb v pull requests in beleženje sprememb v dokumentaciji.
  - **Stopnja podpore**: **Delna**

- **Metrika 2**: Delež uporabniške dokumentacije, posodobljene pravočasno.
  - **Podprto**: GitHub omogoča avtomatizacijo posodobitev dokumentacije z uporabo CI/CD integracij.
  - **Stopnja podpore**: **Visoka**

---

## Zaključek
GitHub nudi visoko podporo za večino praks in metrik cilja **BAI06 - Upravljane IT spremembe**. Z uporabo funkcionalnosti, kot so **issues**, **pull requests**, **project boards** in **GitHub Actions**, je mogoče doseči visoko stopnjo skladnosti z zahtevami COBIT 2019.

