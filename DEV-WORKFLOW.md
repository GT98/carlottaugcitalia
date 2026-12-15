# Come lavorare sul sito (dev e produzione)

Il sito è statico: i file pubblicati stanno in `docs/`.

- **Produzione**: GitHub Pages pubblica il branch `main` (cartella `docs/`) su carlottaugcitalia.com.
  Il dominio è collegato ad automazioni ManyChat: ogni push su `main` va online subito.
- **Dev / anteprima**: il branch `develop` viene pubblicato in un ambiente separato per vedere le modifiche prima di portarle in produzione.

## Regole

1. Lavora su `develop` (o su un branch di feature che parte da `develop`). **Mai commit o push diretti su `main`.**
2. Prima di cominciare: `git checkout develop && git pull`.
3. Fai push di `develop` e controlla l'anteprima.
4. Quando l'anteprima va bene, apri una Pull Request da `develop` a `main`. Il merge pubblica in produzione.
5. Non cambiare percorsi e parametri delle pagine usate dalle automazioni (es. `/corso/?src=adv&videoID=1`).

## Pagina /corso fuori dal dominio vero

Su qualsiasi host diverso da carlottaugcitalia.com (localhost, anteprime) il Meta Pixel è spento e il form non invia lead al portale. Parametri utili e prove in locale: vedi [TEST-CORSO.md](TEST-CORSO.md).

## Anteprima: promemoria

- Il dominio dell'anteprima va aggiunto agli "Allowed domains" della libreria Bunny Stream, altrimenti il video resta nero.
- L'anteprima non deve essere indicizzata (`X-Robots-Tag: noindex` sul server).
