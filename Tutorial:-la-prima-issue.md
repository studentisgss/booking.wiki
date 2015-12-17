1. Scaricare il repository

    git clone git@github.com:studentisgss/booking.git

oppure

    git clone https://github.com/studentisgss/booking.git

2. Entrare nella cartella del progetto

    cd booking

3. Creare una [_branch_](https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches) (scegliere un nome adeguatamente corto)

    git checkout -b [nome_branch]

Se la branch esisteva già, la si può selezionare con 

    git checkout [nome_branch]

L'elenco delle branch esistenti lo si vede con

    git branch

4. Lavorare alla issue (cioè, modificare i file)

5. Creare un commit contenente le modifiche

    git add percorso/dei/file/creati.txt
    git commit -am "[titolo del commit]"

È buona cosa fare tanti commit: uno per ogni "unità" di lavoro svolta. Fare riferimento alle [norme di progetto](https://github.com/studentisgss/booking/wiki/Norme-di-progetto) per sapere quali convenzioni devono essere usate.

6. Controllare lo stato del repository

    gitg --all

7. Caricare la branch sul repository

    git push --set-upstream origin [nome_branch]

8. Ritornare sulla branch `master`

    git checkout master

9. Aprire l'[elenco delle branch su Github](https://github.com/studentisgss/booking/branches)

10. Aprire una [_pull request_](https://help.github.com/articles/creating-a-pull-request/) relativa all nuova branch per far vedere agli altri cosa è stato fatto


Molto probabilmente sarà necessario apportare delle modifiche al lavoro svolto:

11. Selezionare la branch

    git checkout [nome_branch]

12. Scaricare le modifiche che altri potrebbero aver fatto

    git pull

13. Il resto è simile a quanto descritto sopra:
    - Fare le modifiche
    - Creare i relativi commit `git commit ...`
    - Controllare lo stato del repository `gitg --all`
    - Caricare le modifiche sul repository  `git push`
    - Tornare sulla branch `master`: `git checkout master`
