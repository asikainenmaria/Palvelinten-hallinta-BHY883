
## x) 
Git on versionhallintajärjestelmä, joka tallentaa projektin tilan "tilannekuvina" (snapshots), ei pelkästään tiedostojen välisinä muutoksina.
Jokainen commit tallentaa kuvan projektin senhetkisestä tilasta.

Gitissä tiedosto voi olla kolmessa tilassa:
Modified = tiedostoa on muutettu, mutta sitä ei ole vielä valmisteltu commitiin.
Staged = muutokset on valittu seuraavaan commitiin.
Committed = muutokset on tallennettu Gitin tietokantaan.
Git-projekti koostuu kolmesta osasta:
Working Tree (työhakemisto)
Staging Area (välivarasto)
Git Directory (.git-hakemisto)

Lähteet: 1.3 Getting Started - What is Git? https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

- Gitin "snapshot"-ajattelutapa selittää hyvin, miksi Gitissä voi turvallisesti kokeilla erilaisia muutoksia ja palata myöhemmin aiempiin versioihin.

## git add --all

Lisää kaikki muutokset staging areaan:

-uudet tiedostot
-muokatut tiedostot
-poistetut tiedostot

## &&

Komentojen välinen operaattori

## git commit

Tallentaa staging areassa olevat muutokset paikalliseen Git-tietokantaan.
Commit luo uuden tilannekuvan projektista.

## ;

Puolipiste erottaa kaksi komentoa.

## git pull

Hakee etäpalvelimelta (esim. GitHubista) uusimmat muutokset ja yhdistää ne paikalliseen haaraan.

## git push

Lähettää paikalliset commitit etärepositorioon.




  
