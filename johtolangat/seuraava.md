# Seuraava tehtävä: P5 (Riksarkivetin koe-erä)

Päivitetty 23.12.2026. Tämä tiedosto kertoo aina yhden tehtävän. Tilaajan puolella tehtävä vaihdetaan, kun edellinen erä on arvioitu.

## Työkalut

Tehtävän voi tehdä gitillä (Vibe Code) tai GitHub-liittimellä (ajastettu Work-tehtävä). Jos käytössä on liitin, tee samat asiat sen toiminnoilla: listaa haarat, lue tiedosto annetusta haarasta, luo haara, tallenna tiedostot ja avaa PR. Tarvitset myös Riksarkivetin liittimen. Kansallisarkiston liitintä ei tarvita.

Jos et pysty luomaan haaraa tai avaamaan PR:ää, tai jos Riksarkivetin liitin puuttuu, lopeta ennen hakuja ja kerro, mikä toiminto puuttuu. Älä palauta kortteja vastauksessa.

## Tarkista ensin

Aja `git fetch origin` ja `git branch -r`. Katso jokaisesta haarasta, onko siinä kansio `vuosaari-p5/`:

    git ls-tree -r --name-only origin/<haara>

Jos kansio on jo jossakin haarassa, tehtävä on tehty tai kesken. Älä tee sitä uudelleen, vaan vastaa vain: ”P5 on jo tehty, odotan uutta tehtävää.”

## Asetukset

| Asetus | Arvo |
|---|---|
| TALLENNUSPAIKKA | kansio `vuosaari-p5/` |
| AGENTTI | `mistral` |
| TYÖPAKETTI | `P5` |

## Tee näin

1. Lue ohje kokonaan. Noudata sitä kaikessa, mitä tässä ei sanota toisin:

       git show origin/claude/project-thread-22poty:johtolangat/ohje-agenteille.md

2. Lue muiden haarojen `vuosaari-*/`-kansioista korttien nimet ja lokit. Älä tee korttia sivusta, jolla on jo kortti jossakin haarassa tai joka on ohjeen liitteessä A.
3. Tee uusi haara mainista. Älä muuta muita haaroja tai muiden kansioita.
4. Aja alla olevan taulukon haut Riksarkivetin liittimen tekstihaulla. Kokeile ensin nimeä yksin. Jos osumia on yli 50, rajaa vuosilla tai lisää paikannimi (`Helsing*`, `Sibbo*`, `Borgå*`, `Helsingfors*`, `Nyland*`).
5. Tee kortti vain, jos samassa asiakirjassa on henkilön nimi **ja** Suomeen viittaava paikka. Pelkkä kaima Ruotsissa hylätään. Tee enintään 5 korttia.
6. Käytä tunnisteena liittimen antamaa viitettä muodossa `RA-<viite>` ja linkkinä liittimen antamaa osoitetta sellaisenaan. Älä rakenna linkkiä itse. Merkitse `arkisto: Riksarkivet`.
7. Lainaa juttu sanatarkasti. Selitä vain se, mikä lukee lainauksessa. Jos et ymmärrä virkettä, kirjoita `sisältö epäselvä`.
8. Kirjaa lokiin jokainen haku: hakulauseke, osumien määrä, avatut asiakirjat ja hylkäysten syyt. Nollatulos on kelvollinen tulos: tee silloin vain loki.
9. Avaa yksi PR mainiin. Älä tee ZIP-pakettia. Laske kortit tiedostoista ja ilmoita sama määrä lokissa ja PR:ssä. Ilmoita myös kolme lupaavinta tunnistetta ja kesken jääneiden rivien numerot.

## Haut

| Nro | Henkilö | Kirjoitusasuja | Vuodet | Tuntomerkki |
|---|---|---|---|---|
| 1 | Märta Reijer | Reijer, Reyer, Räyer, Räijer | 1650–1680 | Rasböle, Helsingfors; aviomies Johan Greck |
| 2 | Johan Greck | Greck, Greek, Grek | 1640–1670 | Helsingfors |
| 3 | Gabriel Tafwast | Tafwast, Tawast | 1660–1690 | kvartermestari, Botby ja Rasböle, Helsinge |
| 4 | Adam Johan Bönck | Bönck, Bönk, Böneck | 1670–1690 | Norsiö, ratsutila 1683 |
| 5 | Otto Floor | Floor, Flor, Flohr | 1715–1740 | ratsumestari, Norsiö (Påsslars) |
| 6 | Carsten Backman | Backman, Bäckman | 1685–1745 | kappalainen, Helsinge; myös poika, luutnantti Björneborgin rykmentissä |
| 7 | Johan Stormbom | Stormbohm, Strombohm | 1730–1760 | rusthollari, Nordsiö |
| 8 | Johan Forsius | Forssius, Forsius | 1705–1748 | länsman; Tohilambi, Wichtis ja Nordsiö |

Jos kiintiö uhkaa loppua, tallenna valmiit kortit ja loki ja avaa PR niistä.
