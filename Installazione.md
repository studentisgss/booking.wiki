### Recupare il codice sorgente

`git clone git@github.com:studentisgss/booking.git`

Successivamente, spostarsi da terminale nella cartella del progetto.

### Installare le dipendenze

Pacchetti deb per python e pip:

`sudo apt-get install python3 python3-pip`

Ultima versione di Django (noi usiamo la 1.8.*) tramite pip:

`pip3 install django`

### Inizializzare il database

Eseguire:

`python3 manage.py makemigrations`

`python3 manage.py migrate`

Create utente amministratore:

`python3 manage.py createsuperuser`

### Avviare il server di sviluppo

`python3 manage.py runserver`

Il server sarà accessibile al link http://127.0.0.1:8000/

Per l'accesso come amministratore il link è http://127.0.0.1:8000/admin