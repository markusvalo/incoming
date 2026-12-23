# Seuraava tehtävä: P4b (P4:n avaamattomat sivut)

Päivitetty 23.12.2026. Tämä tiedosto kertoo aina yhden tehtävän. Tilaajan puolella tehtävä vaihdetaan, kun edellinen erä on arvioitu.

## Työkalut

Tehtävän voi tehdä gitillä (Vibe Code) tai GitHub-liittimellä (ajastettu Work-tehtävä). Jos käytössä on liitin, tee samat asiat sen toiminnoilla: listaa haarat, lue tiedosto annetusta haarasta, luo haara, tallenna tiedostot ja avaa PR. Tarvitset myös Kansallisarkiston liittimen (`tuomiokirjat_search`, `tuomiokirjat_get_page`).

Jos et pysty luomaan haaraa tai avaamaan PR:ää, tai jos Kansallisarkiston liitin puuttuu, lopeta ennen hakuja ja kerro, mikä toiminto puuttuu. Älä palauta kortteja vastauksessa.

## Tarkista ensin

Aja `git fetch origin` ja `git branch -r`. Katso jokaisesta haarasta, onko siinä kansio `vuosaari-p4b/`:

    git ls-tree -r --name-only origin/<haara>

Jos kansio on jo jossakin haarassa, tehtävä on tehty tai kesken. Älä tee sitä uudelleen, vaan vastaa vain: ”P4b on jo tehty, odotan uutta tehtävää.”

## Asetukset

| Asetus | Arvo |
|---|---|
| TALLENNUSPAIKKA | kansio `vuosaari-p4b/` |
| AGENTTI | `mistral` |
| TYÖPAKETTI | `P4b` |

## Tee näin

1. Lue ohje kokonaan. Noudata sitä kaikessa, mitä tässä ei sanota toisin:

       git show origin/claude/project-thread-22poty:johtolangat/ohje-agenteille.md

2. Lue muiden haarojen `vuosaari-*/`-kansioista korttien nimet ja lokit. Älä tee korttia sivusta, jolla on jo kortti jossakin haarassa tai joka on ohjeen liitteessä A.
3. Tee uusi haara mainista. Älä muuta muita haaroja tai muiden kansioita.
4. Älä aja paketin P4 hakuja uudelleen. Avaa alla olevan taulukon sivut järjestyksessä työkalulla `tuomiokirjat_get_page` ja käytä sarakkeen `page_id` arvoa sellaisenaan. Lue aina myös jatkosivut, kunnes juttu loppuu.
5. Päätä jokaisesta rivistä: kortti tai hylkäys. Sarake *Mitä etsiä* on hakutuloksen katkelmasta tehty vihje, ei tieto. Tarkista se sivulta.
6. Jos osuma on hakemistosivu, etsi varsinainen pöytäkirja ohjeen luvun 4 mukaan. Tee haku vastapuolen nimellä, älä vain samalla nimellä.
7. Lainaa jokainen juttu alusta tuomioon. Selitä vain se, mikä lukee lainauksessa: kuka vaatii, kuka vastaa ja kuka vain edustaa toista. Jos et ymmärrä virkettä, kirjoita `sisältö epäselvä`.
8. Kirjaa lokiin jokainen taulukon rivi numerolla: kortti, hylätty (syy) tai kesken.
9. Avaa yksi PR mainiin. Älä tee ZIP-pakettia. Ilmoita korttien määrä, kolme lupaavinta tunnistetta ja kesken jääneiden rivien numerot.

## Sivut

Kaikki sivut ovat Kansallisarkiston tuomiokirjoja. Yksikään ei ole liitteessä A.

