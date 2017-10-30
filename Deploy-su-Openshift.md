## Warning

Dal 30 settembre 2017 Openshift v2 **NON** è più operativo quindi questa guida non è più in uso.

***

Prepara una applicazione `Python3.3` su Openshift (chiamiamola `demo` per ora).

Aggiungi Openshift al repository

    git add remote openshift ssh://xxx@demo-yyy.rhcloud.com/~/git/demo.git/

Modifica la variabile d'ambiente `OPENSHIFT_PYTHON_WSGI_APPLICATION` per l'applicazione `demo`

    rhc env set OPENSHIFT_PYTHON_WSGI_APPLICATION="booking/wsgi_openshift.py" -a demo

Deploy del codice su Openshift

    git push openshift -f  # il -f è opzionale

Durante il deploy verranno automaticamente utilizzati gli script in `.openshift/action_hooks`