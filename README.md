# RV1 Survey — Landing page

Pagină de prezentare bilingvă (română / engleză) pentru **RV1 Survey** —
rezistivimetru geofizic pe platforma Rapid Vision, cu firmware Olatronic.
Gata de publicat pe GitHub Pages.

Bilingual landing page (Romanian / English) for **RV1 Survey** — a geophysical
resistivity meter on the Rapid Vision platform with Olatronic firmware.
Ready to publish on GitHub Pages.

> **Brand structure / Structura de brand**
> - Hardware product / produs hardware: **RV1 Survey** (RV = Rapid Vision)
> - Platform / platformă: **Rapid Vision**
> - Firmware / OS: **Olatronic**

---

## Ce conține / What's inside

```
.
├── index.html      # pagina single-file, conține tot CSS + JS + SVG inline
├── .nojekyll       # spune GitHub Pages să servească fișierul fără Jekyll
└── README.md       # acest fișier
```

Singura dependență externă este Google Fonts (Fraunces, Newsreader, JetBrains
Mono), încărcată direct din CDN-ul Google. Restul (logo, ilustrația aparatului,
diagrama Wenner, iconițele de aplicații) e SVG inline scris de mână.

The only external dependency is Google Fonts (Fraunces, Newsreader, JetBrains
Mono), loaded from Google's CDN. Everything else (logo, device illustration,
Wenner diagram, application icons) is hand-written inline SVG.

---

## Cum publici pe GitHub Pages / How to publish on GitHub Pages

### Metoda 1 — Repo nou dedicat

```bash
# 1. Creează un folder local și inițializează git
mkdir olatronic-site && cd olatronic-site
git init

# 2. Copiază aici index.html, .nojekyll și (opțional) README.md
# 3. Commit și împinge pe GitHub
git add .
git commit -m "Initial landing page"
git branch -M main

# 4. Pe github.com creează un repo gol numit ex. "olatronic-site"
git remote add origin https://github.com/UTILIZATORUL_TĂU/olatronic-site.git
git push -u origin main

# 5. Pe github.com → Settings → Pages
#    Source: Deploy from a branch
#    Branch: main, folder: / (root)
#    Save
#
# După ~1 minut, site-ul va fi live la:
#    https://UTILIZATORUL_TĂU.github.io/olatronic-site/
```

### Metoda 2 — Repo de tip "user site" (URL fără sufix)

Dacă vrei URL-ul `https://UTILIZATORUL_TĂU.github.io/` (fără sufixul cu numele
repo-ului):

1. Numește repo-ul exact `UTILIZATORUL_TĂU.github.io`.
2. Push pe branch `main`.
3. Pages se activează automat — fără configurare.

### Metoda 3 — Domeniu custom

În `Settings → Pages → Custom domain` setezi `olatronic.ro` (de exemplu) și
adaugi în DNS:
- `CNAME` la `UTILIZATORUL_TĂU.github.io.` pentru subdomeniu, SAU
- 4 înregistrări `A` la `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
  `185.199.111.153` pentru apex domain.

GitHub generează automat și un certificat HTTPS (Let's Encrypt) după
verificare.

---

## Ce trebuie editat înainte de lansare / What to edit before launch

### Specificații tehnice (`index.html`, secțiunea `<table class="specs-table">`)

Toate valorile din tabel sunt **provizorii** și estimate plauzibil. Editează:
- precizia tipică
- domeniul de măsurare exact
- frecvențele implementate efectiv
- autonomia măsurată
- dimensiunile fizice ale carcasei
- greutatea reală cu acumulator
- gradul de protecție IP
- conținutul real al cutiei

### Branding (`index.html`)

Caută și înlocuiește globally:
- `RV1 Survey` → numele tău/al brandului (dacă schimbi)
- `Rapid Vision` → numele platformei tale (dacă schimbi)
- `Olatronic` → numele firmware-ului tău (dacă schimbi)
- `contact@olatronic.example` → email real
- `https://github.com/` → link la repo-ul de firmware/hardware
- favicon-ul SVG embedded în `<link rel="icon">` din `<head>`

### Notă despre framing-ul dual-use / Note on dual-use framing

Pagina include o secțiune **„Intervenție & infrastructură"** care prezintă
aplicații pentru protecție civilă, evaluare rapidă de teren și sprijin pentru
echipe de geniu/logistică. Această secțiune are un **disclaimer explicit** care
clarifică:

> RV1 Survey nu este certificat ca echipament militar specializat și nu este
> destinat detectării de obstacole militare (mine antipersonal, tunele etc.).
> Folosirea în context militar sau de protecție civilă trebuie validată cu
> autoritățile competente conform legislației aplicabile.

Acest framing este **deliberat conservator** — protejează produsul de probleme
legale / de export control (regulamentul UE 2021/821 privind produsele cu dublă
utilizare, certificările EOD/MIL-STD etc.) și ține mesajul comercial în zona
„field reconnaissance & subsurface assessment", care e legal și sigur de
promovat fără certificări speciale.

Dacă obții ulterior certificări specifice (CE militar, MIL-STD, etc.), poți
extinde mesajul. Până atunci, **nu modifica disclaimer-ul fără consultanță
juridică**.

The page includes an **"Emergency response & infrastructure"** section with a
**deliberate conservative disclaimer** that protects the product from legal /
export-control issues (EU Regulation 2021/821 on dual-use goods, EOD/MIL-STD
certifications, etc.) and keeps the commercial message in the safe
"field reconnaissance & subsurface assessment" zone. Do not remove the
disclaimer without legal review.

### Texte / copy

Manifest-ul (secțiunea 00) și ofertarul (secțiunea 05) au texte de marketing —
adaptează la tonul tău. Toate textele bilingve sunt în pereche
`<span lang="ro">...</span><span lang="en">...</span>`.

### Imagini reale

Ilustrația aparatului este vector hand-drawn. Dacă ai fotografii reale ale
aparatului fizic, le poți adăuga ca `<img>` în secțiunea hero, înlocuind
`<svg>`-ul curent. Recomand fotografii pe fundal neutru, cu lumină moale.

---

## Test local / Local testing

Deschide pur și simplu `index.html` în browser. Niciun server local necesar.

Just open `index.html` in a browser. No local server required.

Pentru testare cu refresh automat poți folosi orice live-server simplu:

```bash
python3 -m http.server 8000
# apoi http://localhost:8000
```

---

## Browser support

Funcționează în orice browser modern (Chrome 100+, Firefox 100+, Safari 15+,
Edge 100+). Folosește CSS Grid, custom properties, `clamp()`, variable fonts
și `backdrop-filter`. Nu funcționează corect în IE/Edge Legacy — dar nici nu
ne pasă în 2026.

---

## Licență / License

Codul paginii este al tău, fă cu el ce vrei. Fonturile (Fraunces, Newsreader,
JetBrains Mono) sunt sub OFL/Apache și pot fi folosite comercial.
