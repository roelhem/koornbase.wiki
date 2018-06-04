# REST-API Documentatie

De REST-API is het gedeelte van het KoornBase systeem die het mogelijk maakt voor externe programma's om gegevens uit de database te lezen en te manipuleren.

Als je zelf een applicatie voor de KoornBase maakt, zul je (op het inloggen na) vooral van de REST-API gebruiken. Het is dus nuttig om deze documentatie eerst goed doorleest voordat je een applicatie ontwerpt.

Je kunt gebruik maken van de KoornBase REST-API door **HTTP-requests** te versturen naar verschillende **endpoints**. De REST-API geeft hierop **responses** die je in je applicatie kunt gebruiken.

## Modellen

De meeste *requests* maken gebruik van de Modellen van de KoornBase. Een model is een abstractie van de onderliggende database die ervoor zorgt dat het systeem makkelijker en veiliger kan worden gebruikt. Een model zou je kunnen zien als een omschrijving van een concept in de Koornbeurs.

### In deze documentatie

Elk model die je kunt gebruiken vanuit de REST-API wordt beschreven in deze documentatie. Van elk van deze modellen wordt in ieder geval steeds de volgende informatie gegeven:

#### Attributen

Dit zijn de belangrijkste gegevens in een model. Elk attribuut heeft een naam en een waarde, en is opgeslagen in de database. 

#### Berekende Attributen

Dit zijn attributen die geen opgeslagen waarde hebben, maar een waarde die wordt berekend uit de normale attributen. De waarde van berekende attributen is dus volledig afhankelijk van de waarde van de normale attributen. Je kunt deze berekende attributen gebruiken zodat je bepaalde gegevens niet zelf hoeft af te leiden in je applicatie.

#### Relaties

Een model kan gerelateerd zijn aan een ander model via een **relatie**. Een model kan meerdere relaties hebben naar verschillende soorten modellen. Elk van deze relaties heeft een *naam* waarmee de relaties kunnen worden opgeroepen. Verder heeft een relatie een *type* die aangeeft hoe de relatie is gedefinieerd.

#### Endpoints

Dit zijn de *endpoints* waarmee modellen kunnen worden opgevraagd en/of kunnen worden gemanipuleerd.