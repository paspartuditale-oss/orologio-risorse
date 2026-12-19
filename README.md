[README(3).md](https://github.com/user-attachments/files/36575107/README.3.md)
# orologio-risorse
conto alla rovescia per la fine delle risorse del pianeta terra
<div align="center">

# ⏳ Orologio delle Risorse

**Quanto tempo resta alle risorse naturali del pianeta, al ritmo di consumo attuale.**

Conti alla rovescia in tempo reale, in un solo file HTML.

![Licenza MIT](https://img.shields.io/badge/licenza-MIT-green)
![HTML](https://img.shields.io/badge/HTML%2FJS-vanilla-orange)
![Dipendenze](https://img.shields.io/badge/dipendenze-zero-brightgreen)

[Demo online](https://TUOUTENTE.github.io/orologio-risorse/) · [Segnala un problema](https://github.com/TUOUTENTE/orologio-risorse/issues)

</div>

---

## ✨ Funzioni

- **13 risorse** in 4 categorie: Energia, Metalli, Minerali, Natura
- **Timer live** in anni, giorni, ore, minuti e secondi, con la data stimata di fine
- **Banner "La prima a finire"** con il timer grande
- **Colori di urgenza**: 🔴 sotto i 30 anni, 🟠 sotto i 60, 🟢 oltre
- **Filtri** per categoria e ordinamento per urgenza o A–Z
- **Cursore dei consumi** da -3% a +5% all’anno, con ricalcolo di tutti i timer
- **Tema chiaro e scuro** automatico, adatto al telefono
- **Zero dipendenze**: un solo `index.html`, nessuna build

## 📊 Risorse incluse

| Categoria | Risorse |
|---|---|
| Energia | Petrolio, gas naturale, carbone, uranio |
| Metalli | Rame, oro, argento, zinco, nichel |
| Minerali | Cobalto, litio, fosfati |
| Natura | Suolo fertile |

## 🚀 Uso

Apri `index.html` nel browser. Oppure avvia un piccolo server locale:

```bash
python3 -m http.server 8000
```

poi vai su <http://localhost:8000>.

## 🧮 Come si calcola

Si usa il rapporto **riserve/produzione (R/P)**: riserve note divise per il consumo annuo.

Se i consumi crescono (o calano) di una percentuale annua `g`, la durata `T` in anni diventa:

```
T = ln(1 + R/P · ln(1 + g)) / ln(1 + g)
```

Con `g = 0` vale semplicemente `T = R/P`. Se i consumi calano abbastanza, la risorsa non si esaurisce mai e l’app mostra ∞.

### ⚠️ Limiti

I valori sono **ordini di grandezza** ricavati da USGS, Energy Institute, FAO e IEA. Sono stime indicative, **non previsioni**:

- nuove scoperte aumentano le riserve
- riciclo e sostituzione riducono la domanda
- i prezzi cambiano ciò che è economicamente estraibile
- “esaurita” significa riserve sfruttabili finite, non scomparsa fisica

## ➕ Aggiungere una risorsa

In `index.html` aggiungi una riga all’array `D`:

```js
["Nome","🔹","Categoria",anni_RP,"Nota breve."]
```

Se la categoria è nuova, compare da sola tra i filtri.

## 🌐 Pubblicare con GitHub Pages

Il workflow `.github/workflows/pages.yml` pubblica il sito a ogni push su `main`.
Su GitHub vai in **Settings → Pages → Source** e scegli **GitHub Actions**.

## 🗺️ Idee future

- [ ] Acqua dolce, sabbia, elio, terre rare
- [ ] Grafico dell’andamento fino all’esaurimento
- [ ] Pagina di dettaglio con le fonti per ogni risorsa
- [ ] Condivisione dello scenario tramite link
- [ ] Versione in inglese

## 🤝 Contribuire https://paypal.me/nessuno186folgore

Le proposte sono benvenute. Apri una issue o una pull request, citando la fonte dei dati se modifichi un valore.

## 📄 Licenza

MIT, vedi [LICENSE](LICENSE).
