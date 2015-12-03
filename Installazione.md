### Recupare il codice sorgente

`git clone git@github.com:studentisgss/booking.git`

### Installare le dipendenze

Pacchetti deb per python e pip

`sudo apt-get install python3 python3-pip`

Ultima versione di Django (noi usiamo la 1.8.*) tramite pip:

`pip3 install django`

### Inizializzare il database

Spostarsi nella cartella del progetto ed eseguire:

`python3 manage.py makemigrations`

`python3 manage.py migrate`

Create utente amministratore:

`python3 manage.py createsuperuser`