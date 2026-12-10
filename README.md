# n8n + Apify templates

Ready-to-import [n8n](https://n8n.io) workflows that call scrapers published on the Apify Store by [homelabitalia](https://apify.com/homelabitalia). Free, MIT licensed.

*Italiano più sotto.*

## Templates

| File | What it does |
|---|---|
| [`templates/subito-telegram.json`](templates/subito-telegram.json) | Every 10 minutes checks Subito.it (Italian classifieds) and sends **only new listings** to Telegram |
| [`templates/paginegialle-sheets.json`](templates/paginegialle-sheets.json) | Searches a business category in a city on PagineGialle (Italian Yellow Pages) and appends name, address, phones, email, website, VAT number and rating to Google Sheets |

Tested in n8n 3.2.2: the Apify calls and the message/column mapping work with real data. The final Telegram / Google Sheets step uses the standard n8n nodes with your own credentials.

## Setup

1. In n8n: menu **⋯ → Import from File** and pick the `.json` file.
2. Create a free Apify account and copy your API token (Apify Console → Settings → API & Integrations). The free plan includes $5/month of usage.
3. In n8n create a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`, and select it in the HTTP Request node.
4. Edit the JSON body of the Apify node (search terms, location, limits) and set your Telegram chat ID or Google Sheet URL.

On the first run the monitor workflow only records the current listings; from the second run on you get just the new ones.

## Use the same pattern with other Actors

Every Actor below accepts a JSON input and can be called from n8n with the same HTTP Request node: just change the Actor name in the URL
`https://api.apify.com/v2/acts/homelabitalia~<actor-name>/run-sync-get-dataset-items`. Most have a **monitor mode** that returns only items not seen in previous runs, which is ideal for alerts.

| Actor | Sites |
|---|---|
| [subito-it-scraper](https://apify.com/homelabitalia/subito-it-scraper) | Subito.it |
| [paginegialle-scraper](https://apify.com/homelabitalia/paginegialle-scraper) | PagineGialle.it |
| [stepstone-scraper](https://apify.com/homelabitalia/stepstone-scraper) | StepStone DE/AT/BE, Totaljobs, CWJobs, Jobsite |
| [jobs-ch-scraper](https://apify.com/homelabitalia/jobs-ch-scraper) | jobs.ch, jobup.ch |
| [infojobs-scraper](https://apify.com/homelabitalia/infojobs-scraper) | InfoJobs.net (Spain) |
| [welcome-to-the-jungle-scraper](https://apify.com/homelabitalia/welcome-to-the-jungle-scraper) | Welcome to the Jungle (FR, US, UK, ES, BE, DE, CZ) |
| [autoscout24-scraper](https://apify.com/homelabitalia/autoscout24-scraper) | AutoScout24 |
| [otomoto-autovit-standvirtual-scraper](https://apify.com/homelabitalia/otomoto-autovit-standvirtual-scraper) | Otomoto, Autovit, Standvirtual |
| [kleinanzeigen-scraper](https://apify.com/homelabitalia/kleinanzeigen-scraper) | Kleinanzeigen.de |
| [leboncoin-scraper](https://apify.com/homelabitalia/leboncoin-scraper) | Leboncoin |
| [marktplaats-2dehands-scraper](https://apify.com/homelabitalia/marktplaats-2dehands-scraper) | Marktplaats, 2dehands |
| [wallapop-scraper](https://apify.com/homelabitalia/wallapop-scraper) | Wallapop |
| [vinted-scraper](https://apify.com/homelabitalia/vinted-scraper) | Vinted |
| [olx-scraper](https://apify.com/homelabitalia/olx-scraper) | OLX PL, PT, RO, BG, UA |
| [fotocasa-scraper](https://apify.com/homelabitalia/fotocasa-scraper) | Fotocasa |
| [rightmove-scraper](https://apify.com/homelabitalia/rightmove-scraper) | Rightmove |

Use the data lawfully and respect the GDPR: no spam with business contacts.

---

## Italiano

Workflow n8n pronti da importare che usano gli Actor Apify di homelabitalia.

- **subito-telegram.json**: ogni 10 minuti cerca su Subito.it e ti manda su Telegram solo gli annunci nuovi. Nel nodo Apify modifica `searchQueries`, `region`, `maxPrice`; nel nodo Telegram scegli il bot e il chat ID.
- **paginegialle-sheets.json**: cerca una categoria in una città e aggiunge al foglio Google nome, indirizzo, telefoni, WhatsApp, email, sito, partita IVA e valutazione. Nel nodo Apify modifica `keywords` e `locations`.

Importazione: in n8n menu ⋯ → Import from File. Credenziale **Header Auth** per Apify: nome `Authorization`, valore `Bearer IL_TUO_TOKEN_APIFY`. Il piano gratuito Apify include 5 $ al mese.

Problemi o richieste: apri una issue.