| Nro | Vuosi ja sivu | page_id | fileId | Mitä etsiä |
|---|---|---|---|---|
| 1 | 1729 s. 75 (Helsinki) | `QohQIZcBCao99UPKr0tJ` | 5937824455 | Hindrich Forsius ja Johan Forsius (Nordsiö), saatava tai perintö lehtori Brumeruksen jälkeen |
| 2 | 1730 s. 43–44 (Helsinki) | `-4MnIZcBCao99UPKupbx` | 6282918431 | sama perintöasia, Henric Forsius; jatkosivu `XIMnIZcBCao99UPKvZdm` |
| 3 | 1732 s. 197–199 (Helsinki) | `6XjDIJcBCao99UPKAZFV` | 5930333120 | sama asia, kahdeksan tynnyriä ruista; jatkosivut `8njDIJcBCao99UPKCJJH` ja `O3jDIJcBCao99UPKA5KC` |
| 4 | 1725 s. 31–33 (Helsinki) | `u33nIJcBCao99UPKle68` | 5930278990 | ratsumestari Floor ja rusthollin lunastus, mikä rustholli?; jatkosivut `xn3nIJcBCao99UPKlu4H` ja `x33nIJcBCao99UPKlu4O` |
| 5 | 1722–1723 s. 319–320 | `gZDBIZcBCao99UPKIMGi` | 6402191343 | Forsius ja Backman; P4 hylkäsi huonon tekstin vuoksi, mutta hakemistosivu tai naapurisivu voi selittää jutun |
| 6 | 1724 s. 26 | `l33mIJcBCao99UPKQ735` | 6401691650 | Johan Forsius, Tohilembi, Vichtis: sama henkilö vai kaima? |
| 7 | 1726 s. 24 | `sJoBIpcBCao99UPKKoBg` | 6809980256 | hakemistosivu: Otto Floorin ja Johan Forsiuksen sovinto; etsi pöytäkirja |
| 8 | 1727 s. 215 | `5Y60IZcBCao99UPKoN4T` | 6401639572 | rusthollari Forsius ja rakuuna, saatava |
| 9 | 1730 s. 204 | `W5HGIZcBCao99UPK7KSM` | 6810034242 | Forsius ja palvelijattaren pesti |
| 10 | 1730 s. 255 | `O5HGIZcBCao99UPK66S_` | 6810034395 | Forsius valitaan kihlakunnan edustajaksi |
| 11 | 1731–1740 s. 438 | `uJn8IZcBCao99UPK_d79` | 6042597545 | Nordsiön rustholli, Carsten Backman ja lanko Johan Forsius, kiinnitys tai huudatus |
| 12 | 1738 s. 796–798 | `0ZTYIZcBCao99UPK32Xf` | 6401986384 | Armfeldt ja Forsius, varsa ja yhteinen saari; jatkosivut `y5TYIZcBCao99UPK2WTR` ja `s5TYIZcBCao99UPK8mi8` |
| 13 | 1739 s. 726–727 | `EnrNIJcBCao99UPK_i6j` | 6810261001 | Forsius ja kauppias, velka; jatkosivu `ZHrNIJcBCao99UPK8yyP` |
| 14 | 1748 s. 296–297 | `nYU8IZcBCao99UPKxlAC` | 6402130770 | Johan Forsiuksen perilliset ja hevosvelka; jatkosivu `MoU8IZcBCao99UPKw1BQ` |
| 15 | 1753 s. 121 | `tY6xIZcBCao99UPKg2nR` | 6809976574 | Henrick Forsius, Mårten Sigfridsson ja Hans Henricksson, Nord- |
| 16 | 1755 s. 139 (Helsinki) | `4XjCIJcBCao99UPKkYGf` | 5930407034 | todistaja on palvellut rusthollari Forsiuksella |
| 17 | 1760–1776 s. 144 | `HodOIZcBCao99UPKU_E2` | 6042092526 | Henric Carsten Forsiuksen lasten holhous |
| 18 | 1696 s. 56 | `gYD2IJcBCao99UPKBgCZ` | 6809819028 | kappalainen Backman ja paloviina |
| 19 | 1701 s. 213 | `142oIZcBCao99UPK-CKI` | 6401572841 | hakemistosivu: Gabriel Backman ja Erich Hendersson; pöytäkirja voi olla jo liitteessä A |
| 20 | 1706 s. 320 | `-ZPTIZcBCao99UPKBoCi` | 6809856603 | hakemistosivu: kappalainen Backmanin paloapu; etsi pöytäkirja |

Jos kiintiö uhkaa loppua, tallenna valmiit kortit ja loki ja avaa PR niistä.
