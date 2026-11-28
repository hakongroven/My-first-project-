# 🎬 Produktfilm-generator

Skriv et selskapsnavn → få en kort animert film (ca. 40 sek) med tekst, AI-tegnede illustrasjoner og musikk
som forklarer selskapets hovedprodukt.

## Slik fungerer det (alt gratis, ingen API-nøkler)
- **Manus:** [Pollinations.ai](https://pollinations.ai) sin gratis tekst-AI lager manus, farger og stemning som JSON.
  Svarer den ikke, brukes Wikipedia-sammendraget av selskapet i stedet.
- **Illustrasjoner:** Pollinations sin gratis bilde-AI tegner ett bilde per scene.
- **Animasjon:** CSS-animasjoner og partikler i nettleseren.
- **Musikk:** en liten synth (Web Audio) i nettleseren – rytme og akkorder velges ut fra stemningen AI-en foreslår.
- **Deling:** «Del»-knappen gir en lenke (`#c=Selskap&l=no`) som andre kan åpne.

Alt ligger i én fil, `index.html`. Ingen server, ingen byggesteg.

## Publisering (gratis) med GitHub Pages
1. Gå til repoet på GitHub → **Settings → Pages**.
2. Under *Build and deployment*: velg **Deploy from a branch**, velg branchen og mappen `/ (root)`, trykk **Save**.
3. Etter et minutt ligger siden på
   `https://<brukernavn>.github.io/<repo>/selskapsanimasjon/`

## Begrensninger
- Pollinations sin gratisversjon kan være treg eller midlertidig opptatt ved mye trafikk – prøv igjen om litt.
- AI kan ta feil om mindre kjente selskaper. Manuset vises under filmen så du kan sjekke det.
