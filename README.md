# BMC

Reis Engeland
<hr>

versie 1.7 communicatie met firebase van google


> [!IMPORTANT]  
> Crucial information necessary for users to succeed.
# 🎩 Blackpool Magic Convention 2027

**Versie 1.7** · 18–21 februari 2027 · Winter Gardens, Blackpool

Met deze Nederlandstalige webapp bereid je je reis naar Blackpool voor, stel je een persoonlijk programma samen en houd je bij welke stands je nog wilt bezoeken. De app telt af tot je vertrek op **17 februari** en ondersteunt de hele reis tot en met **22 februari 2027**.

## Aan de slag

Open `BMC_2027_v1.7.html` in een moderne browser met JavaScript en lokale opslag. De interface past zich aan het scherm van je telefoon, tablet of computer aan. Je kunt zonder Firebase-account beginnen.

| Onderdeel | Wat kun je ermee? |
| --- | --- |
| Mijn reis | Bekijk de busverbindingen, vluchten en treinritten tussen Amsterdam en Blackpool. De reistijden zijn lokaal en de treintijden voorlopig. |
| Kalender | Voeg per dag lezingen, shows, workshops en persoonlijke afspraken toe. De app waarschuwt als activiteiten elkaar overlappen. |
| Favorieten | Markeer activiteiten met een ster en bekijk je selectie voor alle dagen in chronologische volgorde. |
| BMC-updates | Bekijk zes aangekondigde artiesten en open de officiële artiestenpagina’s, het programma of het persoonlijke BMC-logboek. |
| Checklist | Vink acht voorbereidingen af, waaronder je ETA, paspoort, tickets en bagage. |
| Looplijst | Zoek stands, open beschikbare dealerwebsites en registreer je bezoeken. |
| Notities | Schrijf aantekeningen die de app tijdens het typen opslaat. |
| Apple-notities | Start de opdracht `BMC open`. Deze moet op je Apple-apparaat zijn ingesteld in de app Opdrachten. |
| Wensenlijst | Houd apart bij welke trucs, boeken of andere artikelen je wilt bekijken of kopen. |
| Instellingen | Kies de herinneringstijd voor je agenda en exporteer of herstel een back-up. |

