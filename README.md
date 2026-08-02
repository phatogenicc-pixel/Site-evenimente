# TEST EVENTS — site static de prezentare servicii evenimente

Site demonstrativ (nume provizoriu "TEST EVENTS") pentru servicii foto & video la
nunți, botezuri și alte evenimente. Design propriu: fundal ivoriu cald cu accent
burgund, doar ușor inspirat de stilul elegant al site-ului de referință
(fonturile serif și animațiile discrete la scroll).

## Cum îl deschizi
Deschide `index.html` direct în browser — nu are nevoie de server sau backend.

## Structură
- `index.html` — pagina (hero, servicii, pachete & prețuri, proces, recenzii, FAQ, rezervare telefonică, footer)
- `style.css` — tot stilul (culorile sunt în :root, ușor de schimbat)
- `script.js` — meniu mobil + animații de reveal (fără biblioteci externe)
- `fonts/` — fonturi variabile self-hosted

## Personalizare rapidă
- Numărul de telefon: caută "+40700000000" și "+40 700 000 000" în index.html și înlocuiește peste tot.
- Numele site-ului: caută "TEST EVENTS".
- Prețurile/pachetele: secțiunea `<section id="pachete">`.
- Culorile: variabilele --wine și --ivory din style.css.

## Fotografii (assets/)
- `assets/familie-fundal.jpg` + `familie-decupat.webp`/`.png` — „Pachet Standard"
- `assets/miri-fundal.jpg` + `miri-decupat.webp`/`.png` — „Pachet Standard Plus" (nuntă)

Fiecare card cu poză are două straturi: banda de fundal (`--fundal`) și subiectul
decupat cu fundal transparent (`--decupat`), care se apropie la hover.

### Cum înlocuiești fotografia
1. Pune noua poză peste fișierul `*-fundal.jpg` al cardului respectiv (~1100 px lățime).
2. Pentru decupaj: exportă subiectul cu fundal transparent (PNG/WebP), estompat spre bază,
   și salvează-l ca `assets/miri-decupat.webp` și `assets/miri-decupat.png`.
3. Lățimea decupajului se reglează per card: `.price-card--standard .card-media__cut { width: 57% }`,
   `.price-card--nunta .card-media__cut` folosește lățimea implicită de 76%. Ajusteaz-o până când
   subiectul depășește marginea de sus a cardului cu ~30 px.
4. Ca să pui poză și pe „Pachet Premium", adaugă clasele `price-card--photo price-card--premium`
   pe acel `<article>`, copiază blocul `<div class="card-media">` în interiorul lui și adaugă
   în CSS o regulă `.price-card--premium .card-media__bg { background-image: url(...) }`,
   după modelul celor existente la finalul fișierului.

### Reglaje efect hover
În `style.css`, secțiunea „CARD CU FOTOGRAFIE + DECUPAJ 3D":
- `scale(1.22)` și `translate3d(-50%, -1.4rem, 0)` — cât de mult se apropie cuplul
- durata `0.95s` și curba `cubic-bezier(0.16, 1, 0.3, 1)` — cât de lin decurge mișcarea
- `scale(1.14)` pe `.card-media__bg` — cât de mult se depărtează fundalul
- `height` la `.card-media` — înălțimea benzii foto

Notă: la hover se animează doar `transform` (accelerat de placa video), nu `blur` sau
`drop-shadow` — de aceea mișcarea rămâne fluidă chiar și pe laptopuri mai slabe.
