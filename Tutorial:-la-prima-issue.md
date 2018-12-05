## Creazione branch
- Scaricare il repository
```
git clone git@github.com:studentisgss/booking.git
```
oppure
```
git clone https://github.com/studentisgss/booking.git
```
- Entrare nella cartella del progetto
```
cd booking
```
- Aprire la issue su GitHub e _assegnarla_ a sé stessi, per evitare che due sviluppatori lavorino alla stessa issue inutilmente.
- Creare una [_branch_](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) (scegliere un nome adeguatamente corto). Per creare una nuova branch spostarsi prima su ```development```.
```
git checkout -b [nome_branch]
```
Se la branch esisteva già, la si può selezionare con 
```
git checkout [nome_branch]
```
L'elenco delle branch esistenti lo si vede con
```
git branch
```
- Lavorare alla issue (cioè, modificare i file)
- Creare un commit contenente le modifiche
```
git add percorso/dei/file/creati.txt
git commit -am "[titolo del commit]"
```
È buona cosa fare tanti commit: uno per ogni "unità" di lavoro svolta. Fare riferimento alle [norme di progetto](https://github.com/studentisgss/booking/wiki/Norme-di-progetto) per sapere quali convenzioni devono essere usate.

- Controllare lo stato del repository
```
gitg --all
```
- Eseguire i test automatici, per controllare di non avere introdotto errori
```
make linter
make test
```
oppure ```python3 manage.py test```.

Se necessario, fare delle modifiche e creare un nuovo commit. Poi rieseguite i test, ovviamente.
- Caricare la branch sul repository
```
git push --set-upstream origin [nome_branch]
```
- Ritornare sulla branch `development`
```
git checkout development
```
- Aprire l'[elenco delle branch su Github](https://github.com/studentisgss/booking/branches)
- Aprire una [_pull request_](https://help.github.com/articles/creating-a-pull-request/) relativa all nuova branch per far vedere agli altri cosa è stato fatto

## Modifiche
Molto probabilmente sarà necessario apportare delle modifiche al lavoro svolto:

- Selezionare la branch
```
git checkout [nome_branch]
```
- Scaricare le modifiche che altri potrebbero aver fatto
```
git pull
```
- Il resto è simile a quanto descritto sopra:
    - Fare le modifiche
    - Creare i relativi commit `git commit ...`
    - Controllare lo stato del repository `gitg --all`
    - Eseguire i test
    - Caricare le modifiche sul repository  `git push`
    - Tornare sulla branch `master`: `git checkout master`

---

[![https://github.com/louim/in-case-of-fire](https://raw.githubusercontent.com/louim/in-case-of-fire/master/in_case_of_fire.png)](https://github.com/louim/in-case-of-fire)