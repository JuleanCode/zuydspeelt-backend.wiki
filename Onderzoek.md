# **1	.NET Core Web API**

Dit onderzoek focust zicht op .NET Core Web API (afgekort NCWA). NCWA is een framework die het mogelijk maakt om http-services te kunnen gebruiken vanuit verschillende platformen. Deze tool biedt de mogelijkheid om data van een site te verkrijgen vanuit verschillende applicaties. Het doel is om basiskennis op te doen over .NET Core Web API.

## **1.1	Wat is NET Core Web API?**
NCWA is een onderdeel van het .NET framework. Deze API is vooral bedoelt om bepaalde data vanuit verschillende platformen uit de database te halen. NWCA maakt gebruik van het REST model. Hierbij maakt de API gebruik van zogenaamde: ‘HTTP-werkwoorden’ waarmee je met de database kan interacteren. Deze werkwoorden zijn: GET, POST, PUT en DELETE die op de database uitgevoerd kunnen worden. (Microsoft, n.d.)

## **1.2	Kenmerken .NET Core Web API**
**•	RESTful services REST (REpresentional State Transfer):** is een architectuur die veelal gebruikt wordt voor het ontwerpen van web API’s. NCWA is een ideaal platform om flexibel en gemakkelijk RESTful services te bouwen. 

**•	Mobiel en webapplicaties:** Als je mobiele- en webapplicaties hebt die vanuit de server kant iets wilt verkrijgen, dan kan NCWA je daarin heel goed helpen. Met NCWA kan data heel snel en efficiënt aanvragen worden. Op deze manier creëer je zo een data laag waar data gemanipuleerd en opgehaald vanuit de database als hiernaar om gevraagd wordt.

**•	Cloud platform integratie:** NCWA integreert met Cloud platformen zoals Microsoft Azure. Dit maakt het een passende tool om Cloud gebaseerde applicaties te bouwen. NCWA biedt ondersteuning voor Cloud services en makkelijke deployment opties. Dit zorgt voor flexibiliteit en schaalbaarheid binnen de Cloud.

**•	C# als programeertaal:** NCWA hoort bij het .NET framework. Deze framework maakt gebruik van Visual Studio en in dit programma wordt gebruik gemaakt van C#.


## **1.3	Praktijkvoorbeeld .NET Core Web API**



In het figuur hieronder wordt op een basis level getoond hoe ASP.NET Core Web API te werk gaat. De gebruiker komt op de site en voert een actie uit (laten we in dit figuur de context: “gebruiker wil informatie van een bestelling die hij heeft gemaakt, verkrijgen” gebruiken). Om dit te doen logt de gebruiker eerst in en gaat dan naar zijn bestellingen. Wanneer de gebruiker op de bestelling klikt wordt er een “Request” doorgestuurd naar de API. De API leest de request en haalt de benodigde informatie uit de database. Vervolgens stuurt de API zijn “Response” naar de gebruiker in de vorm van een JSON-file. Dit is hoe de meeste API’s werken, maar het verschil tussen een API en een web API is dat de gebruiker misschien ergens is, waar hij geen toegang heeft tot zijn computer.
De gebruiker kan hiermee namelijk zijn telefoon gebruiken en zijn bestelling informatie zo checken. NCWA zorgt dus ervoor dat de gebruiker op andere platformen zijn informatie kan inzien. Dit wordt ook gedaan via JSON-files aangezien de meeste devices de JSON-output kunnen lezen.

<picture>
<img alt="Praktijkvoorbeeld .NET Core Web API" src="https://miro.medium.com/v2/resize:fit:1100/format:webp/0*M3M4DqNUMEeMidy2.png" width=600>
</picture>