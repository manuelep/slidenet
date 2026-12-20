# Presentazioni modulari e riutilizzabili: repository di modulo

Questa repository contiene **un modulo** (una presentazione: una lezione, un intervento, un corso
breve), costruito assemblando **sezioni** riutilizzabili. Il comando `python tools/slidenet.py` fa per te le operazioni ripetitive con Git, così non devi ricordare i dettagli.

Indice: [Filosofia](#filosofia) · [Cosa serve](#cosa-serve) · [Com'è fatta](#come-è-fatta-la-repository) ·
[Concetti](#i-concetti-in-breve) · [Primi passi](#primi-passi) · [Casi d'uso](#casi-duso) ·
[Riferimento dei comandi](#riferimento-dei-comandi) · [Regole d'oro](#regole-doro) ·
[Problemi frequenti](#problemi-frequenti)

---

## Filosofia

Le presentazioni sono costruite con **mattoncini**: le *sezioni*, ciascuna su un solo argomento.
Un modulo è una costruzione fatta con i mattoncini scelti per quella presentazione.

- **Ogni sezione ha una casa** (la sua *origine*): la repository del modulo in cui è nata. Chi
  l'ha scritta ne è il riferimento, e solo l'origine decide come la sezione cambia.
- **Chi riusa una sezione ne riceve una copia** collegata all'origine. La copia non cambia da sola:
  il tuo modulo resta stabile mentre ci lavori, e lo aggiorni **solo quando lo decidi tu**, sapendo
  cosa arriva.
- **I miglioramenti tornano all'origine come proposte**, che vengono riviste prima di entrare. Così le
  correzioni fatte in un modulo possono arricchire tutti gli altri, senza modifiche a sorpresa e
  con un controllo sulla coerenza e sulla qualità dei contenuti.
- **Il tema grafico è uno solo** (cartella `common/`, preambolo `preamble.tex`): tutti i
  moduli hanno lo stesso aspetto e ogni nuova macro o pacchetto si aggiunge in un unico punto.
- **Non c'è un archivio centrale**: i moduli sono repository alla pari, che si scambiano sezioni.
  Il comando `list` mostra cosa è disponibile nella rete.

Se ti trovi a fare qualcosa che va contro questi principi (ad esempio modificare a mano la copia di
una sezione altrui senza proporre la modifica), fermati e vedi i [casi d'uso](#casi-duso).

---

## Cosa serve

- **Git**, con `git subtree` (incluso in Git per Windows e nelle versioni recenti su macOS e Linux).
- **Python 3.8 o successivo**. Lo script usa solo la libreria standard: niente da installare.
- **Docker**, solo per compilare i PDF in locale (oppure lavori su Overleaf, vedi sotto).

Su Windows usa `py tools/slidenet.py ...` se `python` non funziona. Per accorciare i comandi puoi creare un
alias, ad esempio:

```bash
# macOS / Linux / Git Bash (aggiungilo al tuo profilo di shell)
alias slidenet='python tools/slidenet.py'
```

```powershell
# PowerShell (aggiungilo al tuo profilo)
function slidenet { python tools/slidenet.py @args }
```

Negli esempi qui sotto uso il comando completo `python tools/slidenet.py`; con l'alias scrivi solo `slidenet`.

Prima di iniziare, imposta il tuo nome in Git (compare nelle proposte che invii):
`git config --global user.name "Nome Cognome"`.

---

## Com'è fatta la repository

```
mio-modulo/
  main.tex            # generato da "compose": non modificarlo a mano
  modulo.json         # titolo, autore, data e ORDINE delle sezioni (lo modifichi tu)
  slidenet.json           # provenienza delle sezioni e peer (lo gestisce lo script)
  common/             # tema grafico: collegato alla repository sorgente (vedi "tema")
  sezioni/
    introduzione/            # una cartella per sezione
      introduzione.tex       #   i frame (inizia con \section{...})
      standalone.tex  #   permette di compilare la sezione da sola
      pics/           #   le immagini della sezione
  tools/              # script slidenet.py e ambiente Docker per la compilazione
  compose.yaml        # avvia la compilazione in Docker
```

---

## I concetti in breve

| Termine | Significato |
|---|---|
| **Sezione propria** | l'hai creata tu in questa repository: questa è la sua *origine* |
| **Sezione derivata** | copia collegata di una sezione la cui origine è un'altra repository |
| **Origine** | la repository che possiede la sezione: pubblica un branch chiamato `sezione/<nome>` |
| **Peer** | un'altra repository della rete, da cui puoi riusare sezioni (`peer`, `list`) |
| **Proposta** | modifica a una sezione derivata, inviata all'origine su un branch `proposta/<autore>/<sezione>` |
| **Tema** | la cartella `common/`, con una sola sorgente per tutta la rete |

I **nomi delle sezioni sono unici nella rete** (solo minuscole, numeri e `_`, ad esempio `introduzione`,
`contesto_e_obiettivi`): se due sezioni avessero lo stesso nome, non si potrebbero usare nello stesso modulo.

---

## Cosa deve contenere il tema

Il tema è la cartella `common/`, collegata con `tema <url>` a una repository sorgente che ha questa struttura
alla radice:

```
preamble.tex     # OBBLIGATORIO: pacchetti, tema beamer, colori, valori predefiniti (\author, \institute, \logo...)
pics/            # immagini comuni (loghi...): trovate per nome da tutte le sezioni
*.sty, *.tex     # file di tema o slide ricorrenti (ad esempio quelle di chiusura)
```

`main.tex` e gli `standalone.tex` delle sezioni caricano il tema con `\input{preamble}`, quindi tutto ciò che
le sezioni richiedono (colori, macro, pacchetti) deve essere definito lì. Non essendo previste altre dipendenze,
qualunque stile beamer può essere usato.

---

## Primi passi

Per creare un nuovo modulo:

1. Crea la repository dal template (su GitHub: **Use this template**), poi clonala.
2. Collega il tema grafico alla sua sorgente:

   ```bash
   python tools/slidenet.py tema https://github.com/ORG/tema-presentazioni.git
   ```
3. Importa l'elenco delle altre repository della rete da una che già la conosce:

   ```bash
   python tools/slidenet.py peer import https://github.com/ORG/modulo-a.git
   python tools/slidenet.py list
   ```
4. Scrivi in `modulo.json` il titolo, il sottotitolo, l'autore e la data (`"auto"` = data
   di compilazione). Poi continua con i casi d'uso.

---

## Casi d'uso

### 1. Vedere quali sezioni esistono già

```bash
python tools/slidenet.py list
```

```
SEZIONE                      REPOSITORY         QUI
introduzione                        modulo-b         disponibile
risultati                        modulo-a         gia' presente
```

Mostra le sezioni pubblicate dalle repository della rete (`peer ls` le elenca). Per aggiungerne una:
`python tools/slidenet.py peer add <nome> <url>`.

### 2. Riusare una sezione di un'altra repository

```bash
python tools/slidenet.py derive modulo-b introduzione --usa
```

Crea `sezioni/introduzione/` come copia collegata a quella di `modulo-b` e la aggiunge in coda a
`modulo.json` (`--usa`). Puoi indicare un peer per nome o un URL. Poi cambia l'ordine delle
sezioni modificando l'elenco `"sezioni"` di `modulo.json`.

### 3. Scrivere una sezione nuova

```bash
python tools/slidenet.py new-section metodologia --titolo "La metodologia" --usa
```

Poi:

1. scrivi i frame in `sezioni/metodologia/metodologia.tex` e metti le immagini in `sezioni/metodologia/pics/`;
2. fai commit (`git add -A && git commit -m "Scrivo la sezione metodologia"`);
3. **pubblica**, per renderla disponibile agli altri moduli:

   ```bash
   python tools/slidenet.py publish
   ```

Le immagini vengono richiamate **per nome semplice** (`\includegraphics{mappa.png}`). Due sezioni
dello stesso modulo non devono avere immagini con lo stesso nome: `check` lo segnala.

### 4. Comporre e compilare il modulo

```bash
python tools/slidenet.py compose     # genera main.tex da modulo.json
python tools/slidenet.py build       # compila main.tex con Docker: il PDF e' in dist/
```

Per compilare una sezione da sola: `python tools/slidenet.py build sezioni/introduzione/standalone.tex`.
Su Overleaf: collega questa repository con la sincronizzazione GitHub e compila `main.tex`.
Rigenera `main.tex` con `compose` ogni volta che cambi `modulo.json` o aggiungi sezioni, e fai commit di `main.tex`
(serve a Overleaf e a chi clona la repository).

### 5. Correggere una sezione derivata e proporre la correzione

1. Modifica il file in `sezioni/<nome>/` come vuoi, e fai commit. Funziona subito nel tuo modulo.
2. Invia la correzione come proposta all'origine:

   ```bash
   python tools/slidenet.py contribute introduzione
   ```

   Lo script crea sull'origine un branch `proposta/<tuo-nome>/introduzione` e, se l'origine è su GitHub, ti
   mostra il link per aprire la pull request (con `--pr` la apre la GitHub CLI, se installata).
3. Quando l'origine la accetta e ti avvisa, aggiorna la sezione (caso 6).

### 6. Controllare e aggiornare le sezioni derivate

```bash
python tools/slidenet.py status
python tools/slidenet.py update
```

`status` ti dice, per ogni sezione, se è allineata, se l'origine ha novità, se hai modifiche locali:

```
SEZIONE                    TIPO       STATO
common                     tema       allineata
introduzione                      derivata   origine aggiornata (usa update introduzione)
metodologia                 propria    pubblicata; proposte da rivedere: 1 (proposta/rossi/metodologia)
```

`update` senza nomi aggiorna **tutte** le sezioni derivate e il tema, dopo aver chiesto conferma
(`--si` per non chiederla). Con un nome, ad esempio `update introduzione`, aggiorna solo quella.
Non aggiornare a ridosso di una presentazione: usa `status` per decidere quando farlo.

Se la tua copia e l'origine hanno modificato le stesse righe, Git segnala un **conflitto**: apri il
file, scegli il testo giusto, poi `git add -A`, `git commit` e rilancia `update`.

### 7. Se sei il proprietario di una sezione: rivedere e accettare una proposta

1. `status` ti segnala le proposte ricevute (`proposte da rivedere`).
2. Sull'origine apri la pull request (da `proposta/<autore>/<sezione>` verso `sezione/<sezione>`),
   rivedila (con chi coordina il gruppo) e accettala con **Merge**.
3. In locale porta la modifica nella cartella della sezione e riallinea il branch:

   ```bash
   python tools/slidenet.py integrate introduzione
   python tools/slidenet.py publish introduzione
   ```
4. Cancella il branch di proposta dall'origine (da GitHub, dopo il merge).

### 8. La sezione non va più bene per te: scollegarla

```bash
python tools/slidenet.py detach introduzione introduzione_estesa
```

La copia diventa una **sezione propria con un nuovo nome** (il nome originale resta all'origine, e i
nomi sono unici). Pubblicala con `publish`: da quel momento altri moduli possono riusarla.

### 9. Togliere una sezione dal modulo

```bash
python tools/slidenet.py remove introduzione
```

La rimuove dalla cartella, da `slidenet.json` e da `modulo.json`. Per una sezione propria chiede conferma.

---

## Riferimento dei comandi

Ogni comando ha l'aiuto integrato: `python tools/slidenet.py <comando> --help`.

| Comando | Cosa fa |
|---|---|
| `new-section <nome> [--titolo T] [--usa] [--solo-locale]` | crea `sezioni/<nome>/` dal modello, la registra come propria e crea il branch `sezione/<nome>` (lo invia a `origin` salvo `--solo-locale`). `--usa` la aggiunge a `modulo.json` |
| `publish [nomi...]` | aggiorna e invia i branch `sezione/<nome>` delle sezioni proprie (tutte, se non indichi nomi). Richiede che non ci siano modifiche non salvate |
| `integrate [nomi...]` | per i proprietari: porta nella cartella della sezione le modifiche arrivate sul branch `sezione/<nome>` (ad esempio una proposta accettata) |
| `derive <peer o URL> <nome> [--ref R] [--usa]` | riusa la sezione `<nome>` di un'altra repository; di default usa il branch `sezione/<nome>` |
| `update [nomi...] [--si]` | aggiorna le sezioni derivate e il tema (tutti, se non indichi nomi, con conferma) |
| `contribute <nome> [--autore A] [--pr]` | invia le tue modifiche a una sezione derivata come proposta all'origine |
| `detach <nome> <nuovo_nome>` | scollega una sezione derivata e la rende propria con un nuovo nome |
| `remove <nome> [--si]` | toglie una sezione dalla repository |
| `list [peer o URL]` | elenca le sezioni disponibili nella rete (o in un solo peer) |
| `peer ls \| add <nome> <url> \| rm <nome> \| import <url>` | gestisce l'elenco delle repository della rete; `import` copia i peer da un'altra repository |
| `tema <url> [ref]` | collega `common/` alla repository sorgente del tema (da fare una volta) |
| `status` | stato di tutte le sezioni |
| `compose` | genera `main.tex` da `modulo.json` |
| `check [--compila]` | controlla la coerenza (cartelle, `modulo.json`, immagini duplicate); con `--compila` compila anche ogni sezione da sola |
| `build [file.tex]` | compila con Docker (default `main.tex`; il PDF finisce in `dist/`) |

`modulo.json`:

```json
{
  "titolo": "Titolo della presentazione",
  "sottotitolo": "Un sottotitolo",
  "autore": "Nome Cognome",
  "data": "Milano, marzo 2026",
  "logo": "logo.png",
  "chiusura": "saluti",
  "sezioni": ["contesto", "metodologia", "risultati"]
}
```

| Campo | Significato |
|---|---|
| `titolo`, `sottotitolo` | compaiono nella slide del titolo |
| `autore` | opzionale: se vuoto vale il valore predefinito del tema |
| `data` | testo libero; `"auto"` stampa la data di compilazione |
| `logo` | opzionale: nome di un'immagine (in `common/pics/` o in una sezione), mostrata sotto il titolo |
| `chiusura` | opzionale: nome di un file `.tex` del tema (senza estensione) da includere alla fine, ad esempio le slide di saluti |
| `sezioni` | elenco ordinato delle sezioni del modulo |

---

## Regole d'oro

1. **Fai commit prima di ogni comando che tocca Git** (`publish`, `update`, `derive`, ...): se ci sono modifiche non
   salvate, lo script si ferma e te lo dice.
2. **Non aggiornare a sorpresa**: usa `status`, poi `update`. Un modulo già pronto per essere presentato non si aggiorna.
3. **Le correzioni alle sezioni altrui passano da `contribute`**, non restano solo nel tuo modulo.
4. **Non modificare a mano `main.tex`, `slidenet.json` né i branch `sezione/*`**: li gestiscono i comandi.
5. **Non rinominare né spostare a mano** le cartelle in `sezioni/`: usa `detach` o `remove`.
6. **Si riusa sempre dall'origine**: se `introduzione` nasce in `modulo-b`, la deriva da lì, anche se la trovi
   anche in un altro modulo (altrimenti i contributi di ritorno si complicano).
7. **Pacchetti LaTeX e colori nuovi si aggiungono solo nel tema** (`preamble.tex`, repository del tema), con
   una proposta rivista: le sezioni devono compilare in qualunque modulo.

---

## Problemi frequenti

| Messaggio o sintomo | Cosa fare |
|---|---|
| «Ci sono modifiche non salvate» | `git status`, poi `git add -A && git commit -m "..."` (o `git stash`) e rilancia |
| `update` segnala un conflitto | apri i file con `<<<<<<<`, scegli il testo, `git add -A`, `git commit`, poi rilancia `update` |
| «File preamble.tex not found» | manca il tema: `python tools/slidenet.py tema <url-del-tema>`; controlla che esista `common/preamble.tex` |
| `publish` rifiuta il push | qualcuno ha inviato modifiche al branch `sezione/<nome>`: lancia `integrate <nome>` e poi `publish` |
| `derive` dice che il branch non esiste | l'origine non ha ancora pubblicato la sezione, o il nome è sbagliato: controlla con `list` |
| Un'immagine appare diversa dal previsto | probabile nome duplicato tra due sezioni: `python tools/slidenet.py check` |
| Nella cronologia compaiono commit «Split 'sezioni/...' into commit» | è normale: li crea `publish` (opzione `--rejoin` di `git subtree`) per poter integrare in seguito le proposte |
| Repository privata, richiesta di password | le operazioni usano le tue credenziali Git: verifica di avere accesso alla repository dell'origine |

Per tutto il resto chiedi a chi mantiene il template, e se trovi un errore nello script segnalalo allegando
l'output del comando.
