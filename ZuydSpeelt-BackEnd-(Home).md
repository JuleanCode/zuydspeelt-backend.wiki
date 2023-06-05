# ZuydSpeelt-BackEnd (Home)
Het doel van deze GitHub Wiki is dat alle documentatie centraal is opgeslagen met betrekking tot de **back-end** van ZuydSpeelt. 

## Aanmaken nieuwe GitHub Wiki pagina
Het aanmaken van een nieuwe pagina binnen de GitHub Wiki vereist niet veel stappen, maar dienen wél toegelicht te worden.<br />
Hoe pagina's binnen de GitHub Wiki worden aangemaakt, zal hieronder worden toegelicht:

<picture>
  <img alt="GitHub Wiki (Home Pagina)" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/4c772e4b-5247-4e1f-b2c5-6632662d5928" 
  width=500 heigth=600>
</picture>

Bovenstaande afbeelding geeft de ‘_Home_’ pagina weer van de GitHub Wiki. Om een nieuwe pagina aan te maken binnen deze Wiki,
moet rechts bovenaan de pagina (bij de rode cirkel) op ‘_New page_’ worden geklikt om een nieuwe pagina aan te maken.

Verder is op dit tabblad te zien welke pagina’s al reeds zijn aangemaakt. Deze zijn terug te vinden in het menu aan de rechterzijde van de pagina. Daarnaast kan een zogeheten ‘_sidebar_’ worden aangemaakt om overzicht te creëren en te navigeren binnen de documentatie.

<picture>
  <img alt="Create New Page" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/1d6c95f3-6e94-48c1-bfcd-f48be2ebf841" 
  width=500 heigth=600>
</picture>

Bovenstaande afbeelding geeft het scherm weer van een nieuwe pagina binnen de GitHub Wiki. Binnen dit scherm kan tekst worden geplaatst m.b.t. de  documentatie, maar kunnen ook ondersteunende bronnen en/of afbeeldingen worden toegevoegd. Als de benodigde informatie over een onderwerp is toegevoegd, dan kan op de knop ‘_Save page_’ worden geklikt om de informatie op te slaan. Wanneer dit is gedaan, dan is een nieuwe pagina aangemaakt.

## Toelichtende Tekst GitHub Wiki
Met behulp van een toelichtende tekst (inclusief afbeelding) worden de configuraties beschreven van een pagina binnen de GitHub Wiki. 

### Bewerken pagina('s)
<picture>
  <img alt="Adding/Editing Page" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/8f841fab-4a08-4630-8aa3-626dee64d4d1" 
  width=500 heigth=600>
</picture>

Bovenstaande afbeelding geeft weer hoe de pagina is ingericht met behulp van de functionaliteiten die in GitHub Wiki zit ingebouwd. In de afbeelding zijn per functionaliteit nummers toegevoegd die hieronder verder worden toegelicht:
* **Nummer 1 (Title):** In dit vak moet de titel worden opgegeven van de pagina.
* **Nummer 2 (Preview):** Geeft een voorbeeld weer van de pagina zonder steeds op ‘_Save page_’ te hoeven drukken om de pagina weer te geven.
* **Nummer 3 (Headers):** Met deze drie knoppen kunnen headers worden toegevoegd aan de pagina om overzicht te creëren tussen verschillende hoofdstukken/paragrafen.
* **Nummer 4 (Edit Mode):** Het is mogelijk om verschillende formats te gebruiken voor de Wiki. Voor het opstellen van deze Wiki is gebruik gemaakt van ‘_Markdown_’.
* **Nummer 5 (Header Symbol):** Gebruik een symbool om een stuk tekst toe te voegen in de vorm van een header. ‘_#_’ is voor de eerste header, ‘_##_’ is voor de tweede header en ‘_###_’ is voor de derde header.
* **Nummer 6 (Bolding Symbol):** Gebruik een symbool om een stuk tekst dikgedrukt te maken. Dit kan worden gedaan door ‘_**_’ voor en achter de tekst te plaatsen.

