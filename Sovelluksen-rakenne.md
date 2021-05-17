# Kivy-sovelluksen rakenne
Kivy-sovellus voidaan luoda puhtaasti Python-kielellä käyttämällä Kivy-modulien luokkia sekä niihin kuuluvia ominaisuuksia ja metodeja. Tällöin sovelluksen logiikka ja käyttöliittymään liittyvät asetukset määritellään samaan tiedostoon. Useimmissa tilanteissa on järkevää määritellä ulkonäköön jä käytettävyyteen liittyvät asiat erillisessä tiedostossa. Monet kehitysympäristöt määrittelevät käyttöliittymäkomponenttien ominaisuudet XML:n kaltaisissa tiedostoissa. Esimerkiksi Visual Studiossa käytetään XAML-tiedostoja (Extensible Markup Language) ja QT Designer käyttää XML-tiedostoja kuvaamaan käyttöliittymän komponenttien ominaisuuksia. Kivy-sovelluksessa käytetään omaa `kv`-tiedostotyyppiä. 

![kivy-sovelluksen tiedostot](https://github.com/Raision-seudun-koulutuskuntayhtyma/PainonhallintaKivy/blob/main/docs/pictures/Tiedostot.png)

Kuvassa sovellusta varten on luotu pääohjelma `main.py`, johon on sijoitettu `kivy`-kirjaston ja käyttöliittymässä tarvittavien komponenttien luokkien latauskomennot. Sovelluksen pääikkunaa varten on luotu luokka `WeightApp` joka perii Kivy:n `App`-luokan. Sen käyttöliittymään liittyvät asetukset on määritelty `weight.kv`-tiedostossa. Kivy-kieli edellyttää,  että luokan nimi päättyy sanaan `App` ja että `kv`-tiedoston nimi on luokan nimi ilman `App`-loppuliitettä.

Kivy-sovelluksen luominen voidaan toteuttaa ns. Top-down-menetelmällä. Ensin luodaan graafinen käyttöliittymä `kv`-tiedostoon ja vasta sen jälkeen luodaan sovelluksen vaatima logiikka. Käytännössä usein tehdään molempia samanaikaisesti, jolloin päästään heti tutkimaan käyttöliittymän toimivuutta. Tiedostojen oikean nimeämisen lisäksi on huolehdittava `python`-ohjelman luokkien ja niiden ominaisuuksien ja metodien oikeasta kytkemisestä `kv`-tiedoston kanssa.

## Pääohjelma
Tyypillisessä piensovelluksessa luodaan pääohjelma `main.py`, joka sisältää sovellusluokan ja asetteluluokan:
```python
# Kirjastojen lataukset
import kivy
kivy.require('2.0.0') # Edellytetään vähintään 2.0 versiota

# Komponettien alustukset (Kivyn luokkien käyttöönotto)
from kivy.app import App # Varsinaisen sovelluksen ikkuna
from kivy.uix.gridlayout import GridLayout # Asetteluruudukko

# Luodaan asettelu
class Glayout(GridLayout):
    pass

# Määritellään sovellus
class WeightApp(App):
    def build(self):
        return Glayout()
```
> :bulb: versionumeron määrittely ei ole pakollista, mutta `Visual Studio Code`:n `Kivy`-laajennus antaa virheilmoituksen, mikäli minimiversiota ei ole määritelty. Jos versionumero on käytössä, se on kirjoitettava myös `kv`-tiedoston ensimmäiseksi riviksi.

## Käyttöliittymätiedosto
Käyttöliittymän ulkonäkö ja muut ominaisuudet määritellään pääohjelman sovellusluokkaa vastaavaan tiedostoon `weight.kv`:

```kivy
#:kivy 2.0

# Asettelun määrittely: luokka Glayout main.py-tiedostossa
<Glayout>:
    id: bmi_calculator

    # Luokan kentät (ominaisuudet) luodaan käyttämällä käyttöliitymäelementtien tunnisteita (id)
    first_name_input_text: first_name

    Label:
        id: first_name_label
        text: 'Etunimi'

    TextInput:
        id: first_name
        padding: [20, 20, 20, 20]
        font_size: 24
        multiline: False
        hint_text: 'Syötä etunimesi'
```



```