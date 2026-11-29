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
    
0. Mi sono spostato su un branch separato dal main;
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
2. Ho copiato i Dockerfile dell'esercitazione 06 e creato quello per il reverse proxy con nginx;
3. Ho creato le immagini corrispondenti ai Dockerfile tramite i comandi:  

    ```docker
    docker build -t sb_backend ./backend

    docker build -t sb_frontend ./frontend

    docker build -t sb_reverse-proxy ./proxy
    ```
4. Infine ho creato il file .yaml che crea lo stack di container con il comando (eseguito nella cartella lez08):

    ```docker
    docker compose up
    ```

Nota: Per svolgere l'esercitazione ho lavorato in un ramo separato al main su cui poi ho attuato il merging