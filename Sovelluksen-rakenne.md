# Kivy-sovelluksen rakenne
Kivy-sovellus voidaan luoda puhtaasti Python-kielellä käyttämällä Kivy-modulien luokkia sekä niihin kuuluvia ominaisuuksia ja metodeja. Tällöin sovelluksen logiikka ja käyttöliittymään liittyvät asetukset määritellään samaan tiedostoon. Useimmissa tilanteissa on järkevää määritellä ulkonäköön ja käytettävyyteen liittyvät asiat erillisessä tiedostossa. Monet kehitysympäristöt määrittelevät käyttöliittymäkomponenttien ominaisuudet XML:n kaltaisissa tiedostoissa. Esimerkiksi Visual Studiossa käytetään XAML-tiedostoja (Extensible Application Markup Language) ja QT Designer käyttää QML-tiedostoja kuvaamaan käyttöliittymän komponenttien ominaisuuksia. Kivy-sovelluksessa käytetään omaa `kv`-tiedostotyyppiä. 

![kivy-sovelluksen tiedostot](https://github.com/Raision-seudun-koulutuskuntayhtyma/PainonhallintaKivy/blob/main/docs/pictures/Tiedostot.png)

Kuvassa sovellusta varten on luotu pääohjelma `main.py`, johon on sijoitettu `kivy`-kirjaston ja käyttöliittymässä tarvittavien komponenttien luokkien latauskomennot. Sovelluksen pääikkunaa varten on luotu luokka `WeightApp` joka perii Kivy:n `App`-luokan. Sen käyttöliittymään liittyvät asetukset on määritelty `weight.kv`-tiedostossa. Kivy-kieli edellyttää,  että luokan nimi päättyy sanaan `App` ja että `kv`-tiedoston nimi on luokan nimi ilman `App`-loppuliitettä.

Kivy-sovelluksen luominen voidaan toteuttaa ns. Top-down-menetelmällä. Ensin luodaan graafinen käyttöliittymä `kv`-tiedostoon ja vasta sen jälkeen luodaan sovelluksen vaatima logiikka. Käytännössä usein tehdään molempia samanaikaisesti, jolloin päästään heti tutkimaan käyttöliittymän toimivuutta. Tiedostojen oikean nimeämisen lisäksi on huolehdittava `python`-ohjelman luokkien sekä niiden ominaisuuksien ja metodien oikeasta kytkemisestä `kv`-tiedoston kanssa.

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
### Toistettavien elementtien määritteleminen
Erillinen käyttöliittymän määrittelytiedosto mahdollistaa omien elementtityyppien määrittelyn, jolloin asetuksia ei tarvitse toistaa:

```kivy
# Määritellään otsakkeille oma tyyli
<Big_Label@Label>:
    font_size: 24
    color: 'fcba03'
```
Esimerkkikoodissa on luotu elementtiluokka `Big_Label`, joka perii Kivy:n sisäärakennetun `Label`-luokan. Sen ominaisuudet on asetettu halutuiksi (isohko kirjasin ja keltainen väri). Elementtien luokat kirjoitetaan yleensä heti `kv`-tiedoston alkuun ennen varsinaista layout-määritystä `<Glayout>`. 

### Logiikan yhdistäminen käyttöliittymään
Pääohjelmaan `main.py` määritellään toimintoja, jotka käynnistetään käyttöliittymätiedostoon `weight.kv` määriteltyjen käynnistimien (event handler) avulla. Pääohjelmaan on kirjoitettu metodi `calculate_bmi()`, jolla lasketaan painoindeksi. Määrityksessä viitataan `kv`-tiedoston elementtien tekstiominaisuuksiin.
``` python
class Glayout(GridLayout):
    def calculate_bmi(self):
        person_weight = float(self.weight_text.text) # kv-tiedoston id weight_text
        person_height = float(self.height_text.text) / 100 # kv-tiedoston id height_text
        person_bmi = round(person_weight / person_height**2, 1)
        self.bmi_text.text = str(person_bmi) # kv-tiedoston id bmi_text
```
Metodia kutsutaan käyttöliittymätiedostosta seuraavalla tavalla:

```kivy
Button:
        id: bmi_button
        text: 'Laske BMI'

        # Kutsutaan luokan calculate_bmi()-metodia painiketta painamalla
        # Huomaa, että viittauksessa tarvitaan luokan Glayout id bmi_calculator
        on_press: bmi_calculator.calculate_bmi()
```
