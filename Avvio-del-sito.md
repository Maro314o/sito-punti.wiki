# Guida all'uso del sito dei punti

## Introduzione

Questa guida ti aiuterà a configurare e utilizzare il sito dei punti. Si presume che tu abbia familiarità con Git/GitHub, Python e i database. Se non conosci questi strumenti, ti consigliamo di acquisire una conoscenza di base prima di procedere.  
Se durante la lettura di questa wiki non conosci il significato di qualche termine, puoi trovare delle risorse di apprendimento utili [[qui|Risorse per l'apprendimento]], comprese quelle che gli sviluppatori hanno usato per imparare.

---

## 1. Clonare la repository e installare le librerie

Dopo aver clonato la repository, è necessario installare le librerie richieste. Si consiglia di utilizzare un ambiente virtuale Python per una gestione più pulita delle dipendenze.
**Attenzione:** I passaggi descritti sono stati testati solo per Python 3.11.4. Le versioni successive potrebbero non funzionare correttamente.

### Per configurare un ambiente virtuale:

Le librerie necessarie sono elencate nel file `requirements.txt`. Per configurare un ambiente virtuale e installare le librerie, segui questi passaggi:
```bash
python3 -m venv .venv  
source .venv/bin/activate  # Per macOS/Linux  
.\.venv\Scripts\activate  # Per Windows  
pip install -r requirements.txt
```
Se riscontri problemi, verifica che la versione di `Werkzeug` sia la `2.2.2` e verifica la tua versione di Python. Versioni diverse potrebbero causare errori.

---
## 2. Avviare il sito

Per avviare il sito, esegui il seguente comando nella directory principale della repository:
```bash
python3 main.py
```
Questo comando avvierà il server locale a http://127.0.0.1:5000
Potrai quindi accedere alle pagine che non richiedono un account tramite il tuo browser. Per accedere alle funzionalità riservate, come la gestione dei punti e il caricamento di file excel, è necessario configurare un account amministratore, 


---
## 2.5. Configurare una secret key

La secret key è utilizzata per la crittografia dei dati trasmessi. Se stai solo sperimentando/sviluppando o testando l'applicazione, puoi saltare questo passaggio. Altrimenti, segui questi passaggi:

1. Apri il file secret_token.txt che puoi trovare nella directory secrets.
2. Inserisci un valore casuale o generato tramite uno strumento di creazione di token sicuri.


---

## 3. Configurare le credenziali di default

Per accedere alla pagina **admin**, è necessario un account amministratore. Segui questi passaggi per configurarlo:


1. Modifica il file secret_starter_admin_password.txt che puoi trovare nella directory secrets per impostare una password.
   - **Nota:** Se il campo della password è vuoto, l'account non sarà creato.
2. Accedi alla pagina `/init_starter_admin` nel tuo browser.
3. L'operazione creerà un account con l'email `s-admin.starter@isiskeynes.it`.

**Importante:** Dopo la creazione dell'account, il file `secret_starter_admin_password` verrà eliminato automaticamente. Assicurati di ricordare la password, a meno che tu non voglia reimpostare il database.

---

## 4. Accesso e utilizzo delle funzionalità admin

Una volta creato l'account amministratore, accedi al sito utilizzando le credenziali appena configurate. Dopo aver effettuato il login, avrai accesso alla pagina **admin**, dove potrai:

- Caricare file Excel per aggiornare i dati.
- Modificare i punti degli utenti.
- Visualizzare i punti di tutti gli utenti.

---

## Altre informazioni importanti

### Gestione dei punti e creazione di nuovi account

Per modificare i punti o aggiungere nuovi account non amministrativi, è necessario caricare un file Excel formattato correttamente. Consulta il [[formato specifico|Formattazione del file excel]] per assicurarti che il file sia compatibile.

### Risorse future

Saranno resi disponibili i seguenti materiali:
- File di esempio per il database.
- Modelli Excel precompilati per facilitare il testing e l'importazione dei dati.
