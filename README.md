# Kemal Beganović – Developer Portfolio

Lični portfolio, mobile i software developer i studenta treće godine softverskog inženjerstva na Univerzitetu u Zenici.

🔗 **Stranica uživo:** [kemal-beganovic.onrender.com](https://kemal-beganovic.onrender.com)

---

## O projektu

Portfolio na jednoj stranici koji predstavlja moje projekte, iskustvo i vještine. Napravljen je u čistom HTML-u, CSS-u i JavaScriptu, bez frameworka i bez build koraka.

### Sekcije

- **Uvod:** ko sam, šta pravim, i linkovi na kontakt, projekte i CV
- **Odabrani radovi:** interaktivna lista projekata; kad odabereš projekat, prikažu se detalji i ilustracija ekrana na telefonu
- **Utjecaj:** aplikacije za lokalnu zajednicu, platforme na kojima radim i vođenje projekta
- **Iskustvo:** vremenska linija posla, studija i sporta, s detaljima koji se otvaraju na klik
- **O meni:** kratka biografija i certifikati
- **Alati:** tehnologije s filterom po oblastima (mobilno, web i backend, data i ML, alati i proces)
- **Fotografija:** moj rad iza objektiva
- **Kontakt**

### Funkcionalnosti

- Svijetla i tamna tema koje prate postavke sistema (`light-dark()`)
- Potpuno prilagođen prikaz, od mobitela do širokih ekrana
- Kretanje kroz listu projekata tastaturom (strelice)
- Poštuje `prefers-reduced-motion` za korisnike koji ne žele animacije
- Pristupačan kod: ARIA uloge za tabove i vidljiv fokus
- Odabrani filter alata se pamti između posjeta (`localStorage`)

---

## Tehnologije

| Oblast | Korišteno |
|---|---|
| Struktura i stil | HTML5, CSS (Grid, Flexbox, CSS varijable, `clamp()`) |
| Interaktivnost | Vanilla JavaScript |
| Fontovi | DM Sans, IBM Plex Mono (Google Fonts) |
| Hosting | Render (static site), automatski deploy s `main` brancha |

---

## Struktura projekta

```
.
├── index.html                # cijela stranica: HTML, stilovi i skripte
├── favicon.svg               # ikona u tabu preglednika
├── apple-touch-icon.png      # ikona za početni ekran na iPhoneu
├── kemal.jpg                 # portret u uvodnoj sekciji
├── sport.jpg                 # sekcija fotografije
├── dogadaji.jpg              # sekcija fotografije
├── portret.jpg               # sekcija fotografije
└── Kemal_Beganovic_CV.pdf    # CV za preuzimanje
```

Projekti, iskustvo i alati su JavaScript nizovi (`P`, `E`, `T`) na dnu fajla `index.html`. Novi projekat dodaješ ili postojeći mijenjaš tako što urediš unos u nizu `P`.

---

## Pokretanje lokalno

Instalacija nije potrebna. Otvori `index.html` u pregledniku ili pokreni lokalni server u folderu projekta:

```bash
# Python
python -m http.server 8000

# ili Node
npx serve .
```

Zatim otvori `http://localhost:8000`.

## Objavljivanje

Stranica je objavljena kao **Render Static Site** povezan s ovim repozitorijem:

| Postavka | Vrijednost |
|---|---|
| Branch | `main` |
| Build Command | *(prazno)* |
| Publish Directory | `.` |

Svaki push na `main` automatski objavljuje novu verziju.

> Render razlikuje velika i mala slova u imenima fajlova: `kemal.jpg` i `Kemal.JPG` nisu isti fajl.

---

## Kontakt

- 📧 [kemalbeganovic77@gmail.com](mailto:kemalbeganovic77@gmail.com)
- 💻 [github.com/kemalbeganovic24](https://github.com/kemalbeganovic24)
- 📷 [kemal-photography.onrender.com](https://kemal-photography.onrender.com)

© 2026 Kemal Beganović
