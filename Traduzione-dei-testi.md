### Aggiornamento di traduzioni o stringhe nuove in una lingua già inserita ###
Per estrarre il file .po contenente le stringhe da tradurre nella cartella del progetto dare il comando

`django-admin makemessages`

Nelle cartelle "locale" vengono così creati i file.

Aprire e tradurre le stringhe (aiutandosi magari con [poedit](https://poedit.net)).

Compilare i file modificati con

`django-admin compilemessages`

Ora le traduzioni sono attive.

Per ulteriori informazioni guardate la [guida di django](https://docs.djangoproject.com/es/1.9/topics/i18n/translation/#message-files)





## Inserire una nuova lingua ##
Se bisogna aggiungere una nuova lingua al progetto si deve usare il comando

`django-admin makemessages -l <codice della lingua>`

Dove il *codice della lingua* è ad esempio *it* o *it-IT* per l'italiano.