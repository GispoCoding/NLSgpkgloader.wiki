## Requests-kirjaston asentaminen

Lisäosa hyödyntää Pythonin requests-kirjastoa, jota käytetään aineiston lataamiseen MML:n Atom-syötteestä. Kirjaston asentaminen onnistuu Windows-ympäristössä seuraavasti:

1. Avaa QGIS:n mukana asennettava OSGeo4W Shell (pikakuvake löytyy yleensä käynnistä-valikosta)
2. Kirjoita komennotÖ
```
py3_env
pip install requests
```
3. Kun asennus on valmis, sulje OSGeo4W Shell

Jos asennuksen aikana tulee virheviesti käyttöoikeuksiin liittyen, tee vaiheet uudelleen, mutta avaa OSGeo4W Shell järjestelmänvalvojan oikeuksilla. Tämä onnistuu esim. klikkaamalla pikakuvaketta hiiren oikealla painikkeella ja valitsemalla Suorita järjestelmänvalvojana.

## Lisäosan asentaminen

1. Lataa lisäosa tietokoneellesi zip-tiedostona GitHubista [tästä linkistä.](https://github.com/GispoCoding/NLSgpkgloader/archive/master.zip)
2. Käynnistä QGIS 3 ja avaa valikosta Lisäosat - Hallitse ja asenna lisäosia
3. Valitse välilehti Asenna ZIP-tiedostosta, valitse valitsemasi zip-tiedosto ja paina asenna lisäosa

Lisäosa on tämän jälkeen käytettävissä ja löytyy Lisäosat-valikon alta. Lue tarkemmat käyttöohjeet Käyttöohjeet-sivulta.