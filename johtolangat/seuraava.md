# Seuraava tehtävä: P6 (paikannimet ja naapurit)

Päivitetty 23.12.2026. Tämä tiedosto kertoo aina yhden tehtävän. Tilaajan puolella tehtävä vaihdetaan, kun edellinen erä on arvioitu.

## Työkalut

Tehtävän voi tehdä gitillä (Vibe Code) tai GitHub-liittimellä (ajastettu Work-tehtävä). Jos käytössä on liitin, tee samat asiat sen toiminnoilla: listaa haarat, lue tiedosto annetusta haarasta, luo haara, tallenna tiedostot ja avaa PR. Tarvitset myös Kansallisarkiston liittimen (`tuomiokirjat_search`, `tuomiokirjat_get_page`).

Jos et pysty luomaan haaraa tai avaamaan PR:ää, tai jos Kansallisarkiston liitin puuttuu, lopeta ennen hakuja ja kerro, mikä toiminto puuttuu. Älä palauta kortteja vastauksessa.

## Tarkista ensin

Aja `git fetch origin` ja `git branch -r`. Katso jokaisesta haarasta, onko siinä kansio `vuosaari-p6/`:

    git ls-tree -r --name-only origin/<haara>

Jos kansio on jo jossakin haarassa, tehtävä on tehty tai kesken. Älä tee sitä uudelleen, vaan vastaa vain: ”P6 on jo tehty, odotan uutta tehtävää.”

## Asetukset

| Asetus | Arvo |
|---|---|
| TALLENNUSPAIKKA | kansio `vuosaari-p6/` |
| AGENTTI | `mistral` |
| TYÖPAKETTI | `P6` |

## Tee näin

1. Lue ohje kokonaan. Noudata sitä kaikessa, mitä tässä ei sanota toisin:

       git show origin/claude/project-thread-22poty:johtolangat/ohje-agenteille.md

2. Lue muiden haarojen `vuosaari-*/`-kansioista korttien nimet ja lokit. Älä tee korttia sivusta, jolla on jo kortti jossakin haarassa tai joka on ohjeen liitteessä A.
3. Tee uusi haara mainista. Älä muuta muita haaroja tai muiden kansioita.
4. Älä aja paketin P6 hakuja: ne on ajettu valmiiksi. Avaa alla olevan taulukon sivut järjestyksessä työkalulla `tuomiokirjat_get_page` ja käytä sarakkeen `page_id` arvoa sellaisenaan. Lue aina myös jatkosivut, kunnes juttu loppuu.
5. Päätä jokaisesta rivistä: kortti tai hylkäys. Sarake *Mitä etsiä* on hakutuloksen katkelmasta tehty vihje, ei tieto. Tarkista se sivulta.
6. Jos osuma on hakemistosivu, etsi varsinainen pöytäkirja ohjeen luvun 4 mukaan. Tee haku vastapuolen nimellä, älä vain samalla nimellä.
7. Lainaa jokainen juttu alusta tuomioon. Selitä vain se, mikä lukee lainauksessa: kuka vaatii, kuka vastaa ja kuka vain edustaa toista. Jos et ymmärrä virkettä, kirjoita `sisältö epäselvä`. Talonnimi (esim. Utbyggas, Borgis, Skata) ei ole ammatti. Rahayksikkö kirjoitetaan niin kuin se on tekstissä (`Dr kmt` = kuparitaaleri, `Dr smt` = hopeataaleri).
8. Kirjaa lokiin jokainen taulukon rivi numerolla: kortti, hylätty (syy) tai kesken.
9. Avaa yksi PR mainiin. Älä tee ZIP-pakettia. Laske kortit tiedostoista ja ilmoita sama määrä lokissa ja PR:ssä. Ilmoita myös kolme lupaavinta tunnistetta ja kesken jääneiden rivien numerot.

## Sivut

Kaikki sivut ovat Kansallisarkiston tuomiokirjoja. Yksikään ei ole liitteessä A. Merkintä (Raasepori) tarkoittaa Raaseporin tuomiokuntaa, muut ovat Porvoon tuomiokunnasta. Jos sivu ei koske Nordsjötä, sen naapureita tai Johan Forsiusta, hylkää se ja kirjaa syy.

