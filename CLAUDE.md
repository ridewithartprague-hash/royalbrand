# Royal Brand – web chovatelské stanice bíglů

> Otevřené otázky a chybějící údaje jsou v `DOPLNIT.md`. Na začátku práce je chovatelce připomeň.
> Doma žijí: Calvin, Ferda, Roxy, Elsa, Krémík a Mia (NKO). Brandy zemřela (na webu „in memoriam“). Ostatní psi z vrhů A–C žijí jinde.

- Statický web: vše je v `public/index.html` (HTML + CSS + JS v jednom souboru), fotky v `public/foto/`.
- Nasazení: Cloudflare Workers Builds. Každý push do větve `main` se automaticky nasadí na royalbrand.cz.
- Po každé úpravě změny rovnou commitni a pushni do `main` (žádné pull requesty, pokud o ně nepožádám).
- Fotky: názvy `hero.jpg`, `brandy.jpg`, `calvin.jpg`, `ferda.jpg`, `roxy.jpg`, `elsa.jpg`, `kremik.jpg`, `mia.jpg`, profily štěňat z vrhů (`beda.jpg`, `berry.jpg`, `rokysek.jpg`, `ruby.jpg`, `beauty.jpg`, `maggie.jpg`, `amynka.jpg`, `kesu.jpg`, `susa.jpg`, `bailey.jpg`, `karamelka.jpg`, otcové `alikiss.jpg`, `pif-paf.jpg`), `galerie-1.jpg` … `galerie-8.jpg`. Před použitím je zmenši (max. šířka 1600 px, JPG kvalita ~80).
- Jazyk webu: čeština. Styl: tmavá čokoláda, slonová kost, karamelový akcent, písma Bodoni Moda + Manrope. Drž stávající vzhled.
- Údaje „doplnit/doplníme“ jsou zatím chybějící informace od chovatelky – nevymýšlej je.
- Komunikuj se mnou česky a stručně.
- Logo: `public/img/logo.png` (celé, úvodní obrazovka), `logo-stit.png` (štít v hlavičce a patičce), favicony tamtéž.
