# Seuraava tehtävä: P4 (henkilöt 1685–1760)

Päivitetty 23.12.2026. Tämä tiedosto kertoo aina yhden tehtävän. Tilaajan puolella tehtävä vaihdetaan, kun edellinen erä on arvioitu.

## Työkalut

Tehtävän voi tehdä gitillä (Vibe Code) tai GitHub-liittimellä (ajastettu Work-tehtävä). Jos käytössä on liitin, tee samat asiat sen toiminnoilla: listaa haarat, lue tiedosto annetusta haarasta, luo haara, tallenna tiedostot ja avaa PR. Tarvitset myös Kansallisarkiston liittimen (`tuomiokirjat_search`, `tuomiokirjat_get_page`).

Jos et pysty luomaan haaraa tai avaamaan PR:ää, tai jos Kansallisarkiston liitin puuttuu, lopeta ennen hakuja ja kerro, mikä toiminto puuttuu. Älä palauta kortteja vastauksessa.

## Tarkista ensin

Aja `git fetch origin` ja `git branch -r`. Katso jokaisesta haarasta, onko siinä kansio `vuosaari-p4/`:

    git ls-tree -r --name-only origin/<haara>

Jos kansio on jo jossakin haarassa, tehtävä on tehty tai kesken. Älä tee sitä uudelleen, vaan vastaa vain: ”P4 on jo tehty, odotan uutta tehtävää.”

## Asetukset

| Asetus | Arvo |
|---|---|
| TALLENNUSPAIKKA | kansio `vuosaari-p4/` |
| AGENTTI | `mistral` |
| TYÖPAKETTI | `P4` |

## Tee näin

1. Lue ohje kokonaan. Noudata sitä kaikessa, mitä tässä ei sanota toisin:

       git show origin/claude/project-thread-22poty:johtolangat/ohje-agenteille.md

2. Lue muiden haarojen `vuosaari-*/`-kansioista korttien nimet ja lokit. Älä tee korttia sivusta, jolla on jo kortti jossakin haarassa tai joka on ohjeen liitteessä A.
3. Tee uusi haara mainista. Älä muuta muita haaroja tai muiden kansioita.
4. Aja paketin P4 haut ja tee kortit ja loki. Enintään 20 korttia. Jos osumia on enemmän, tee varmimmat ja kirjaa lokiin, mihin jäit.
5. Lainaa jokainen juttu alusta tuomioon. Selitä vain se, mikä lukee lainauksessa. Jos et ymmärrä virkettä, kirjoita `sisältö epäselvä`.
6. Jos osuma on hakemistosivu tai sakkoluettelo, etsi ensin varsinainen pöytäkirja.
7. Avaa yksi PR mainiin. Älä tee ZIP-pakettia. Ilmoita korttien määrä, kolme lupaavinta tunnistetta ja se, mikä jäi kesken.

Jos kiintiö uhkaa loppua, tallenna valmiit kortit ja loki ja avaa PR niistä.
