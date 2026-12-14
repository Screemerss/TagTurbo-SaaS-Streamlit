# TagTurbo

**Genera i tag SEO per i tuoi video YouTube studiando i video concorrenti.**
Di **screemerssoftware** · Italiano e inglese.

Scrivi l'argomento del tuo video. TagTurbo cerca i video più visti su quell'argomento e ne legge i tag, poi ti propone:

1. **Tag ad alta performance**: quelli usati dai concorrenti che funzionano.
2. **Tag a bassa concorrenza (long-tail)**: varianti più specifiche, con cui è più facile farsi trovare.

Puoi scaricare tutti i tag in CSV.

## Gratis e PRO

- **Gratis**: 5 ricerche.
- **PRO** (membership Ko-fi): ricerche illimitate e un filtro per escludere le parole che non ti interessano.

## Avvio

```powershell
pip install -r requirements.txt
streamlit run app.py
```

La chiave di sblocco PRO si imposta nei *secrets* di Streamlit e non va mai scritta nel codice:

```toml
# .streamlit/secrets.toml
kofi_key = "la-tua-chiave"
```

## ☕ Sostieni il progetto

[![Sostienimi su Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/screemerss)

## Licenza

[MIT](LICENSE)

---
**English:** TagTurbo analyzes top competitor videos for your topic and generates high-performance and long-tail YouTube SEO tags, exportable as CSV. Built with Streamlit, IT/EN interface.
