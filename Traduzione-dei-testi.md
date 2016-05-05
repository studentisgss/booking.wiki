### Aggiornamento di traduzioni ###
Per aggiornare la traduzione di stringhe già tradotte o per tradurre nuove stringhe in app in cui sono già presenti altre stringhe tradotte dare il comando

`make makemessages`

Nelle directory "<app>/locale" vengono così creati i file.

Aprire e tradurre le stringhe (aiutandosi magari con [poedit](https://poedit.net)).

Compilare i file modificati con

`make compilemessages`

Ora le traduzioni sono attive.

Per ulteriori informazioni guardate la [guida di django](https://docs.djangoproject.com/es/1.9/topics/i18n/translation/#message-files)


## Inserire una nuova lingua ##
Se bisogna aggiungere una nuova lingua al progetto si deve usare il comando o tradurre stringhe di un'app dove non ne sono presenti altre già tradotte:

`make CODE=<codice della lingua> newlanguage`

Dove il *codice della lingua* è ad esempio *it* o *it-IT* per l'italiano.