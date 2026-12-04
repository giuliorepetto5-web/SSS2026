# Strumenti di Sviluppo Software 2026 - CICD

## Lez 02 - Git branch & collaboration

Per svolgere l'esercitazione su git:

1. Ho eseguito il First Commit sul main branch contenente il README;
2. Ho creato il branch "branch_test" e ho modificato il README;
3. Ho eseguito una push dei branch creati;
4. Ho fatto modificare il README del main branch da un collega;
5. Ho eseguito una pull per recuperare le modifiche introdotte in 4;
6. Ho eseguito il merging dei due branch risolvendo il conflitto sulle modifiche al README.

## Lez 05 - Docker CLI & Dockerfile

Per svolgere l'esercitazione su Docker:

1. Ho creato la cartella in cui mettere i file (Dockerfile e index.html);
2. Ho creato i file Dockerfile e index.html;
3. Ho eseguito un commit;
4. (PLUS) Ho reso la pagina dinamica tramite uno script e rifatto commit;
5. Ho fatto il merge con il main e eseguito il push.

## Lez 06 - WebApi

Per svolgere l'esercitazione Docker/WebApp inizialmente ho creato ua cartella in cui clonare la repository dell'app da GitHub, poi ho creato i Dockerfile per backend (per il quale ho creato e attivato il venv) e frontend.
In questa repository ho inserito i Dockerfile modificati aggiungendo la clonazione dell'app al loro interno.

## Lez 08 - Microservizi & Docker Compose

Per svolgere l'esercitazione su Docker Compose:

1. Ho creato le tre cartelle per backend, frontend e reverse proxy;
2. Ho creato i Dockerfile per il backend, il frontend e il reverse proxy con nginx;
3. Ho creato le immagini corrispondenti ai Dockerfile tramite i comandi:  

    ```
    docker build -t sb_backend ./backend

    docker build -t sb_frontend ./frontend

    docker build -t sb_reverse-proxy ./proxy
    ```
4. Infine ho creato il file .yaml che crea lo stack di container con il comando (eseguito nella cartella lez08):

    ```
    docker compose up
    ```

Una volta eseguiti i comandi si possono vedere backend e frontend ai link:
- http://localhost:8080 (frontend)
- http://localhost:8080/api/docs (backend)

## Lez 09 - Jenkins

Per svolgere l'esercitazione su Jenkins:

1. Ho installato Jenkins seguendo le istruzioni del link fornito;
2. Ho creato jenkins/Jenkinsfile in cui ho definito la pipeline per la build del backend e del frontend dell'esercitazione su Dockercompose
3. Al link http://localhost:8080 ho creato una pipeline di tipo _script from SCM_ a cui ho linkato la mia stessa repository https://github.com/giuliorepetto5-web/SSS2026;
4. Compilando la pipeline e osservando il console output ho verificato che tutto funzionasse correttamente.

## Lez 10 - Keycloak

Per svolgere l'esercitazione su Keycloak:

1. Ho copiato i Dockerfile per backend, frontend e reverse proxy dell'esercitazione su Docker Compose, modificando BE e FE in modo che clonassero il branch develop della repo di SomeBankingApp tramite il comando `git clone -b develop https://github.com/mmenapace/SomeBankingApp.git`;
2. Ho copiato la cartella keycloak dalla repository, assieme al file banking-reaml.json e ho creato il file .env contenente la password per il mio admin tramite il template fornito:
    ```
    KEYCLOAK_ADMIN_USER=<user>
    KEYCLOAK_ADMIN_PASSWORD=<password>
    ```
3. Ho creato docker-compose.yaml, molto simile a quello dell'esercitazioe su docker compose ma con l'aggiunta del servizio keycloak, la modifica della porta del reverse proxy da 8080 a 4200 per rispettare le specifiche di banking-reaml.json, e l'utilizzo di build anzichè image per backend, frontend e proxy;
4. Ho lanciato il comando `docker compose up --build` e sono andato al link http://localhost:8080/admin in cui ho inserito username e password specificati in .env;
5. Una volta loggato da admin ho aggiunto nel reaml banking un utente, impostando per esso anche una password, e tramite queste nuove credenziali mi sono loggato al servizio trammite il link http://localhost:4200.