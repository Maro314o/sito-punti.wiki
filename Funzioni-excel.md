# Funzionamento del caricamento del file Excel

## Excel Utils
### excel_write_utils
##### aggiungi_riga_excel:
Aggiunge alla fine del file excel già salvato in memoria una riga con gli argomenti specificati
``` python
def aggiungi_riga_excel(
    data: str,
    stagione: int,
    classe: str,
    nominativo: str,
    attivita: str,
    punteggio: float,
) -> None:
```

##### elimina_riga_excel:
Elimina la riga del file excel già salvato che corrisponde agli argomenti passati
``` python
def elimina_riga_excel(
    data: str,
    stagione: int,
    classe: str,
    nominativo: str,
    attivita: str,
    punteggio: float,
) -> None:
```

### load_excel_helpers
##### elimina_studenti_non_presenti:
Elimina tutti gli studenti che non fanno parte della lista degli studenti passati nel file excel
``` python 
def elimina_studenti_non_presenti(nominativi_trovati: set[str]) -> None:
    for utente in db_funcs.elenco_studenti():
        if utente.nominativo not in nominativi_trovati:
            db.session.delete(utente)
```

##### riga_nulla:
Controlla se la riga che stiamo analizzando è nulla (quindi composta da valori nan)

``` python
def riga_nulla(riga: list[str]) -> bool:
    return all(str(valore).lower() == "nan" for valore in riga)
```

##### reset_database:
Prepara il database per uno stato di scrittura via il caricamento di un file excel, resettandolo e creando le classi e squadre base `admin` e `Nessuna_squadra`
``` python
def reset_database() -> None:
    db.session.query(Cronologia).delete()
    db.session.query(Info).delete()
    User.query.filter_by(account_attivo=0).delete()
    db.session.query(Classi).delete()
    db.session.query(Squadra).delete()
    db_funcs.crea_classe("admin")
    db_funcs.crea_classe("Nessuna_squadra")
    db_funcs.crea_squadra(nome_squadra="admin", classe_name="admin")
    db_funcs.crea_squadra(nome_squadra="Nessuna_squadra", classe_name="Nessuna_squadra")

    mc_utils.clear_file(ERROR_FILE)

    db.session.commit()
```

##### processa_riga_classe:
Dato il nome e la squadra di un utente dal foglio excel, si resettano i campi, venendo creati se non esistenti 
Se nella riga non è presente la squadra, all'utente verrà temporaneamente assegnata `Nessuna_squadra`
La funzione ritorna il nominativo dello studente
``` python
def processa_riga_classe(numero_riga: int, riga: list[str], nome_classe: str) -> str:
    # la riga dovrebbe essere [nominativo,squadra]
    nominativo = mc_utils.capitalize_all(riga[0])
    utente = db_queries.user_da_nominativo(nominativo)
    if len(riga) == 2:
        squadra = riga[1]
        oggetto_squadra = db_queries.squadra_da_nome(squadra)
        if not oggetto_squadra:
            crea_squadra(
                nome_squadra=squadra, numero_componenti=1, classe_name=nome_classe
            )
        else:
            oggetto_squadra.numero_componenti += 1

    else:
        squadra = "Nessuna_squadra"
        error_str = f"{datetime.datetime.now()} | errore alla linea {numero_riga} del foglio {nome_classe} del edatabase : La cella della squadra per questo utente e' vuota.Gli verra' assegnata una squadra provvisoria chiamata \"Nessuna_squadra\"\n"

        mc_utils.append_to_file(ERROR_FILE, error_str)

    if utente:
        utente.nominativo = nominativo
        utente.squadra = squadra
        utente.punti = "0.0"
        utente.classe_id = db_funcs.classe_da_nome(nome_classe).id
        utente.squadra_id = db_funcs.squadra_da_nome(squadra).id

    else:
        auth_utils.crea_user(
            email=f"email_non_registrata_per_{mc_utils.insert_underscore_name(nominativo)}",
            nominativo=nominativo,
            squadra=squadra,
            password="",
            account_attivo=0,
            classe_name=nome_classe,
        )
    return nominativo
```