### Toevoegen afbeelding(en)
<picture>
  <img alt="Toevoegen Afbeelding GitHub Wiki" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/3bc12546-9c9c-4e1d-9832-3ab0d58cec2e" 
  width=500 heigth=600>
</picture>

Bovenstaande afbeelding geeft weer op welke manier een afbeelding kan worden toegevoegd aan een pagina binnen de GitHub Wiki. De benodigde stappen worden hieronder kort toegelicht:
* **Nummer 1 (Picture Bracket)**: Hierin wordt de omhelzing van de afbeelding weergegeven. Dit moet als eerste worden geplaatst om de Wiki te laten dat het om een afbeelding gaat. Indien deze functie niet aanwezig is, is het niet mogelijk om een afbeelding te plaatsen. 
* **Nummer 2 (Picture Code):** De daadwerkelijke code om de afbeelding te plaatsen. De ‘_alt_’ tekst wordt weergegeven als de afbeelding niet kan worden geladen of wegens een andere reden. Hierdoor (lezen van de tekst) weet de gebruiker toch nog waarover de afbeelding gaat. De volgende stap is de ‘_src_’ functie. Dit is het ophalen van de bron in de vorm van een URL van de afbeelding. De afbeelding wordt dan weergegeven zoals die in de URL staat afgebeeld. Als laatste zijn de ‘_width_’, ‘_height_’ en ‘_align_’ functies. De eerste en tweede functies zorgen voor het aanpassen van de vormgeving van de afbeelding. Met de ‘_width_’ functie kan de breedte van een afbeelding worden aangepast door het aantal pixels te wijzigen. Hetzelfde is van toepassing voor de ‘_heigth_’ alleen wordt dan de lengte aangepast van de pixels. De ‘_align_’ functie wijzigt de plaats waar de afbeelding staat op de pagina. In de huidige situatie is gekozen voor ‘_center_’, maar de opties ‘_left_’ en ‘_right_’ zijn ook mogelijk.

### Configuratie sidebar
<picture>
  <img alt="Configuratie Sidebar" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/e4c5c55a-5604-4ed8-aca1-aff1999f5135" 
  width=500 heigth=600>
</picture>

Bovenstaande afbeelding geeft de configuratie weer die benodigd is om naast het (aanwezige) reguliere menu binnen de GitHub Wiki óók een ‘_sidebar_’ te configureren. Door het implementeren van de ‘_sidebar_’ is het mogelijk om overzichtelijk door de pagina’s te navigeren. Het configureren van de ‘_sidebar_’ is eenvoudig en vereist weinig stappen om te realiseren:

* **Stap 1 (# Menu):** Toevoegen van een naam voor de ‘_sidebar_’. Dit wordt gedaan in de vorm van een header.
* **Stap 2 (- [Home][Home]):** Het maken van een verwijzing naar een andere pagina binnen de GitHub Wiki is de volgende stap. Hiervoor moet eerst een ‘_-_‘ worden geplaatst zodat de ‘_Markdown_’ format weet dat het om een lijst gaat. Indien een ‘_tab_’ voor de ‘_-_‘ is geplaatst dan worden (meerdere) pagina’s als onderdeel gezien van een andere pagina en daaronder geplaatst. Vervolgens kan een naam worden ingevoerd die herkenbaar is bij de GitHub Wiki pagina. Het hoeft niet dezelfde benaming te zijn zoals bovenstaande afbeelding. Echter is dit wél aan te raden aangezien deze wordt weergegeven in de ‘sidebar’. Als laatste moet de verwijzing naar de URL worden toegevoegd zodat naar juiste pagina wordt verwezen.
* **Stap 3 (Verwijzing URL):** De URL van een GitHub Wiki pagina toevoegen aan een (herkenbare) naamgeving. 







