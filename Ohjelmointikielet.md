# Tulkit ja Kääntäjät
Ohjelmointikielet voidaan karkeasti jakaa kahteen pääryhmään: Tulkkeja käyttäviä ja Käännettäviin ohjelmistokieliin. Python ja JavaScript ovat tyypiesimerkkejä tulkkia käyttävistä ohjelmointikielista. Ohjelman ajamiseen tarvitaan käyttöjärjestelmään asennettava tulkki(interpretter), joka muuttaa ohjelmakoodia rivi-riviltä konekielisesi. Esim. Pythonia varten tarvitaan erillinen Python-Tulkki, jotta ohjelma toimii käyttäjän koneessa. JavaScript-tulkki tulee tietokoneeseen selaimen mukana. Peruskäyttjän kannalta ongelmaksi saattaa muodostua tulkin asennus. Esimerkiksi Python-kielenssä on useita eri versiota, jotka eivät ole aina kesneknään yhteensopivia.

Ongelman ratkaisemiseksi on kehitetty useita ohjelmakieliä, joissa kääntäjä ( comiler) muuttaa koko ohjelman suoraan konekieliseksi,jolloin käyttäjän pitää asentaa pelkästään sovellus. Kun sovellukselle rakennetaan vielä oma asennusohjelma, tavallisen käyttäjän on helppoa asentaa sovellus omalle koneelleen. Windows- ja Mac-alustoille tehdään yleensä graafinen asennusohjelma. Linux-alustalla taas suositellaan perinteistä komentoriviltä suoritettavaa asennusta.
Huonona puolena on se, että ohjelmat pitää kääntää erikseen eri käyttöjärjestelmille ja prosessorityypeille.

2000-luvun alussa yleistyi ajatus alustariippumattomuudesta. Ratkaisuksi kehitettiin virtuaalikoneet, kuten VMWare,VirtualBox tai HyperV.Niiden ongelmana taas on se,että virtuaalikoneessa (Guest,virtual machine,VM) on aina koko käyttöjärjestelmä, joka tuhlaa isäntäkoneen (Host) resursseja. Nykyaikaisin ratkaisu on ns. kontainerisaatio, jossa sovellus(application) ja kaikki sen riippuvuudet (dependencies), kuten tulkit pakataan yhdessä käyttöjärjestelmän ytimen kanssa kontiksi. (container). Tärkeimmät konttialustat ovat Docker ja Kubernetes.

## C#
C# on C-kielten perheeseen kuuluva käännettävä ohjelmakieli. se on rakennettu alunperin microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on olut luoda perus C-kieltä joustavampi, mutta C++ kieltä yksinkertaisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykuisin kielellä voi tehdä myös pelejä.

Kielellä voi luoda konsolisovelluksia (console application) ja graafisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvaälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF) 

c# on oliokieli (object oriented programming, OOP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). esim. voimme määritellä luokan ihmiselle ja määrittellä, että hänellä on ominaisuuksia, kuten:

* Ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantianted) olioissa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan myös määrittellä functioita, joita olio-ohjelmoinnissa kutsutaan methodeiksi(method). Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokkaan tai ylipäätänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmistokielissä muuttujien tietotyyppi on määriteltävä(type definition) ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

## Yksinkertaiset tietotyypit

| Englanti | Suomi | Käyttötarkoitus|
|---|---|---|
int | kokonaisluku 32bit,mukana etumerkki | numerot ilman desimaaliosaa, esim 5 ,
long | kokonaisluku 64bit, mukana etumerkki |
char | kirjain | yksittäinen merkki, esim. "k", huomaa kirjoiitusasun lainausmerkit
string | Merkkijono | useammasta kirjaimesta koostuva teksti esim "Mika" voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim 'mika "kyylä" vainio' suositeltavaa on kutenkin käyttää täysiä lainausmerkkejä "Mika's favorite language is Python"
bool | totuusarvo | boolean algebran totuusarvot true ( tosi ) tai false ( epätosi )
decimal | desimaaliluku | suuri numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku |  max 9 numeroa
double | kaksoistarkuuden liukuluku | max 17 numeroa

> :bulb:  Kokonaislukuja on useita. Jos haluaa pelkästään positiivisia lukuja voi lisätä tietotyyppin eteen u-kirjaimen (unsigned, etumerkistön) Tämän eteen voi vielä lisätä n-kirjaimen (native), jolla voidaan saada käyttöjärjestelmän maksimi.

Täydellinen dokumentaatio löytyy: [Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types](Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)