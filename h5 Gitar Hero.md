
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

Huomio: Gitin "snapshot"-ajattelutapa selittää hyvin, miksi Gitissä voi turvallisesti kokeilla erilaisia muutoksia ja palata myöhemmin aiempiin versioihin.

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

## a)

Loin GitHubiin uuden repositorion nimeltä sunshine. Repositorion kuvauksessa käytettiin myös sanaa sunshine. Repositorion luomisen yhteydessä lisäsin automaattisesti README.md-tiedoston sekä GPL-3.0-lisenssin.

<img width="794" height="670" alt="image" src="https://github.com/user-attachments/assets/a74a9bc4-6add-4b1c-b257-1006aaa20baa" />


## b)

Kloonasin GitHub-repositorion etäpalvelimelle komennolla git clone. Tämän jälkeen muokkasin README.md-tiedostoa, tallensin muutoksen commitilla ja lähetin sen GitHubiin komennolla git push. Lopuksi tarkistin selaimella, että muutos näkyi GitHubissa.

<img width="1032" height="356" alt="image" src="https://github.com/user-attachments/assets/035cc392-ce27-4f8a-b085-33092d0be0e0" />

<img width="1036" height="664" alt="image" src="https://github.com/user-attachments/assets/5612f7ed-0156-4038-8aeb-62dfa7d6d3c7" />

Muokkasin README:md

<img width="924" height="130" alt="image" src="https://github.com/user-attachments/assets/6af6e6d6-f7cf-42ab-9cc3-b697f4e2cf52" />


Muutokset näkyvät repossa:
<img width="1092" height="294" alt="image" src="https://github.com/user-attachments/assets/072de4ed-5474-4f94-a581-b5f832e2f1f8" />


## c)

Tein README.md-tiedostoon tarkoituksella virheellisen muutoksen ilman commitia. Tarkastelin muutosta komennolla git diff, jonka jälkeen poistin muutokset komennolla git reset --hard. Komento git reset --hard palautti tiedostot viimeisimmän commitin mukaiseen tilaan.

`git diff`
`git reset --hard`
`git status`

<img width="930" height="512" alt="image" src="https://github.com/user-attachments/assets/8429d9da-d880-4309-91e4-56f2e18ca338" />



## d)

Tarkastelin versionhallinnan historiaa komennolla `git log --oneline`. Lokissa näkyivät repositorion alkuperäinen commit sekä itse tekemäni README.md-tiedoston muutos. Tarkastelin commitin sisältöä komennolla `git diff`. Lisäksi tarkistin Gitin käyttäjätiedot komennoilla `git config user.name` ja `git config user.email`.

<img width="1144" height="412" alt="image" src="https://github.com/user-attachments/assets/976f47b2-0fbe-4c82-ba08-2dc50d02929d" />

326db0b on commitin lyhyt tunniste.
Lisätty teksti README tiedostoon on commit-viesti, joka kertoo mitä muutosta tehtiin.
44d03f5 Initial commit on repositorion ensimmäinen commit, joka syntyi repositorion luomisen yhteydessä.

Käyttäjänimi ja sp ok: 

<img width="924" height="126" alt="image" src="https://github.com/user-attachments/assets/6c30f06e-9004-4025-a303-fdc104ccbacd" />

## e) 

Loin uuden Ansible-projektin hakemistoon githarjoitus ja otin sen Git-versionhallintaan. Projektissa oli inventory-tiedosto sekä playbook (site.yml), joka loi tiedoston /tmp/githarjoitus.txt. Ajoin playbookin Ansiblella, muokkasin sen sisältöä, tarkastelin muutosta komennolla git diff ja tallensin muutoksen uudeksi commitiksi.

`git init`
`ansible-playbook -i inventory site.yml`
`git diff`
`git add .`
`git commit -m "Paivitetty playbook"`
`git log --oneline`

<img width="1162" height="572" alt="image" src="https://github.com/user-attachments/assets/143d34e8-a91f-488a-b5d6-42335e8d1a2e" />

<img width="1022" height="556" alt="image" src="https://github.com/user-attachments/assets/3aae0ae8-51ac-4e48-9f69-4260891c2f21" />

<img width="1038" height="306" alt="image" src="https://github.com/user-attachments/assets/9dc272d6-03a3-437a-b4f4-c486da928286" />


Lähteet: 

https://git-scm.com/book/en/v2 
https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F


  
