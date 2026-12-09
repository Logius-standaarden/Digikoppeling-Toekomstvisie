 ­­­­

# Toekomstbeeld Digikoppeling

Peter Haasnoot (Logius), Dennis Passage (Logius), Hans Sinnige (RINIS), Antoon Bijen (Justid)

Versie: 01-12-2026 

> In dit document wordt een toekomstbeeld geschetst voor de Digikoppeling standaard, input hiervoor is de themamiddag Digikoppeling van 24/6/2026 zie bijlage voor het verslag van de themamiddag ([20260624 Verslag themamiddag Toekomstvisie Digikoppeling](https://github.com/Logius-standaarden/Overleg/blob/main/Digikoppeling/2026-09-24/20260624_Themadag%20Digikoppeling_verslag.md)

> Uitgangspunt voor het toekomstbeeld is dat dit voldoende draagvlak moet hebben bij de betrokken partijen om tot besluitvorming te kunnen komen in het Technisch Overleg Digikoppeling  & MIDO;

## Samenvatting Toekomstbeeld
In de Notitie Toelichting Toekomstbeeld Digikoppeling (zie bijlage) wordt voorgesteld om:
1.	De scope van Digikoppeling uit te breiden van “alleen Overheid naar Overheid” naar zowel “Overheid naar Overheid” als “Overheid naar Bedrijfsleven”
2.	Afspraken / profielen voor uitwisselen van open data aan Digikoppeling toe te voegen.
3.	Digikoppeling te zien als een gereedschapskist van (koppelvlak)standaarden waarbij standaarden worden opgenomen die voor een bepaalde toepassing en architectuur het meest geschikt zijn
4.	De geformuleerde regels voor Lifecycle management (LCM) van de (koppelvlak)standaarden te volgen
5.	Wat betreft Lifecycle management (LCM): <BR>
a.	De standaard ebMS2 de status “uit te faseren” te geven <BR>
b.	De standaard WUS de status “uit te faseren” te geven <BR>
c. De standaard ebMS3/AS4 (eDelivery) in te voeren <BR>


## Argumenten
Hieronder worden per voorstel uit het toekomstbeeld Digikoppeling beknopt aangegeven wat de argumenten hiervoor zijn, een uitgebreide beschrijving van het toekomstbeeld vindt u in de bijlage;

1.1	_Voor de gegevensuitwisseling “Overheid naar Bedrijfsleven” zijn nu nog geen standaarden voorgeschreven._
Door dit wel binnen scope van Digikoppeling te plaatsen wordt de toepassing van de Digikoppeling standaard eenduidiger en wordt het bedrijfsleven een (meer) uniform mechanisme voor gegevensuitwisseling met de overheid geboden;

2.1 _Door Digikoppeling ook voor Open Data te gebruiken kan deze op een uniforme manier ontsloten worden._ Dit ook voor use cases waarbij aanbieder en ontvanger bekend moeten zijn ook al gaat het om open data. Dit is het geval wanneer er kritische besluiten worden genomen op basis van de open data en het belangrijk is dat de aanbieder vertrouwd is en ook bij problemen nagegaan kan worden wie aanbieder en ontvanger was van bepaalde gegevens.
     
3.1 _Door Digikoppeling als gereedschapskist van standaarden te zien kan voldoende ondersteuning worden geboden voor de verschillende vraagstukken en architecturen die een rol spelen in het domein Gegevensuitwisseling;_
     Uitgangspunt is dat Digikoppeling voldoende functionaliteit biedt, maar ook bewaakt dat 
     opgenomen standaarden specifieke waarde hebben binnen het domein en daarbij dat
     overlap in functionaliteit zoveel mogelijk wordt voorkomen. Ook zorgt deze opzet ervoor dat Digikoppeling aanpasbaar en flexibel is: Digikoppeling kan meegaan met ontwikkelingen op gebied van gegevensuitwisseling standaarden.
     
4.1  _Op dit moment zijn de regels voor life-cycle-management (LCM) niet geformaliseerd._
     Het vastleggen en volgen van de regels voor LCM zorgt ervoor dat de standaard actueel kan  
     worden gehouden en dit biedt ook ruimte voor innovatie en vernieuwing
     
5a.1 _De internationale standaard ebMS2 wordt niet langer doorontwikkeld en kent een teruglopende ondersteuning in de markt._ De standaard is hierdoor niet langer een geschikt bouwblok voor nieuwe ontwikkelingen en systemen, door de status “uit te faseren” aan te geven kan dit ook duidelijk aan de gebruikers van Digikoppeling worden aangegeven. (NB gebruik van de standaard in huidige systemen blijft mogelijk conform de termijn afspraken die gemaakt gaan worden hierover)

5b.1 _Het WUS Koppelvlak (gebaseerd op de internationale standaarden WS-* van OASIS) was m.n. opgenomen voor gebruik bij bevragingen en synchroon verkeer, inmiddels is het REST-API koppelvlak toegevoegd aan Digikoppeling voor dit type use cases._ De WUS standaard is hierdoor niet langer het meest geschikte bouwblok voor nieuwe ontwikkelingen en systemen, door de status “uit te faseren” aan te geven kan dit ook duidelijk aan de gebruikers van Digikoppeling worden aangegeven. (NB gebruik van de standaard in huidige systemen blijft mogelijk conform de termijn afspraken die gemaakt gaan worden hierover)

5c.1 _ebMS3/AS4 (eDelivery) is een standaard die ook in de EU als bouwblok wordt aangeboden en is voor specifieke use cases een geschikte opvolger van ebMS2._ 
ebMS3/AS4 (eDelivery) biedt net als ebMS2 bepaalde functionaliteiten in het protocol voor asynchroon berichtenverkeer en voor gegarandeerde aflevering van berichten wat voor bepaalde use cases specifiek gewenste functionaliteit is;

5c.2 _ebMS3/AS4 (eDelivery) is een volwassen standaard met uitgebreide ondersteuning ook vanuit de EU._ De EU biedt o.a. open source componenten, compliance tooling en documentatie aan, voordeel is dat we in NL hiervan gebruik kunnen maken en deze niet zelf hoeven te ontwikkelen of onderhouden;

5c.3 _ebMS3/AS4 (eDelivery) biedt functionaliteit “out-of-the-box” die in REST-API standaarden niet gestandaardiseerd zijn._ ebMS3/AS4 (eDelivery) is daarmee een geschikte uitbreiding voor Digikoppeling. <BR> 
__Kanttekening__ <BR>
NB in eerdere discussies is ook het “REST-API only” scenario besproken waarbij de ontbrekende functionaliteiten in REST-API context nog zouden kunnen worden toegevoegd; 
Hoewel zeker niet onmogelijk, zijn kosten en tijdsduur voordat een betrouwbare gelijkwaardige standaard op deze manier beschikbaar komt onbekend. 
Het heeft daarom de voorkeur om het kant en klare bouwblok ebMS3/AS4 (eDelivery) ter beschikking te hebben binnen Digikoppeling voor kritische gegevensstromen waar de specifieke functionaliteit van ebMS3/AS4 namelijk asynchroon verkeer en betrouwbare aflevering een rol speelt. 
(Bij het uitfaseren van ebMS2 kan per geval gekeken worden of voor de specifieke use case het huidige REST-API koppelvlak gebruikt kan worden – of dat ebMS3/AS4 het best gebruikt kan worden.)


# BIJLAGE Toekomstbeeld Digikoppeling

1 Inhoudsopgave
===============

- [1 Inhoudsopgave](#1-inhoudsopgave)
- [2 Inleiding](#2-inleiding)
- [3 Huidige situatie (IST)](#3-huidige-situatie--ist-)
  * [3.1 Doel van Digikoppeling](#31-doel-van-digikoppeling)
  * [3.2 Toepassingsgebied op pas-toe-of-leg -uit -lijst Forum Standaardisatie](#32-toepassingsgebied-op-pas-toe-of-leg--uit--lijst-forum-standaardisatie)
- [4 Knelpunten/aandachtspunten in de huidige situatie](#4-knelpunten-aandachtspunten-in-de-huidige-situatie)
  * [4.1 Algemeen](#41-algemeen)
  * [4.2 Themadag](#42-themadag)
- [5 Toekomstbeeld  (SOLL)](#5-toekomstbeeld---soll-)
  * [5.1 Doel](#51-doel)
  * [5.2 Scope](#52-scope)
    + [Overheid naar Overheid / Overheid naar Bedrijven](#overheid-naar-overheid---overheid-naar-bedrijven)
    + [Open Data/Diensten en Gesloten Data/Diensten](#open-data-diensten-en-gesloten-data-diensten)
  * [5.3 Positionering in de GDI](#53-positionering-in-de-gdi)
  * [5.4 Inhoud & Opbouw van de standaard](#54-inhoud---opbouw-van-de-standaard)
    + [5.4.1 Inleiding](#541-inleiding)
    + [5.4.2 Standaarden](#542-standaarden)
  * [5.5 Algemeen life cycle afwegingskader](#55-algemeen-life-cycle-afwegingskader)
    + [5.5.1 Uitfasering](#551-uitfasering)
    + [5.5.2 Toevoegen van nieuwe standaarden](#552-toevoegen-van-nieuwe-standaarden)
  * [5.6 Governance op standaarden en profielen onder Digikoppeling](#56-governance-op-standaarden-en-profielen-onder-digikoppeling)
    + [5.6.1 Uitgangspunten](#561-uitgangspunten)
    + [5.6.2 Statussen](#562-statussen)
    + [5.6.3 Afspraken](#563-afspraken)
- [6 Transitiepad](#6-transitiepad)
  * [6.1 Life cycle management op huidige koppelvlak standaarden](#61-life-cycle-management-op-huidige-koppelvlak-standaarden)
  * [6.2 Transitie van Koppelvlakstandaarden](#62-transitie-van-koppelvlakstandaarden)
    + [6.2.1 Koppelvlakstandaarden WUS, ebMS2](#621-koppelvlakstandaarden-wus--ebms2)
    + [6.2.2 Grote Berichten standaard](#622-grote-berichten-standaard)
  * [6.3 Planning & Aanpak eDelivery (ebMS3/AS4) toevoegen aan de standaard](#63-planning--aanpak-edelivery-ebms3as4-toevoegen-aan-de-standaard)
    + [6.3.1 Plateau 0 Toekomstbeeld & LCM goedgekeurd in governance](#631-plateau-0-toekomstbeeld--lcm-goedgekeurd-in-governance)
    + [6.3.2 Plateau 1 Toekomstbeeld & LCM doorvoeren in Digikoppeling standaard](#632-plateau-1-toekomstbeeld--lcm-doorvoeren-in-digikoppeling-standaard)
    + [6.3.3 Plateau 2 Ondersteunende voorzieningen eDelivery](#633-plateau-2-ondersteunende-voorzieningen-edelivery)
    + [6.3.4 Plateau 3 LCM Afspraken einde gebruik ebMS2 & WUS](#634-plateau-3-lcm-afspraken-einde-gebruik-ebms2--wus)
    + [Planning in de tijd (indicatief)](#planning-in-de-tijd--indicatief-)

2 Inleiding
===========

Voor de Digikoppeling standaard en het onderwerp standaarden voor gegevensuitwisseling in de GDI Architectuur speelt al enige tijd de wens om te komen tot een toekomstbeeld voor gegevensuitwisseling standaarden en tot life cycle management op de Digikoppeling koppelvlakstandaarden . In deze notitie wordt de toekomstbeeld uitgewerkt en de huidige situatie, toekomstige situatie en het transitiepad aangegeven;

3 Huidige situatie (IST)
========================

3.1 Doel van Digikoppeling
--------------------------

(Overheids)organisaties willen diensten klantgericht, efficiënt, flexibel en rechtmatig aanbieden aan burgers en bedrijven. Daarvoor moeten zij gegevens en documenten op een generieke manier met elkaar kunnen uitwisselen. Ook moeten overheden in staat zijn direct elkaars data bij de bron te bevragen. Met name wanneer deze data nodig is bij het uitvoeren van hun taken.

Digikoppeling voorziet hierin door de standaarden voor deze uitwisseling te definiëren. Met deze logistieke standaardisatie bevordert Digikoppeling de interoperabiliteit tussen (overheids)organisaties.

Digikoppeling kent de volgende koppelvlakstandaarden:

-   REST-API
-   ebMS2
-   WUS
-   Grote Berichten

3.2 Toepassingsgebied op pas-toe-of-leg -uit -lijst Forum Standaardisatie
-------------------------------------------------------------------------

Digikoppeling moet worden toegepast bij digitale gegevensuitwisseling die plaatsvindt met voorzieningen die onderdeel zijn van de GDI, waaronder de basisregistraties, of die sectoroverstijgend is. De verplichting geldt voor gegevensuitwisseling tussen systemen waarbij er noodzaak is voor tweezijdige authenticatie.

Geautomatiseerde gegevensuitwisseling tussen informatiesystemen op basis van NEN3610 is uitgesloten van het functioneel toepassingsgebied.

4 Knelpunten/aandachtspunten in de huidige situatie
===================================================

4.1 Algemeen
------------

Verouderde koppelvlakken moeten worden uitgefaseerd en vervangen daarbij moet overlap in functionaliteit zoveel mogelijk worden voorkomen.

-   WUS en ebMS2 worden niet meer doorontwikkeld en kennen een teruglopende ondersteuning vanuit leveranciers en ontwikkelplatforms
-   WUS en REST-API kennen overlap wat betreft functionaliteit en toepassing (bevragingen/synchrone transacties), REST-API kan gezien worden als vervanger van de WUS standaard

4.2 Themadag
-------------

Bij de Themadag Toekomstvisie Digikoppeling bleek met name draagvlak voor:

-   Invoeren van ebMS3/AS4 (eDelivery) 
-   Faciliteren van verschillende standaarden voor gegevensuitwisseling als dat voordelen heeft voor bepaalde toepassingen, architecturen en use cases.
-   Innovatie en gebruik nieuwe standaarden mogelijk maken
-   Afspraken maken rond Lifecycle management (Toevoegen en verwijderen van standaarden)
-   Niet alleen Overheid - Overheid gegevensuitwisseling ondersteunen maar ook Overheid naar Bedrijfsleven
-   Digikoppeling als "gereedschapskist" met geschikte standaarden voor verschillende architecturen en soorten gegevensuitwisseling

  Zie ook [Verslag Themadag Toekomstvisie Digikoppeling (26/6/2026)](https://github.com/Logius-standaarden/Overleg/blob/main/Digikoppeling/2026-09-24/20260624_Themadag%20Digikoppeling_verslag.md)

5 Toekomstbeeld  (SOLL)
=======================

In dit hoofdstuk wordt het toekomstbeeld Digikoppeling geschetst op basis van de eerdere geconstateerde aandachtspunten, de visie vanuit het Technisch Overleg Digikoppeling en de inzichten van de Themadag Digikoppeling Toekomstvisie .  

5.1 Doel
--------

Digikoppeling biedt standaarden voor veilige en betrouwbare gegevensuitwisseling tussen systemen ten behoeve van overheidsdienstverlening;   Door Digikoppeling kunnen overheidsorganisaties eenvoudiger, veiliger, sneller en goedkoper gegevens uitwisselen dan wanneer alle organisaties  bilateraal afspraken zouden maken. De Digikoppeling standaard zorgt voor interoperabiliteit tussen systemen en maakt het mogelijk om gegevensuitwisseling efficiënt uit te voeren.



5.2 Scope
---------


De Digikoppeling standaard richt zich op een uniforme manier van system2system gegevensuitwisseling tussen overheden (G2G) en tussen overheden en private partijen (G2B). Digikoppeling biedt daarbij ondersteuning voor zowel gesloten diensten als open diensten;

### Overheid naar Overheid / Overheid naar Bedrijven
![](media/fig_G2G_G2B.png)

Door gebruik van standaarden worden gegevens op een uniforme manier uitgewisseld en ervaren bedrijven en overheden een gelijk mechanisme bij het maken van koppelingen met de verschillende overheidsdiensten.

### Open Data/Diensten en Gesloten Data/Diensten
Digikoppeling biedt ondersteuning voor betrouwbare en traceerbare uitwisseling van Open Data.

|Type | Open Data/Dienst | Gesloten Data/Dienst |
|---|---|---|
|G2G | (G2G) Koppelvlakstandaarden <BR> voor Open Data/Dienst | (G2G) Koppelvlakstandaarden <BR> voor Gesloten Data/Dienst |
|G2B | (G2B) Koppelvlakstandaarden <BR> voor Open Data/Dienst | (G2B) Koppelvlakstandaarden <BR> voor Gesloten Data/Dienst |

Voor kritische processen die Open Data gebruiken kan Digikoppeling via een gesloten Dienst gebruikt worden om zekerheid van aanbieder en ontvanger en ook integriteit van Data te waarborgen in het proces.
(Eisen/afspraken rond Open Data/Diensten zijn anders dan Eisen/afspraken rond Gesloten Data/Diensten)

5.3 Positionering in de GDI
---------------------------

Digikoppeling is het GDI bouwblok voor standaarden voor Gegevensuitwisseling en is gericht op de transport afspraken en de specificatie van koppelvlakken/interfaces van systemen;\
Digikoppeling is opgenomen op de pas toe of leg uit lijst van het Forum Standaardisatie. Dit heeft als voordeel dat de onderliggende koppelvlakstandaarden niet los met hetzelfde toepassingsgebied op de pas toe of leg uit lijst staan maar in samenhang kunnen worden aangeboden en onderhouden (life-cycle-management) met daarbij ook een afwegingskader/advies over gebruik en toepassing.

__Beoogd Toepassingsgebied__

_huidige formulering:_

Digikoppeling moet worden toegepast bij digitale gegevensuitwisseling die plaatsvindt met voorzieningen die onderdeel zijn van de GDI, waaronder de basisregistraties, of die sector overstijgend is. De verplichting geldt voor gegevensuitwisseling tussen systemen waarbij er noodzaak is voor tweezijdige authenticatie.

_nieuwe_formulering:_

Digikoppeling moet worden toegepast bij digitale gegevensuitwisseling die plaatsvindt met systemen van overheidsorgansisaties, dit geldt zowel voor diensten van overheid naar overheid als voor diensten van overheid naar bedrijfsleven. De verplichting geldt alleen voor sector overstijgende gegegevensuitwisseling.

(NB Dit is de voorgestelde formulering, het Forum Standaardisatie beslist over hoe het toepassingsgebied wordt geformuleerd op de pas-toe-of-leg-uit lijst van het Forum Standaardisatie)

5.4 Inhoud & Opbouw van de standaard
------------------------------------

### 5.4.1 Inleiding

Doel van Digikoppeling is geschikte standaarden aan te bieden voor de verschillende soorten gegevensuitwisseling die in de praktijk voorkomen. Hierbij is het wenselijk om te sturen op standaarden en functionele overlap te beperken.

Digikoppeling vormt een gereedschapskist van standaarden waarbij standaarden worden opgenomen die voor een bepaalde toepassing en architectuur het meest geschikt zijn.

Om innovatie mogelijk te maken en legacy te voorkomen is actief life-cycle management op de set toegestane standaarden nodig.

### 5.4.2 Standaarden

De volgende architecturen worden ondersteund:

-   Resource Oriented Architecture
-   Message Oriented Architecture
-   Service Oriented Architecture
-   Event Oriented Architecture
-   AI Model Communication Architecture

Per architectuur worden hieronder de standaarden  weergegeven die zijn opgenomen in Digikoppeling:

-   Resource Oriented Architecture
    - REST-API profiel
    - *GraphQL*

-   Message Oriented Architecture
    -   eDelivery (ebMS3/AS4) profiel
    -   *AMQP (Advanced Message Queuing Protocol)*
    -   *MQTT (Message Queuing Telemetry Transport) (IOT)*

-   Service Oriented Architecture
    -   eDelivery (ebMS3/AS4) profiel
    -   *AMQP (Advanced Message Queuing Protocol)*
    -   *MQTT (Message Queuing Telemetry Transport) (IOT)*

-   Event Oriented Architecture
    -   eDelivery (ebMS3/AS4) profiel
    -   *AMQP (Advanced Message Queuing Protocol)*  
    -   *MQTT (Message Queuing Telemetry Transport) (IOT)*

-   AI Model Communication Architecture
    -   *MCP (Model Context Protocol) profiel*

*Schuingedrukt = voorbeelden van mogelijke toekomstige kandidaat onderdelen, dit betekent dat volgens het architectuur en life cycle afwegingskader besloten wordt of een bepaalde standaard wel of niet wordt opgenomen in Digikoppeling;*

| Standaard | Resource Oriented | Message Oriented | Service Oriented | Event Oriented | AI Model Communication Oriented |
| --- | --- | --- | --- | --- | --- |
| REST-API profiel | V | v | v | v |  |
| _GraphQL_ | V |  |  |  |  |
| eDelivery (ebMS3/AS4)  |  | V | V | V |  |
| _AMQP (Advanced Message Queuing Protocol)_ |  | V | V | V |  |
| _MQTT (Message Queuing Telemetry Transport) (IOT)_ |  | V | V | V |  |
| _MCP (Model Context Protocol)_ |  |  |  |  | V |


*V : de standaard biedt specifieke functionaliteit voor deze architectuur\
v:  de standaard biedt voor bepaalde use cases mogelijk voldoende functionaliteit*

Let op!, De standaard is met V opgenomen in de digikoppeling 'toolbox' omdat deze specifieke functionaliteiten biedt voor deze architectuur, het is mogelijk voor bepaalde usecases een andere standaard te gebruiken - ,maar het is verstandig om bij afwijkingen een zorgvuldige afweging te maken;

In onderstaande figuur wordt de relatie tussen standaarden en architectuur type weergegeven 

![](media/fig_Architectuur_2.png)

Digikoppeling biedt algemene beveiligingsvoorschriften voor de verschillende koppelvlakstandaarden (zodat deze niet in aparte profielen hoeven te worden bijgehouden).

5.5 Algemeen life cycle afwegingskader
--------------------------------------

De volgende regels bepalen of een bepaalde standaard wordt opgenomen of uitgefaseerd binnen Digikoppeling:

### 5.5.1 Uitfasering

Een standaard wordt uit gefaseerd wanneer 1 of meer van de onderstaande punten gelden 

-   De standaard niet meer onderhouden of doorontwikkeld wordt
-   Ondersteuning door leveranciers en ontwikkel platforms terugloopt
-   Kennis onvoldoende beschikbaar is in de markt
-   Een andere standaard met dezelfde functionaliteit via bepaalde van toepassing zijnde kaders verplicht wordt

(In de governance wordt de afweging gemaakt of er doorslaggevende redenen zijn om een standaard uit te faseren)

### 5.5.2 Toevoegen van nieuwe standaarden

Een standaard wordt toegevoegd wanneer 1 of meer van de onderstaande punten gelden:

-   De standaard wordt gezien als opvolger van een uit te faseren standaard
-   De standaard functionaliteit biedt die meerwaarde levert tov de reeds aanwezige standaarden voor bepaalde architecturen en use-cases daarbinnen
-   De standaard via bepaalde van toepassing zijnde kaders verplicht wordt

Algemene eisen hierbij in de beoordeling:

-   De standaard wordt voldoende ondersteund door leveranciers
-   Er is voldoende vraag en verwacht gebruik van de standaard
-   De standaard wordt beheerd als een open standaard

(In de governance wordt de afweging gemaakt of er doorslaggevende redenen zijn om een standaard toe te voegen)

5.6 Governance op standaarden en profielen onder Digikoppeling
--------------------------------------------------------------

### 5.6.1 Uitgangspunten

-   Digikoppeling is het GDI bouwblok dat aangeeft welke standaarden voor welke architectuur te gebruiken zijn;
-   Digikoppeling levert voor standaarden NLgov profielen in geval aanvullende afspraken op de (internationale) standaard nodig zijn
-   Digikoppeling verwijst alleen naar de internationale standaard in het geval dat dit volstaat (of wanneer een profiel nog in ontwikkeling is)

### 5.6.2 Statussen 

De volgende aanduidingen worden gebruikt om de status van een standaard binnen Digikoppeling aan te geven:

| **Status van de standaard** | **Toelichting** | **BOMOS fase** |
| --- | --- | --- |
| In Onderzoek | De standaard wordt gezien als mogelijk waardevolle aanvulling voor de Digikoppeling Standaard. | Verkenning (BOMOS 1) · Pilot (BOMOS 2) |
| In Gebruik | De standaard is goedgekeurd in de Digikoppeling governance (Technisch Overleg en MIDO) | Groei (BOMOS 3) · Volwassen (BOMOS 4) |
| Uit te faseren | De standaard wordt voor nieuwe projecten/initiatieven niet meer ingezet. <BR>De standaard mag in bestaande systemen gebruikt worden. Tot datum einde ondersteuning is nog vanuit beheer support voor de standaard <BR> (Zie status Einde Ondersteuning) | Uitfasering (BOMOS 5) |
| Einde Ondersteuning | De standaard wordt niet meer ondersteund door de beheerder. De standaard valt niet meer binnen de GDI governance en financiering. Gebruik is voor eigen rekening en verantwoordelijkheid | (NVT, eigen eindstatus Digikoppeling) |

### 5.6.3 Afspraken 

Per standaard wordt bijgehouden welk type standaard dit is en welke status de standaard heeft:

| Koppelvlakstandaard | Type | Status |
| --- | --- | --- |
| REST-API profiel | Digikoppeling Profiel | In Gebruik |
| eDelivery (ebMS3/AS4)  | EU Standaard | In Gebruik |
| GraphQL | Internationale Standaard | In Onderzoek |
| AMQP (Advanced Message Queuing Protocol) | Internationale Standaard | In Onderzoek |
| MQTT (Message Queuing Telemetry Transport) (IOT) | Internationale Standaard | In Onderzoek |
| MCP (Model Context Protocol) | Internationale Standaard | In Onderzoek |
| ebMS2 | Digikoppeling Profiel | Uit te faseren |
| WUS | Digikoppeling Profiel  | Uit te faseren |


Aanpassingen op de status en invoering van nieuwe standaarden verloopt via het Technisch overleg Digikoppeling, en de MIDO governance conform het Digikoppeling Beheermodel

6 Transitiepad 
===============

6.1 Life cycle management op huidige koppelvlak standaarden
-----------------------------------------------------------

Op dit moment  zijn WUS en ebMS2 profielen onderdeel van de standaard, de onderliggende standaarden worden niet meer doorontwikkeld en kennen een teruglopende ondersteuning bij leveranciers.

De uitfaseringsplanning is als volgt (voorbeeld):

| Koppelvlak Standaard | Status | Toelichting | Einde Ondersteuning |
| --- | --- | --- | --- |
| Digikoppeling WUS | Uit te faseren | De standaard wordt voor nieuwe projecten/initiatieven niet meer ingezet. De standaard mag in bestaande systemen gebruikt worden. Tot datum einde ondersteuning is nog vanuit beheer support voor de standaard |  01-01-2030 |
| Digikoppeling ebMS2 | Uit te faseren | De standaard wordt voor nieuwe projecten/initiatieven niet meer ingezet. De standaard mag in bestaande systemen gebruikt worden. Tot datum einde ondersteuning is nog vanuit beheer support voor de standaard |  01-01-2030 |

NB Einde Ondersteuning: 	_De standaard wordt niet meer ondersteund door de beheerder. De standaard valt niet meer binnen de GDI governance en financiering. Gebruik is voor eigen rekening en verantwoordelijkheid, De organisatie is zelf verantwoordelijk voor functionele en security updates._

Opmerking: De Digikoppeling Grote Berichten standaard kan op termijn ook de status 'Uit te faseren' krijgen wanneer de opvolgers van WUS en ebMS2 (d.w.z. REST-API en ebMS3/AS4) voldoende functionaliteit bieden voor grote bestanden, maar dit kan pas besloten worden als de functionaliteit volledig beschikbaar is (Voor REST_API is deze momenteel in ontwikkeling, ebMS3/AS4 heeft in het protocol hier specifiek functionaliteit voor. 

6.2 Transitie van Koppelvlakstandaarden
---------------------------------------

Als een koppelvlakstandaard wordt uitgefaseerd moet worden overgegaan op een standaard met de gewenste functionaliteit voor de specifieke use case. In de volgende paragrafen wordt dit nader toegelicht voor WUS, ebMS2 en de Grote Berichten standaard. 

### 6.2.1 Koppelvlakstandaarden WUS, ebMS2

In onderstaande figuur wordt aangegeven welke overgangen mogelijk zijn bij het uitfaseren van WUS, ebMS2

![](media/fig_transitie_1.png)

Toelichting:

-   Bij uitfasering van de ebMS2 standaard kan een organisatie overgaan op REST-API/FSC of op eDelivery(ebMS3/AS4) afhankelijk van de specifieke use case.
-   Bij uitfasering van WUS is REST-API de geschikte opvolger (m.n. voor bevragingen).

### 6.2.2 Grote Berichten standaard

De verwachting is dat in de toekomst de Grote Berichten standaard kan worden uitgefaseerd wanneer voldoende functionaliteit geboden wordt in ebMS3/AS4 en REST-API (Bij het REST-API profiel is dit in ontwikkeling, ebMS3/AS4 biedt specifiek ondersteuning voor grote berichten).

![](media/fig_transitie_2.png)

  
6.3 Planning & Aanpak eDelivery (ebMS3/AS4) toevoegen aan de standaard
----------------------------------------------------------------------


### 6.3.1 Plateau 0 Toekomstbeeld & LCM goedgekeurd in governance

-   Akkoord op toekomstbeeld
-   Akkoord op algemene Life cycle management aanpak
-   Akkoord op Life cycle management ebMS2 & WUS

(akkoord via TO, MIDO PT GU en PR)

### 6.3.2 Plateau 1 Toekomstbeeld & LCM doorvoeren in Digikoppeling standaard

-   eDelivery ebMS3AS4  toegevoegd aan de standaard  (Doel : ervaring opdoen met overgang ebMS2 naar ebMS3)
-   Digikoppeling architectuur document aangepast conform toekomstbeeld

### 6.3.3 Plateau 2 Ondersteunende voorzieningen eDelivery

-   SMP/SML directory  beschikbaar als centrale voorziening voor ebMS3/AS4
-   optie : extra tooling beschikbaar voor partijen die SMP/SML niet gebruiken (voor bi-laterale koppelingen)

### 6.3.4 Plateau 3 LCM Afspraken einde gebruik ebMS2 & WUS

-   Afstemmen Life cycle management ebMS2 & WUS (afspraken over datum einde gebruik)

### Planning in de tijd (indicatief)

Onderstaande tabel geeft een indicatie van de verwachte doorlooptijd aan. 

| Plateau | Toelichting | 2026 | 2027 | 2028 | 2029 | 2030 | 
| --- | --- | --- | --- | --- | --- | --- | 
| Plateau 0 | Toekomstbeeld & LCM goedgekeurd in governance| X | X |
| Plateau 1 | Toekomstbeeld & LCM doorvoeren in Digikoppeling standaard|  | X | X | 
| Plateau 2 |  Ondersteunende voorzieningen eDelivery |  | X |X | X |
| Plateau 3 |  LCM Afspraken einde gebruik ebMS2 & WUS |  |  |  | | X |


