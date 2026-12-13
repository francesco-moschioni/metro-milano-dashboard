# Dashboard Metro Milano

Sito statico in 5 pagine (aggiornato al 13 dicembre 2026): panoramica e meeting, fonti disponibili, sketch di ricerca, approfondimenti, Risultato 1.

Online: https://francesco-moschioni.github.io/metro-milano-dashboard/

Copia pubblica della cartella `docs/dashboard` della repo di lavoro (privata). Le pagine leggono i dati (`*.json`, `*.csv`) da questa cartella, quindi aprendo `index.html` con doppio clic i grafici restano vuoti. Per vederla:

```
cd docs/dashboard
python -m http.server 8000
```

poi apri http://localhost:8000. Serve la connessione a internet per font e due librerie (h3-js, PapaParse).

I CSV qui sono aggregati (per esagono o quartiere) e sono un'eccezione voluta al `.gitignore`.
