# Kivy
Kivy on graafisten käyttöliittymien toteutukseen tarkoitettu kirjasto. Sen avulla voidaan luoda käyttöliittymiä eri laite- ja käyttöjärjestelmäalustoille.

## Kirjaston asentaminen
Kirjaston asennusohjeet löytyvät  [Kivy.org:n internetsivustosta](https://kivy.org/doc/stable/gettingstarted/installation.html). Tiivistettynä asennus suoritetaan seuraavasti.

1. Luodaan repositorio ja otetaan se käyttöön Visual Studio Code -editorissa.
2. Varmistetaan, että asennusohjelmisto on ajan tasalla: `python -m pip install --upgrade pip setuptools virtualenv`
3. Luodaan virtuaaliympäristö `python -m venv venv` ja aktivoidaan se `venv\scripts\`-hakemistosta löytyvän `Activate.ps1`-skriptin avulla terminaalissa. 
4. Varmistetaan, että käytössä on `venv`-ympäristön Python-tulkki. Jos tätä ei tehdä, saadaan Kivy-kirjaston puuttumisesta kertova virheilmoitus. Oikean Python-tulkin valinta on Visual Studio Coden alareunan sinisessä työkalu- ja ilmoituspalkissa.
5. Asennetaan kirjasto `python -m pip install kivy[base] kivy_examples`.

> :warning: Pip pitää vielä päivittää itse virtuaaliympäristöön. Päivityspyyntö ja tarvittava komento näkyvät terminaali-ikkunassa.

> :bulb: Virtuaaliympäristön aktivoinnin voi tehdä avaamalla `Activate.ps1`-skriptin hiiren 2-painikeella `Open in integrated terminal`-valinnalla. Tämän jälkeen ollaan oikeassa hakemistossa. Skripti ajetaan "unix-tyylisesti" komennolla `.\Activate.ps1`. Tämän skriptin suorittaminen vaatii oikeuden suorittaa PowerShell skriptejä. Jos oikeus puuttuu se annetaan `Windows PowerShell (Admin)`-ikkunassa kirjoittamlla komento `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`
