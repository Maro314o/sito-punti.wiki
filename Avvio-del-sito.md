
# Guida all'uso del sito dei punti

## Introduzione

Questa guida ti aiuterà a configurare e utilizzare il sito dei punti. Si presume che tu abbia familiarità con Git/GitHub, Python e i database. Se non conosci questi strumenti, ti consigliamo di acquisire una conoscenza di base prima di procedere.  
Se durante la lettura di questa wiki incontri termini o concetti che non conosci o ti risultano poco chiari, consulta le risorse di apprendimento disponibili [[qui|Risorse per l'apprendimento]], comprese quelle utilizzate dagli sviluppatori.

---

## 1. Clonare la repository e installare le librerie

Dopo aver forkato e clonato la repositoria, è necessario installare le librerie richieste. Per una gestione più pulita delle dipendenze, si consiglia di utilizzare un ambiente virtuale Python.  
**Nota:** I passaggi descritti sono stati testati solo con Python 3.11.4. Versioni successive potrebbero non funzionare correttamente.

### Creare un ambiente virtuale:

Le librerie necessarie sono elencate nel file `requirements.txt`. Segui questi passaggi per configurare un ambiente virtuale e installare le librerie:
```bash
python3 -m venv .venv  
source .venv/bin/activate  # Per macOS/Linux  
.\.venv\Scripts\activate  # Per Windows  
pip install -r requirements.txt
```

Se riscontri problemi:
- Verifica che la versione di `Werkzeug` sia `2.2.2`.
- Controlla di utilizzare la versione di Python consigliata.

---

## 2. Avviare il sito

Per avviare il sito, esegui il seguente comando nella directory principale della repository:
```bash
python3 main.py
```

Il comando avvierà un server locale disponibile all'indirizzo `http://127.0.0.1:5000`.  
Potrai accedere alle pagine pubbliche tramite il browser. Per utilizzare le funzionalità riservate, come la gestione dei punti o il caricamento di file Excel, è necessario configurare un account amministratore. Il processo per creare il primo account amministratore è descritto nella sezione successiva.

---

## 2.5. Configurare una secret key

La **secret key** è utilizzata per la crittografia dei dati trasmessi. Per lo sviluppo o il testing puoi saltare questo passaggio. Se invece desideri configurarla, segui queste istruzioni:

1. Apri il file `secret_token.txt` nella directory `secrets`.
2. Inserisci un valore casuale o utilizza uno strumento per generare token sicuri.

---

## 3. Configurare le credenziali admin di default

Per accedere alla pagina **admin**, è necessario creare un account amministratore iniziale. Segui questi passaggi:

1. Modifica il file `secret_starter_admin_password.txt` nella directory `secrets` per impostare una password.  
   - **Nota:** Se il campo della password è vuoto, l'account non verrà creato.
2. Accedi alla pagina `/init_starter_admin` tramite il browser.
3. Verrà creato un account amministratore con l'email predefinita `s-admin.starter@isiskeynes.it`.

**Importante:** Dopo la creazione dell'account, il file `secret_starter_admin_password.txt` verrà eliminato automaticamente. Assicurati di ricordare la password, a meno che tu non voglia reimpostare il database.  
La creazione di ulteriori amministratori può essere effettuata in seguito in modo più semplice, tramite la pagina **Crea admin** nella dashboard del sito.

---

## 4. Accesso e utilizzo delle funzionalità admin

Dopo aver configurato l'account amministratore, effettua l'accesso utilizzando le credenziali appena create. Una volta loggato, avrai accesso alla pagina **admin dashboard**, dove potrai:

- Caricare file Excel per aggiornare i dati.
- Modificare i punti degli utenti.
- Visualizzare i punti di tutti gli utenti.

---

## Altre informazioni importanti

### Gestione dei punti e creazione di nuovi account

Per aggiungere nuovi account non amministrativi o modificare i punti degli utenti, è necessario caricare un file Excel formattato correttamente. Consulta la guida alla [[formattazione del file Excel|Formattazione del file excel]] per assicurarti che il file sia compatibile.

### Risorse future

Saranno resi disponibili i seguenti materiali:
- File di esempio per il database.
- Modelli Excel precompilati per facilitare il testing e l'importazione dei dati.
