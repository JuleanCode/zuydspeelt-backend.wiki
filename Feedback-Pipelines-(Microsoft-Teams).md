## Aanmaken 'Incoming' Webhook in Microsoft Teams ##
Belangrijk is dat binnen de Teams omgeving ‘connectors’ toegevoegd kunnen worden, indien niet mogelijk moet een nieuwe omgeving worden aangemaakt binnen Microsoft Teams. Mag binnen de huidige omgeving wél ‘connectors´ toegevoegd worden, klik dan rechtsboven op de drie stippen. Onderstaande afbeelding geeft een drop-down menu weer nadat op de drie (paarse) stippen is gedrukt. Klik vervolgens op Connectors om naar het volgende venster te gaan.

<picture>
  <img alt="Menu in Microsoft Teams" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/9c1f69e7-f0d1-4191-8738-5170e0ea45f1" 
  width=250 heigth=300>
</picture>

Nadat in de voorgaande stap op Connectors is gedrukt, verschijnt het scherm zoals is weergegeven in onderstaande afbeelding met daarin de keuze om verschillende webhooks te configureren. Kies voor de optie Binnenkomende (Incoming) Webhook en klik vervolgens op Configureren. Indien de benodigde webhook niet in de lijst is terug te binden, voer de naam dan in de zoekbalk in en klik vervolgens op Configureren/Toevoegen.

<picture>
  <img alt="Overzicht 'Connectors'" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/d2b30671-b83f-4520-afa0-7c2964d68648" 
  width=250 heigth=300>
</picture>

Als eenmaal op de vereiste webhook is gedrukt in de voorgaande stap, verschijnt het scherm zoals is weergegeven in onderstaande afbeelding met daarin een verplicht veld om de ‘Incoming Webhook’ een gewenste naam te geven en de optie om een afbeelding toe te voegen. Wanneer de configuratie is voltooid klik dan op Maken.

<picture>
  <img alt="Configuratiescherm" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/92fb4506-c973-4fd5-bf85-5cfe21d56378" 
  width=250 heigth=300>
</picture>

Wanneer voorgaande stap is afgerond en de webhook is aangemaakt, verschijnt het scherm zoals is weergegeven in onderstaande afbeelding met daarin een URL die gekopieerd moet worden. De URL is namelijk nodig in de volgende stap. Mocht de URL niet worden gekopieerd, dan kan deze achteraf altijd worden gevonden bij de configureerde webhooks.

<picture>
  <img alt="Webhook URL" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/c16e9e62-31c3-4f44-9822-db9fc89369fc" 
  width=250 heigth=300>
</picture>

De laatste stap is de gekopieerde URL uit de vorige stap toevoegen als secret binnen de betreffende GitHub repository. Ga daarvoor naar Settings en klik binnen het nieuwe scherm op Secrets and Variables en vervolgens op Actions. In het ‘Actions secrets and variables’ scherm staat een overzicht van alle huidige geconfigureerde ‘secrets’, daarnaast is het ook mogelijk om nieuwe te configureren. Klik hiervoor op New repository secret. Wanneer hierop geklikt is, verschijnt het scherm zoals is weergegeven in onderstaande afbeelding. Echter moeten de velden nog worden ingevuld. De naam van de ‘secret’ moet altijd MS_TEAMS_WEBHOOK_URL zijn! De ‘secret’ zelf is de URL die eerder is gekopieerd. Wanneer de configuratie is voltooid klik dan op Add secret.

<picture>
  <img alt="Secret GitHub Repository" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/50f6a5d4-d8bc-48f1-a93b-290245862207" 
  width=250 heigth=300>
</picture>

## Toevoegen Code GitHub Actions Workflow ##
Van te voren is duidelijk dat voor ieder stuk code dat kan worden toegevoegd als ‘step’ binnen een GitHub Actions Workflow dezelfde structuur wordt gehanteerd. Met behulp van onderstaande tabel wordt gekeken naar de (algemene) terugkerende code en of deze toepasbaar is voor iedere soort notificatie. Indien afwijkende code aanwezig is, dan wordt deze toegelicht bij de weergegeven afbeelding van de code.

| Code         | Toelichting |
|--------------|-------------|
| name         | Optionele naam voor de ‘step’ in de workflow. |
| uses         | Geeft aan welke ‘GitHub-Action’ moet worden gebruikt. In dit geval wordt de Teams Incoming Webhook uit de repository ‘mikesprague/teams-incoming-webhook-action’ geraadpleegd. |
| with         | Hierin worden de (input)parameters opgegeven voor de betreffende ‘step’. |
| github-token | Een automatisch gegeneerd token die verstrekt wordt door GitHub. Door het ‘github-token’ toe te voegen, wordt toegang gegeven tot de resources en informatie van de GitHub repository. |
| webhook-url  | Op   deze plek moet de URL van de ‘Incoming’ Webhook worden geplaatst. Dat   hoef niet specifiek de URL te zijn, maar dat wordt in de vorm van een secret   gedaan zoals eerder is aangemaakt in de repository. Door ${{   secrets.MS_TEAMS_WEBHOOK_URL }} toe te voegen aan de variabele weet GitHub   welke URL opgehaald moet worden. |

Onderstaande afbeelding geeft de code weer om een bericht te sturen naar Microsoft Teams. Naast de toelichting van de algemene code beschrijft onderstaande tabel de aanvullende informatie die is vereist om de code te realiseren in een GitHub Actions Workflow.

| Code          | Toelichting |
|---------------|-------------|
| title         | Dit is de titel van de melding die wordt weergegeven in Microsoft Teams. |
| message       | De inhoud van het bericht die wordt weergegeven in Microsoft Teams. |