> [!NOTE]
> De reisgegevens, artiesten en stands staan in het HTML-bestand. De app haalt wijzigingen niet automatisch op. **BMC-updates** geeft de stand van 11 december 2026 weer. Raadpleeg het [officiële programma](https://www.blackpoolmagicconvention.com/upcoming/) voor actuele tijden.

## Je programma naar je agenda exporteren

1. Kies in **Kalender** een dag van 17 tot en met 22 februari.
2. Vul de naam, het soort activiteit en de begin- en eindtijd in **Britse tijd** in. Voeg eventueel de zaal toe en kies **Toevoegen**.
3. Kies **ICS** bij één activiteit of exporteer de hele dag. Via **Favorieten** kun je ook alle geselecteerde activiteiten in één keer exporteren.
4. Importeer `blackpool.ics` in je agenda-app.

De standaardherinnering is 15 minuten vooraf. Onder **Instellingen** kun je kiezen uit 5, 10, 15, 30 of 60 minuten. Je agenda-app bepaalt of de herinnering bij het importeren wordt overgenomen.

## Een ronde langs de stands plannen

De looplijst bevat **210 standvermeldingen** in de Empress Ballroom, Pavilion / Horseshoe, Balcony en Balcony Rooms. Zoek op naam, zaal of standnummer en sorteer op een van die velden of op bezoekstatus.

- Vink **Te bezoeken** aan om een stand te plannen. De rij wordt geel.
- Kies bij **Toon** de optie **Nog te bezoeken** om alleen geplande stands te zien die je nog niet hebt bezocht.
- Vink **Bezocht** aan zodra je klaar bent. De rij wordt groen en verdwijnt uit het filter **Nog te bezoeken**.

Boven de lijst zie je hoeveel vermeldingen aan je zoekopdracht en filter voldoen. De aantallen *nog te bezoeken* en *bezocht* gelden voor de hele lijst.

## Opslag en back-ups

De app bewaart je gegevens automatisch in de lokale browseropslag (`localStorage`). Gebruik op hetzelfde apparaat steeds dezelfde browser en hetzelfde webadres om je lokale gegevens terug te vinden.

> [!IMPORTANT]
> Kies **Instellingen → Back-up exporteren** voordat je browsergegevens wist. Bewaar `blackpool-backup.json` op een veilige plek. Bij **Back-up terugzetten** vervangt de app na bevestiging je huidige gegevens. Als synchronisatie actief is, kunnen die wijzigingen ook op andere apparaten terechtkomen.

## Synchroniseren met Firebase (optioneel)

Voor synchronisatie heb je een Firebase-project nodig met Cloud Firestore, een bestaand e-mail/wachtwoordaccount in Firebase Authentication en toegangsregels die elke gebruiker alleen toegang geven tot het eigen document `users/{uid}/apps/bmc2027`.

1. Open het Firebase-paneel onder de titel.
2. Plak het object `firebaseConfig` uit de Firebase Console en kies **Verbinden**.
3. Log op elk apparaat in met hetzelfde account binnen hetzelfde project.

Als er nog geen BMC-document bestaat, kopieert de app je lokale gegevens naar Firestore. Bestaat het document al, dan krijgen de cloudgegevens bij de eerste koppeling voorrang. Via **Oude lokale kopie exporteren** kun je de eerdere gegevens van dat apparaat downloaden als `bmc-voor-firebase.json`.

Na de koppeling bewaart de app offline wijzigingen in een lokale wachtrij. Het Firebase-paneel toont of er nog wijzigingen wachten. Controleer vóór het wisselen van apparaat of de status **gesynchroniseerd** is.


## Versiegeschiedenis

### v1.8 - BMC updates losgekoppeld van html (30 december 2026)
  - Mogelijk om updates te importeren
  - bijhouden of update gelezen is


### v1.7 – Firebase-synchronisatie (29 december 2026)

- Je kunt je gegevens via Firebase synchroniseren tussen apparaten.
- Na het koppelen bewaart de app offline wijzigingen lokaal in een wachtrij tot de verbinding terug is.
- Als er bij de eerste koppeling al gegevens in de cloud staan, krijgen die voorrang. Je kunt de oude lokale kopie apart exporteren.

### v1.6 – Vereenvoudigde looplijst en instellingen

- De kolom **Area** is uit de looplijst verwijderd. De zaal en het standnummer blijven zichtbaar en bestaande vinkjes blijven behouden.
- De oude links naar Apple-opdrachten zijn uit **Instellingen** verwijderd.

### v1.5 – Dealerwebsites en Apple-notities

- De looplijst bevat nu links naar dealerwebsites uit een bijgewerkt CSV-bestand. Bestaande vinkjes blijven behouden.
- De knop **Apple-notities** start de Apple-opdracht `BMC open`.

### v1.4 – Bediening op de iPad

- Bij sorteren op **Te bezoeken** of **Bezocht** staan aangevinkte dealers standaard bovenaan.
- Grotere aanraakvlakken maken de looplijst makkelijker te bedienen op de iPad.

### v1.3 – Looplijst voor dealers

- De nieuwe looplijst bevat 210 standvermeldingen die je kunt doorzoeken en sorteren.
- Je kunt per stand aanvinken of je die wilt bezoeken of al hebt bezocht. De app bewaart de vinkjes lokaal.

### v1.2 – Apple-opdrachten per notitie

- Elke Apple-notitie kan een eigen lokale Apple-opdracht gebruiken. Bestaande gegevens blijven behouden.
- Het versienummer staat rechtsboven in de app.

### v1.1 – Meerdere Apple-notities en back-ups

- Je kunt meerdere Apple-notities koppelen. De app neemt de bestaande notitielink automatisch over.
- Je kunt een back-up van je gegevens maken en terugzetten.
- De app heeft pictogrammen voor de browser en het Apple-beginscherm gekregen.

### v1.0 – Eerste versie

- De eerste versie bevat een reisoverzicht, een persoonlijke kalender, favorieten, een checklist, notities en links.
- Je kunt activiteiten als ICS-bestand exporteren naar je agenda.
