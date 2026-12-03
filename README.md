# Un Passo — Link Bridge

Pagina ponte leggera per **Un Passo** (`com.unpasso`), pensata per portare chi arriva dai social (come Instagram o TikTok) verso la scheda dell'app su Google Play senza intoppi nel browser interno.

## Contenuto

- `index.html`: landing page statica in HTML, CSS e JavaScript con supporto **IT / EN** (rilevamento automatico della lingua del browser e switch manuale).
- Puntamento diretto a `https://play.google.com/store/apps/details?id=com.unpasso`.
- Riferimento all'informativa sulla privacy: `https://yuu04rip.github.io/unpasso-privacy/`.

## Deploy su Cloudflare

Il progetto è ospitato su Cloudflare all'indirizzo:
- `https://un-passo-link.delgiova04.workers.dev/`

Per aggiornare la pagina:
1. Modifica `index.html` (e `README.md` se necessario) nel repository e fai il commit.
2. Verifica che il deployment su Cloudflare completi con esito positivo e controlla il risultato in una scheda privata/incognito.