<picture>
  <img alt="Notification (Code)" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/e80a888b-7144-46f8-960a-7e4af444db39" 
  width=350 heigth=400>
</picture>

Onderstaande afbeelding geeft de code weer om een status update te sturen naar Microsoft Teams. Naast de toelichting van de algemene code beschrijft onderstaande tabel de aanvullende informatie die is vereist om de code te realiseren in een GitHub Actions Workflow.

| Code          | Toelichting |
|---------------|-------------|
| deploy-card   | Deze parameter is ingesteld op ‘true’. Hiermee wordt de melding in Microsoft Teams voorzien van extra informatie, zoals betrokken branches, commits, etc. |
| title         | Dit is de titel van de melding die wordt weergegeven in Microsoft Teams. |
| color         | Deze parameter specificeert de kleur van de melding. In dit geval is de kleur ingesteld op ‘info’, wat aangeeft dat het om een informatieve melding gaat. |

<picture>
  <img alt="Status Notification (Code)" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/540e8d25-53e6-4d1a-9fe6-d4cd1e26adf6" 
  width=350 heigth=400>
</picture>

Onderstaande afbeelding geeft de code weer van een bericht naar Microsoft Teams dat een workflow is ‘gecanceld’. Naast de toelichting van de algemene code beschrijft onderstaande tabel de aanvullende informatie die is vereist om de code te realiseren in een GitHub Actions Workflow.

| Code          | Toelichting |
|---------------|-------------|
| if            | Dit is een voorwaardelijke uitdrukking die bepaalt of deze ‘step’ wordt uitgevoerd. In dit geval wordt de functie cancelled() gebruikt als voorwaarde. Deze functie controleert of de workflow is geannuleerd voordat deze stap wordt bereikt. Als de workflow geannuleerd is, zal de stap worden uitgevoerd. |
| deploy-card   | Deze parameter is ingesteld op ‘true’. Hiermee wordt de melding in Microsoft Teams voorzien van extra informatie, zoals betrokken branches, commits, etc. |
| title         | Dit is de titel van de melding die wordt weergegeven in Microsoft Teams. |
| color         | Deze parameter specificeert de kleur van de melding. In dit geval is de kleur ingesteld op ‘warning’, wat aangeeft dat het om een waarschuwingsmelding gaat. |

<picture>
  <img alt="Cancelled Notification" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/70dd85a7-5345-4af7-a110-3d37dd68fea3" 
  width=350 heigth=400>
</picture>

Onderstaande afbeelding geeft de code weer van een bericht naar Microsoft Teams dat een workflow is ‘gefaald’. Naast de toelichting van de algemene code beschrijft onderstaande tabel de aanvullende informatie die is vereist om de code te realiseren in een GitHub Actions Workflow.

| Code          | Toelichting |
|---------------|-------------|
| if            | Dit is een voorwaardelijke uitdrukking die bepaalt of deze ‘step’ wordt uitgevoerd. In dit geval wordt de functie failure() gebruikt als voorwaarde. Deze functie controleert of de vorige stap in de workflow is mislukt voordat deze stap wordt bereikt. Als de vorige stap is mislukt, zal deze stap worden uitgevoerd. |
| deploy-card   | Deze parameter is ingesteld op ‘true’. Hiermee wordt de melding in Microsoft Teams voorzien van extra informatie, zoals betrokken branches, commits, etc. |
| title         | Dit is de titel van de melding die wordt weergegeven in Microsoft Teams. |
| color         | Deze parameter specificeert de kleur van de melding. In dit geval is de kleur ingesteld op ‘failure’, wat aangeeft dat het om een gefaalde workflow gaat. |

<picture>
  <img alt="Failed Notification" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/cfd0b5f9-04c0-447d-bbeb-8d455e090fcb" 
  width=350 heigth=400>
</picture>

Onderstaande afbeelding geeft de code weer van een bericht naar Microsoft Teams dat een workflow is ‘geslaagd’. Naast de toelichting van de algemene code beschrijft onderstaande tabel de aanvullende informatie die is vereist om de code te realiseren in een GitHub Actions Workflow.

| Code          | Toelichting |
|---------------|-------------|
| if            | Dit is een voorwaardelijke uitdrukking die bepaalt of deze ‘step’ wordt uitgevoerd. In dit geval wordt de functie success() gebruikt als voorwaarde. Deze functie controleert of de vorige stap in de workflow succesvol is uitgevoerd voordat deze stap wordt bereikt. Als de vorige stap succesvol is, zal deze stap worden uitgevoerd. |
| deploy-card   | Deze parameter is ingesteld op ‘true’. Hiermee wordt de melding in Microsoft Teams voorzien van extra informatie, zoals betrokken branches, commits, etc. |
| title         | Dit is de titel van de melding die wordt weergegeven in Microsoft Teams. |
| color         | Deze parameter specificeert de kleur van de melding. In dit geval is de kleur ingesteld op ‘success’, wat aangeeft dat het om een geslaagde workflow gaat. |

<picture>
  <img alt="Succeeded Notification" src="https://github.com/LucRademakers/zuydspeelt-frontend/assets/112711738/00a42c9f-8536-49d3-89d2-8bbeb7173f7c" 
  width=350 heigth=400>
</picture>

Het is niet verplicht om bovenstaande code allemaal toe te voegen aan een GitHub Actions Workflow. Een alternatief is om enkel de code van een gefaalde workflow te implementeren. Op basis van de eigen behoeften en voorkeuren kan de code worden toegevoegd aan een workflow. Dit maakt het dus een uitbreiding op een bestaande pipeline!

Bovenstaande procesbeschrijving is tot stand gekomen op basis van de aanwezige README in de repository van: https://github.com/mikesprague/teams-incoming-webhook-action