| Nro | Vuosi ja sivu | page_id | fileId | Mitä etsiä |
|---|---|---|---|---|
| 1 | 1704 s. 159 | `942qIZcBCao99UPKwWWJ` | 6809853815 | todistajaluettelo: Ericholt Markusson ”Varsiö skata” ja ratsumies Christer Jacobsson ”Norsiö”; lue myös edellinen sivu `oo2qIZcBCao99UPKv2U7`, josta juttu alkaa |
| 2 | 1708 s. 399–400 (Raasepori) | `tIU_IZcBCao99UPKh7tr` | 6726194767 | Johan Hindersson Forsius, Tohilambi (Vihti); jatkosivu `FYU_IZcBCao99UPKfLrm`. Onko sama henkilö kuin myöhempi Nordsjön rusthollari? |
| 3 | 1709 s. 11 (Raasepori) | `A5n4IZcBCao99UPKkjT-` | 6504993430 | sama juttu vuotta myöhemmin |
| 4 | 1709 s. 216–217 (Raasepori) | `5Jn4IZcBCao99UPKkjMt` | 6504993853 | Johan Hindersson, Tohilambi, ja luutnantti: väkivalta tai panttaus; jatkosivu `HZn4IZcBCao99UPKmjV7` |
| 5 | 1712 s. 382 (Raasepori) | `EX7pIJcBCao99UPKhjbL` | 6726219445 | ratsumestari Munck ja Tohilambin hevoset; mainitaanko Forsius? |
| 6 | 1724 s. 16–17 (Raasepori) | `U4yhIZcBCao99UPK3hBp` | 6505056894 | Forsius, Tohilambi: metsä- ja rajariita Sälkisin kanssa; jatkosivut `XoyhIZcBCao99UPK2A8N` ja `kIyhIZcBCao99UPK5hGl`. Kirjaa Forsiuksen titteli |
| 7 | 1725 s. 907 (Raasepori) | `4IhfIZcBCao99UPKrbsI` | 6505148109 | Tohilambin rusthollari on nyt Niels Larsson; milloin Forsius luopui tilasta? |
| 8 | 1707 s. 163 | `opLOIZcBCao99UPKSsaY` | 6809884231 | Johan Hindrichson, Tohilambi, haastaa Michel Mårtenssonin |
| 9 | 1636–1643 s. 93 | `046vIZcBCao99UPK7CsZ` | 6810415670 | Erich Mårtensson ”Norbiöön” ja nuotta; onko kylä Nordsjö? |
| 10 | 1636–1643 s. 243 | `946vIZcBCao99UPK7SsC` | 6810416567 | Kaldwijken, Erich Staffansson; onko paikka Kallvik? |
| 11 | 1722–1723 s. 388 | `YJDBIZcBCao99UPKGcAR` | 6402191436 | ”kallwyk” ja kuljetus; onko paikka Kallvik? |
| 12 | 1727 s. 139 | `2Y60IZcBCao99UPKn968` | 6401639626 | Botbyn nuottakunnat ja Herttoniemen kartanon kalavesi |
| 13 | 1748 s. 292 | `aIU8IZcBCao99UPKxFCw` | 6402130782 | Borgiksen rusthollin (Mellungsby) perinnönjako; lue jatkosivut |
| 14 | 1750 s. 71 | `YnvWIJcBCao99UPKu3ey` | 6809914804 | talvitie Botbyn ja Herttoniemen kautta Helsingistä Porvooseen |
| 15 | 1760 s. 259–260 | `S46xIZcBCao99UPKrXCD` | 6810021960 | sakkoluettelo: Stormbohm (Nordsiö) ja Mellungsbyn rusthollarit, mistä teosta?; jatkosivu `yI6xIZcBCao99UPKqm8u` |
| 16 | 1678–1683 s. 420 | `SZLMIZcBCao99UPKPnYb` | 7708192104 | Botbyn ratsutilan sukulunastus ja majuri Patkull; tausta Nordsjön naapuritilasta |

Jos kiintiö uhkaa loppua, tallenna valmiit kortit ja loki ja avaa PR niistä.
