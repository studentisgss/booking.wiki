Usiamo Python versione 3.

Utilizziamo lo stile [PEP 8](https://www.python.org/dev/peps/pep-0008/) per le indentazioni, gli spazi eccetera.

I messaggi dei commit devono essere in imperativo, al presente, in inglese. Completano la frase "If applied, this commit will... [commit message]". [Questa pagina](http://chris.beams.io/posts/git-commit/) offre dei buoni consigli.

Nomi di cartelle, file, variabili, classi, metodi devono essere in inglese.

I commenti possono essere sia in inglese che italiano, ma l'inglese è preferibile.

Per adesso teniamo in inglese tutte le stringhe hard-coded nei modelli. Cioè, la versione "leggibile" dei permessi e dei campi dei modelli.

Nella documentazione è preferibile non fare riferimento a cose/posti specifici della Galileiana. In questo modo, se in futuro la cosa/luogo riferita dovesse cambiare (ad esempio, il collegio) non ci saranno inconsistenze. Inoltre, in questo modo il software è comprensibile e utilizzabile anche da chi non conosce la Galileiana.

Per usare i caratteri accentati `àèìòù...` in un file Python bisogna inserire `# -*- coding: utf-8 -*-` all'inizio del file. Non usare l'apostrofo `a' e' i'...` al posto del giusto accento.

La branch ```master``` contiene il codice correntemente sul server. La branch ```development``` contiene il codice corretto più aggiornato.