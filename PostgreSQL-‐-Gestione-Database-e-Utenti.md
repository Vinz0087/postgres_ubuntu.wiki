

---

## PostgreSQL - Gestione Database e Utenti

### Visualizzazione delle Basi di Dati
Per visualizzare l'elenco delle basi di dati esistenti nel server PostgreSQL, puoi eseguire il comando `\l` nella shell interattiva di PostgreSQL:
```sql
postgres=# \l
```

Output:
```
    List of databases
 Name             | Owner                  | Encoding | Collate | Ctype  | Access privileges
------------------+------------------------+----------+---------+--------+---------------------------------------------
 gw_sx_conf_v1    | govway_conf_user_adm    | UTF8     | C.UTF-8 | C.UTF-8 | govway_conf_user_adm=CTc/govway_conf_user_adm+
                  |                        |          |         |        | govway_conf_user_rw=c/govway_conf_user_adm
 gw_sx_run_v1     | govway_run_user_adm     | UTF8     | C.UTF-8 | C.UTF-8 | govway_run_user_adm=CTc/govway_run_user_adm+
                  |                        |          |         |        | govway_run_user_rw=c/govway_run_user_adm
 ...
```

### Creazione di un Utente e un Database

1. **Creare un nuovo utente:**
   Per creare un utente in PostgreSQL:
   ```sql
   postgres=# create user camunda_user with encrypted password 'camunda_user00';
   CREATE ROLE
   ```

2. **Creare un nuovo database e assegnarne la proprietà all'utente creato:**
   ```sql
   postgres=# create database camunda owner camunda_user;
   CREATE DATABASE
   ```

3. **Assegnare i privilegi all'utente per il database:**
   ```sql
   postgres=# grant all privileges on database camunda to camunda_user;
   GRANT
   ```

### File di Configurazione `pg_hba.conf`

Il file `pg_hba.conf` in PostgreSQL gestisce l'autenticazione degli utenti, le regole di accesso e le connessioni consentite.

Percorso del file: `/postgresql/pg_data/pg_hba.conf`

Un esempio di configurazione:
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# Local Unix socket connections
local   all             all                                     trust

# IPv4 local connections
host    all             all             127.0.0.1/32            trust

# IPv6 local connections
host    all             all             ::1/128                 trust

# Allow replication connections from specific addresses
host    replication     all             10.206.228.96/28        trust
host    all             all             10.0.0.0/8              md5
```

### Comandi Utili
- **Ricaricare la configurazione di PostgreSQL** dopo aver modificato il file `pg_hba.conf`:
   ```sql
   SELECT pg_reload_conf();
   ```

- **Elencare i file nella directory di PostgreSQL (es. `pg_data`):**
   ```bash
   postgres@ip-10-206-228-106:~$ ls /postgresql/pg_data/
   ```

### Best Practice

- Usa l'autenticazione **md5** o **scram-sha-256** per garantire connessioni sicure con password crittografate.
- Modifica il file `pg_hba.conf` per permettere connessioni sicure solo da IP di fiducia e utilizza il metodo di autenticazione appropriato.
- Non dimenticare di ricaricare la configurazione di PostgreSQL dopo aver modificato i file di configurazione.

--- 

Puoi espandere questa wiki per includere ulteriori dettagli su backup, tuning delle prestazioni o altre configurazioni avanzate.