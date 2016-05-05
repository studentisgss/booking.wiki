Le traduzioni vanno effettuate separatamente per ogni app, quindi i comandi devono essere dati all'interno della directory dell'app, ad esempio per le traduzioni di events i comandi vanno dati da *events/*.

## Aggiornamento di traduzioni o stringhe nuove in una lingua già inserita ##
1. Per estrarre il file .po contenente le stringhe da tradurre nella cartella dell'app dare il comando
`django-admin makemessages`
2. Nelle directory "locale" vengono così creati i file.
3. Aprire e tradurre le stringhe (aiutandosi magari con [poedit](https://poedit.net)).
4. Compilare i file modificati con
`django-admin compilemessages`
5. Ora le traduzioni sono attive.

Per ulteriori informazioni guardate la [guida di django](https://docs.djangoproject.com/es/1.9/topics/i18n/translation/#message-files)


## Inserire una nuova lingua ##
Se bisogna aggiungere una nuova lingua all'app si deve usare il comando

`django-admin makemessages -l *<codice della lingua>*`

Dove il *codice della lingua* è ad esempio *it* o *it-IT* per l'italiano.