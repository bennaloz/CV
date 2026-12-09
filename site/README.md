# bennaloz.it

Sito statico (HTML e CSS, nessuna build). Ogni push su `main` che tocca `site/` lo pubblica su GitHub Pages
tramite `.github/workflows/pages.yml`. Questo file non viene pubblicato.

## Pubblicazione: configurazione una tantum

1. Su GitHub, in **Settings › Pages**, imposta **Source** su **GitHub Actions**.
2. Nello stesso pannello, in **Custom domain**, scrivi `bennaloz.it` e salva.
3. Su Register.it, nella gestione DNS di `bennaloz.it`:
   - quattro record `A` per `@` verso `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`;
   - un record `CNAME` per `www` verso `bennaloz.github.io`;
   - togli eventuali record `A` o `CNAME` di parcheggio che Register.it crea per `@` e `www`.
4. Quando il dominio risulta verificato (può volerci qualche ora per la propagazione DNS), attiva **Enforce HTTPS**.

Per evitare che altri account colleghino il dominio, verificalo anche in **Settings › Pages** del profilo
GitHub (**Add a domain**), aggiungendo su Register.it il record `TXT` che GitHub indica.

## Controllo dei testi

```bash
vale site/
```
