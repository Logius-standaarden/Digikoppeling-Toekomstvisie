
# LCM-principes Digikoppeling

*Voorspelbaar in- en uitfaseren van koppelvlakstandaarden*

## 1. Waarom deze notitie

Digikoppeling verandert van een vaste set van vier koppelvlakstandaarden (REST-API, WUS, ebMS2 en Grote Berichten) in een gereedschapskist met één standaard per architectuurstijl: resource-, message-, service- en event-georiënteerd, en communicatie met AI-modellen. Nieuwe kandidaten zijn onder meer eDelivery (ebMS3/AS4), AMQP, MQTT, GraphQL en MCP.

Die groei biedt organisaties meer keuze, maar zonder spelregels stapelen standaarden zich op. Op dit moment ligt niet vast wanneer een standaard instroomt, wanneer hij verplicht wordt en wanneer hij verdwijnt (toekomstvisie, [argument 4.1](https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md#argumenten)). WUS en ebMS2 worden niet meer doorontwikkeld, maar horen formeel nog bij Digikoppeling. Logius en de aangesloten organisaties onderhouden ze daarom naast hun opvolgers.

Dit document is een voorstel voor:

- het introduceren van levensfasen rondom standaarden;
- principes ten behoeve van deze levensfasen en levenscyclusbeheer (life cycle management, LCM) van standaarden.

Daaruit volgen besluiten die we voorleggen aan het Technisch Overleg Digikoppeling (TO); zie §10.

Met "de toekomstvisie" bedoelt deze notitie het document [Toekomstvisie Digikoppeling](https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md), dat een breder toekomstperspectief op Digikoppeling schetst. Waar deze notitie ervan afwijkt, staat dat erbij.

> [!question] De vraag
> Welke spelregels laten de toolbox groeien zonder dat het beheer evenredig meegroeit?

> [!important] Het publieke doel
> Organisaties kunnen met zekerheid investeren, en niemand blijft geld uitgeven aan standaarden en versies die geen functie meer hebben. De winst zit in vermeden kosten: minder koppelvlakken naast elkaar, minder dubbele compliance-voorzieningen en minder migraties die pas op het laatste moment plaatsvinden.

## 2. Het voorstel in het kort

1. **Vier statussen naar buiten.** Elke koppelvlakstandaard heeft altijd precies één status: *In Onderzoek*, *In Gebruik*, *Uit te faseren* of *Einde ondersteuning*.
2. **Zes fasen intern.** Logius stuurt de beheerinzet op zes fasen. Vijf daarvan komen uit de levenscyclus van BOMOS, de zesde is een eindstatus die Digikoppeling zelf toevoegt.
3. **Zes principes.** LCM-01 tot en met LCM-06 leggen de spelregels vast, in NORA-format. Ze sluiten aan op NORA-principe NAP08 *Standaardiseer waar mogelijk*: standaardiseer waar het kan, maak specifiek waar het moet.
4. **Acht besluitvoorstellen.** Het eerste: stel de vier statussen en LCM-01 tot en met LCM-06 vast (§10).
5. **Besluitroute volgens het Beheermodel.** Het TO stelt voor, de Programmeringstafel Gegevensuitwisseling (PTGU) adviseert en de Programmeringsraad GDI (PGDI) besluit (Digikoppeling Beheermodel, §2.2). Wordt een standaard verplicht (pas-toe-of-leg-uit) of verandert het functioneel toepassingsgebied, dan toetst het Forum Standaardisatie en besluit het OBDO (Beheermodel, §4.3.3).

## 3. Vier statussen naar buiten, zes fasen intern

BOMOS onderscheidt vijf fasen in het leven van een standaard (BOMOS Fundament, 2023). Dit voorstel gebruikt er naar buiten vier. De tabel hieronder zet die vier statussen af tegen de BOMOS-fasen. Door extern minder fasen te gebruiken, en alleen fasen die in gebruik echt verschillen, wordt duidelijker wat een gebruiker mag.

NB: De releasestatussen uit het Beheermodel blijven gelden voor versies. Deze vier statussen gelden voor een koppelvlakstandaard als geheel.

| Voorstel            | BOMOS-fase                | Wat dat betekent                                                                                                                                                                                               |
| :------------------ | :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| In Onderzoek        | 1. Creatie / ontwikkeling | Extern één status. Intern blijven Verkenning (1a) en Pilot (1b) gescheiden, zodat het go/no-go-besluit zichtbaar blijft                                                                                        |
| In Onderzoek        | 2. Introductie            |                                                                                                                                                                                                                |
| In Gebruik          | 3. Implementatie / groei  | Extern één status. Intern Groei (2a) en Volwassen (2b), zodat een nieuwe standaard als eDelivery meer ondersteuning krijgt dan het volwassen REST-API-profiel                                                  |
| In Gebruik          | 4. Volwaardige toepassing |                                                                                                                                                                                                                |
| Uit te faseren      | 5. Uitfaseren             |                                                                                                                                                                                                                |
| Einde ondersteuning | *(geen)*                  | Een eigen toevoeging van Digikoppeling: vanaf de datum *einde ondersteuning* valt de standaard niet meer binnen de GDI-governance en -financiering. Gebruik is dan voor eigen rekening en verantwoordelijkheid |

**Waarom dit verschil telt.** In BOMOS bepaalt de fase waar de beheerder zijn inzet op richt. Een standaard in groei vraagt vooral implementatieondersteuning en communicatie. Een volwassen standaard vraagt vooral kwaliteitsbewaking en stabiliteit. Valt eDelivery direct na opname onder hetzelfde regime als REST-API, dan krijgt de nieuwe standaard te weinig ondersteuning en de volwassen standaard meer aandacht dan nodig.

**Advies: vier statussen extern communiceren, zes fasen intern besturen.** Naar buiten houden we de drie statussen uit de toekomstvisie aan, aangevuld met *Einde ondersteuning* uit het Beheermodel, omdat die eenvoudig zijn. Intern onderscheidt Logius subfasen, zodat de beheerinzet per fase te sturen is.

| Status (naar buiten) | Subfase (intern)                       | Code    |
| :------------------- | :------------------------------------- | :------ |
| In Onderzoek         | Verkenning (BOMOS 1) · Pilot (BOMOS 2) | 1a · 1b |
| In Gebruik           | Groei (BOMOS 3) · Volwassen (BOMOS 4)  | 2a · 2b |
| Uit te faseren       | Uitfasering (BOMOS 5)                  | 3       |
| Einde ondersteuning  | Eigen eindstatus Digikoppeling         | 4       |

**Levenscyclusmatrix** (correctie op de matrix in §7 van de toekomstvisie)

| Status              | Ondersteuning door Logius                                                            | Wat mag                                                                                                                                                                | Voorbeelden                                          |
| :------------------ | :----------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------- |
| In Onderzoek        | Community, sandbox en pilots; geen SLA                                               | Verkennen en pilots; geen verplichting, wel ondersteuning en aandacht                                                                                                  | GraphQL, AMQP, MQTT, MCP; eDelivery tot Plateau 1    |
| In Gebruik          | Volledig beheer en doorontwikkeling, compliance-toetsing, implementatieondersteuning | Verplichte inhoud van Digikoppeling (pas-toe-of-leg-uit) voor het vastgestelde toepassingsgebied                                                                       | REST-API-profiel; eDelivery (ebMS3/AS4) na Plateau 1 |
| Uit te faseren      | Alleen beveiligings- en kritieke correcties tot *einde ondersteuning*                | Geen nieuwe implementaties, bestaand gebruik tot *einde gebruik*                                                                                                       | WUS, ebMS2                                           |
| Einde ondersteuning | Geen                                                                                 | Vanaf de datum *einde ondersteuning* valt de standaard niet meer binnen de GDI-governance en -financiering. Gebruik is dan voor eigen rekening en verantwoordelijkheid | Nog geen                                             |

## 4. Wie doet wat in elke fase

| Fase                      | Wat geldt                                                                                                                                                                                                                                                                               | Logius                                                                                                                                                                     | TO, PTGU en PGDI                                                                                                                                                              | Aangesloten organisaties en leveranciers                                                                                                                            | Voorbeeld                           |
| :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :---------------------------------- |
| **1a Verkenning**         | Geen verplichting, geen SLA, geen garantie op opname                                                                                                                                                                                                                                    | Legt use cases vast en toetst aan het afwegingskader (LCM-04) en de criteria voor open standaarden                                                                         | TO besluit over de start van de verkenning en over de overgang naar een pilot. Pilots die buiten het TO zijn gestart, kunnen hier als use case worden ingebracht              | Dragen use cases en ervaring aan; zetten de standaard niet in productie. Ook partijen buiten de aangesloten organisaties en leveranciers kunnen use cases aandragen | MCP, GraphQL                        |
| **1b Pilot**              | Alleen pilotgebruik, met afspraken over beëindiging; conceptprofiel versie 0.x. Een pilot in productie mag, met beperkte scope, een einddatum en registratie; dat is een erkende afwijking zonder consequenties uit LCM-06. Uiterlijk 18 maanden na de start volgt het go/no-go-besluit | Levert conceptprofiel, sandbox en documentatie (LCM-05) en evalueert de pilot                                                                                              | TO stelt voor, PTGU adviseert, PGDI besluit go/no-go over opname. Wordt de standaard verplicht (pas-toe-of-leg-uit), dan toetst het Forum Standaardisatie en besluit het OBDO | Voeren de pilot uit en leveren een evaluatie. Brengt een externe partij een pilot in, dan is die pilot het vertrekpunt                                              | AMQP, MQTT; eDelivery tot Plateau 1 |
| **2a Groei**              | Verplicht binnen het toepassingsgebied; profiel 1.0 of hoger; SemVer en N/N-1 gelden                                                                                                                                                                                                    | Zet zwaar in op implementatieondersteuning, compliance-voorziening, communicatie en adoptiemonitoring                                                                      | TO volgt de adoptie en stelt aanpassing van het toepassingsgebied voor; een wijziging van het functioneel toepassingsgebied loopt via Forum Standaardisatie en OBDO           | Bouwen nieuwe koppelingen binnen het toepassingsgebied op deze standaard; leveranciers nemen hem op in hun producten                                                | eDelivery na Plateau 1              |
| **2b Volwassen**          | Stabiliteit gaat voor; alleen gecontroleerde doorontwikkeling                                                                                                                                                                                                                           | Bewaakt kwaliteit en wijzigingen; toetst periodiek of de standaard nog onderscheidend is                                                                                   | TO keurt majorversies goed, de PGDI bekrachtigt; TO houdt een jaarlijkse LCM-review                                                                                           | Blijven bij op versie N; migreren binnen de sunset van N-1                                                                                                          | REST-API-profiel                    |
| **3 Uitfasering**         | Geen nieuwe implementaties; opvolger en datums *einde ondersteuning* en *einde gebruik* staan vast                                                                                                                                                                                      | Levert tot *einde ondersteuning* alleen beveiligings- en kritieke correcties; publiceert een migratiehandreiking; registreert afwijkingen in een inzichtelijke registratie | TO stelt opvolger en datums voor, PGDI stelt ze vast; TO beoordeelt afwijkingsverzoeken en voortgang                                                                          | Maken een migratieplan en voeren het uit vóór *einde gebruik*; wijken alleen tijdelijk en gemotiveerd af                                                            | WUS, ebMS2                          |
| **4 Einde ondersteuning** | Geen ondersteuning; gebruik voor eigen rekening en risico tot *einde gebruik*, daarna niet meer toegestaan                                                                                                                                                                              | Archiveert compliance-voorziening en documentatie; beëindigt certificaten en registraties                                                                                  | PGDI stelt formeel vast dat de standaard de status *Einde ondersteuning* heeft                                                                                                | Hebben de koppeling uiterlijk op *einde gebruik* vervangen of uitgeschakeld                                                                                         | Nog geen                            |

> [!tip] Ruimte voor innovatie
> Spelregels maken vernieuwing mogelijk zonder dat de toolbox ongecontroleerd groeit.
> - Elke organisatie kan een kandidaat-standaard aandragen; het TO bespreekt de use case in het eerstvolgende overleg.
> - Een pilot in productie (1b) mag, met beperkte scope, een einddatum en registratie, zonder consequenties uit LCM-06.
> - Logius levert in de pilotfase een conceptprofiel en een sandbox (LCM-05).
> - Uiterlijk 18 maanden na de start volgt het go/no-go-besluit. De uitkomst wordt gepubliceerd, ook bij een no-go, zodat anderen van de ervaring leren.

## 5. De zes principes

De volledige uitwerking in NORA-format (stelling, rationale, implicaties per laag, relatie met NORA) staat in bijlage A. LCM-02 en LCM-03 leggen grotendeels bestaande praktijk vast: het Digikoppeling Beheermodel werkt al met versienummering op basis van SemVer (§9.1) en met maximaal twee opeenvolgende releases met de status *In Gebruik* (§4.3.3). Nieuw is de sunset voor N-1.

| ID     | Principe                                                                                 | Kern                                                                                                                                                                                     | Wat het oplost                                                                  |
| :----- | :--------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------ |
| LCM-01 | Elke koppelvlakstandaard doorloopt een voorspelbare levenscyclus                         | Eén status per standaard. De PGDI stelt statuswijzigingen vast op voorstel van het TO, met vooraf gepubliceerde datums. Uitfaseringstermijnen voor een hele standaard volgen per besluit | Verouderde standaarden blijven niet zonder perspectief bestaan                  |
| LCM-02 | Per profiel maximaal twee majorversies (N en N-1)                                        | Na een nieuwe majorversie krijgt N-1 een vooraf vastgestelde sunset (richtwaarde 24 maanden, af te spreken met het TO)                                                                   | Geen onbeperkt aantal versies naast elkaar                                      |
| LCM-03 | Profielen volgen Semantic Versioning                                                     | MINOR en PATCH zijn altijd achterwaarts compatibel; een profiel pint de internationale standaard vast op één versie                                                                      | Uit het versienummer blijkt direct de migratie-impact                           |
| LCM-04 | Toelating alleen bij een onderscheidend functioneel profiel (doel- of toepassingsgebied) | Een nieuwe standaard komt er alleen bij met een aantoonbaar eigen functie, als opvolger, of als de wet het verplicht                                                                     | Geen overlap zoals nu tussen WUS en REST-API                                    |
| LCM-05 | Logius verlaagt de instapdrempel met publieke hulpmiddelen                               | Voor elke standaard *In Gebruik*: specificatie, referentie-implementatie, validatie en sandbox; EU-componenten hergebruiken waar dat kan                                                 | Lagere kosten om aan te sluiten, vooral voor kleinere organisaties en bedrijven |
| LCM-06 | Afwijken is tijdelijk, expliciet en kent consequenties                                   | Afwijken mag alleen met een einddatum en migratieplan; de extra inspanning ligt bij wie afwijkt                                                                                          | Uitfasering schuift niet eindeloos op                                           |

> [!note] NB
> LCM-02 is lastig uit te voeren. Het vraagt een toezichthouder met mandaat: organisaties maken een eigen afweging van kosten en capaciteit, en die individuele belangen wegen vaak zwaarder dan de collectieve meerwaarde.
>
> LCM-04: indien het een opvolger betreft, dan geldt LCM-01. De voorgaande standaard moet een levensfase opschuiven. Dit betekent dat er wellicht nog een principe rondom doel- en toepassingsgebieden geformuleerd moet worden. Ook is nog discussie nodig over wanneer standaarden elkaar vervangen en hoe dat wordt vastgelegd. Het doel: één standaard per toepassingsgebied, zodat de keuze altijd duidelijk is.

> [!question] Bespreekpunt voor het TO: de sunset
> De sunset voor N-1 (LCM-02) is een nieuwe afspraak die we samen met het TO maken. 24 maanden is een richtwaarde om het gesprek te starten. Vraag aan het TO: welke termijn is haalbaar, ook voor organisaties die afhankelijk zijn van de releasecyclus van hun leverancier?

**Eerste toets van de kandidaten aan LCM-04** (ter bespreking; de definitieve toets volgt per kandidaat in de verkenning)

| Kandidaat             | Architectuurstijl                                   | Overlap                                                                      | Verwachte uitkomst LCM-04                                                                                  |
| :-------------------- | :-------------------------------------------------- | :--------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------- |
| eDelivery (ebMS3/AS4) | Message-georiënteerd                                | Vervangt ebMS2                                                               | Toelaatbaar als opvolger (b)                                                                               |
| AMQP                  | Event- en message-georiënteerd (brokered messaging) | MQTT; eDelivery voor berichten; afstemmen met NL GOV profile for CloudEvents | Toelaatbaar met een scherp toepassingsgebied, bijvoorbeeld asynchrone eventdistributie tussen organisaties |
| MQTT                  | Event-georiënteerd (lichtgewicht publish/subscribe) | AMQP                                                                         | Alleen met een eigen toepassingsgebied naast AMQP, bijvoorbeeld sensor- en IoT-data; anders één van beide  |
| GraphQL               | Resource-georiënteerd (flexibele bevraging)         | REST-API-profiel                                                             | Alleen bij een aantoonbaar eigen functie die het REST-API-profiel niet biedt; anders niet                  |
| MCP                   | Communicatie met AI-modellen en agents              | Draait op HTTP; geen bestaande standaard dekt deze functie                   | Kansrijk op eigen functie (a), mits het profiel authenticatie en de Digikoppeling-beveiligingseisen regelt |

Na de uitfasering van WUS dekt het REST-API-profiel ook de service-georiënteerde stijl.

## 6. Wat er verandert ten opzichte van nu

De vijf veranderingen met de meeste impact voor aangesloten organisaties staan hieronder. De volledige vergelijking op tien punten staat in bijlage B.

| Aspect       | Nu                                                                                                                                    | Straks                                                                                                        | Wat dit in de praktijk betekent                                                                                |
| :----------- | :------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------- |
| Statussen    | Digikoppeling kent statussen per release (Beheermodel, §4.4), maar niet voor de levenscyclus van een hele standaard                   | Vier statussen met datums                                                                                     | **Duidelijk handelingsperspectief:** per standaard zie je of je erop mag bouwen, moet migreren of moet stoppen |
| Uitfasering  | WUS en ebMS2 worden niet doorontwikkeld, maar zijn formeel onderdeel van Digikoppeling                                                | *Uit te faseren* met opvolger en datums                                                                       | **Voorspelbaar vernieuwen:** organisaties krijgen een harde migratieopgave met een tijdpad                     |
| Versiebeheer | SemVer-nummering en maximaal twee releases *In Gebruik* (Beheermodel, §9.1 en §4.3.3); geen vaste termijn voor het uitfaseren van N-1 | SemVer als principe, N/N-1, een vooraf vastgestelde sunset (richtwaarde 24 maanden, af te spreken met het TO) | **Interoperabiliteit:** het versienummer vertelt wat een update kost                                           |
| Toelating    | Geen kandidaat-status of toelatingscriteria                                                                                           | Afwegingskader en route verkenning → pilot → opname                                                           | **Afwegingskader:** nieuwe standaarden komen gecontroleerd binnen                                              |
| Afwijken     | Pas-toe-of-leg-uit op Digikoppeling als geheel                                                                                        | Daarnaast een geregistreerde afwijking per standaard, met einddatum en migratieplan                           | **Tijdgebonden afwijken:** afwijken wordt een tijdelijke uitzondering                                          |

> [!question] Vraag aan het TO: registratie van afwijkingen
> Kan de registratie van afwijkingen aanhaken bij de bestaande pas-toe-of-leg-uitverantwoording van organisaties, in plaats van een nieuw register bij Logius? Dan wordt Logius niet zowel beheerder als handhaver.

## 7. De sterkste tegenargumenten

**"Dit is (te) veel governance voor een kleine beheerorganisatie."** Zes principes, zes fasen en een afwijkingenregister kosten vergadertijd van TO, PTGU en PGDI en capaciteit van Logius.

Onderbouwing: de subfasen zijn intern en vragen geen extra besluiten. Er wordt alleen besloten bij een statusovergang, en die besluiten (opname of uitfasering van een koppelvlakstandaard) neemt de PGDI nu ook al, alleen zonder spelregels. Begin met één jaarlijkse LCM-review voor alle standaarden samen. Er blijft een risico: houdt Logius het afwijkingenregister niet bij, dan bestaat LCM-06 alleen op papier.

**"24 maanden is te kort voor organisaties die van leveranciers afhangen."** Gemeenten en kleinere uitvoerders volgen de releasecycli van hun leveranciers. Is de sunset te kort, dan wordt afwijken de norm en verliest LCM-06 zijn kracht.

Onderbouwing: de 24 maanden zijn een richtwaarde en gelden alleen voor versies van een profiel. Voor het uitfaseren van een hele standaard stelt de PGDI op voorstel van het TO per geval een termijn vast. Vraag leveranciers vóór de vaststelling hoe lang een majormigratie in de praktijk duurt.

**"Comply or pay jaagt organisaties weg van Digikoppeling."** Wie moet betalen voor verlengde ondersteuning, kan ervoor kiezen om buiten Digikoppeling om bilateraal te koppelen. Daarom is doorberekenen een besluitpunt en geen principe. LCM-06 werkt ook zonder doorberekening: via registratie, een einddatum en rapportage aan TO en PTGU.

**"Uitfasering verschuift de kosten naar de aangesloten organisaties."** De vermeden kosten vallen bij Logius, de migratiekosten bij gemeenten, uitvoerders en hun leveranciers.

Onderbouwing: een migratie kost één keer geld, dubbel beheer elk jaar, ook bij aangesloten organisaties die twee koppelvlakken in de lucht houden. LCM-05 verlaagt de drempel met publieke hulpmiddelen, en de PGDI stelt de termijnen per standaard vast. Logius doet hetzelfde huiswerk: ook Logius-voorzieningen die ebMS2 gebruiken, zoals Digilevering en Digipoort, krijgen een migratiepad.

## 8. Hoe meten we de impact van deze maatregelen?

Meet het effect aan vermeden kosten, niet aan het aantal standaarden in de toolbox of het aantal aangesloten organisaties. De laatste twee zijn vanity metrics en zeggen niets over de effectiviteit. Voorstel voor KPI's om op te sturen:

- de jaarlijkse beheer- en compliancekosten per ondersteunde standaard of profielversie bij Logius, en het bedrag dat vrijkomt bij elke uitfasering
- het aantal standaarden en profielversies dat Logius naast elkaar ondersteunt, met de compliance-voorzieningen die daarbij horen, afgezet tegen de afspraken uit LCM-01, LCM-02 en LCM-04
- het aantal open afwijkingen en hoe lang ze gemiddeld lopen (vooral ook letten op afwijkingen zonder concrete afspraken)
- het aandeel koppelingen op standaarden met de status *Uit te faseren*, afgezet tegen hun datum *einde gebruik*

Logius maakt bij de vaststelling een nulmeting, zodat de PGDI het effect jaarlijks kan volgen.

## 9. Doorwerking in het Digikoppeling Beheermodel

Deze notitie is in feite een wijzigingsvoorstel voor het Digikoppeling Beheermodel. De releasestatussen en de besluitroute uit het Beheermodel blijven gelden; de LCM-principes voegen er afspraken voor een koppelvlakstandaard als geheel aan toe.

| Beheermodel             | Nu                                                                                                                    | Wijziging                                                                                                                                   |
| :---------------------- | :-------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------ |
| §4.3.3 Releaseprincipes | Nieuwe releases dwingen bestaande implementaties niet tot migratie; maximaal twee opeenvolgende releases *In Gebruik* | Blijft, met toevoeging: na een nieuwe majorversie krijgt N-1 een vooraf vastgestelde sunset (LCM-02). Na de sunset is migratie naar N nodig |
| §4.4 Statussen          | In Ontwikkeling, In Gebruik, Einde Ondersteuning en Teruggetrokken, per release                                       | Blijven voor releases. Nieuw: vier statussen per koppelvlakstandaard (§3) met de datums *einde ondersteuning* en *einde gebruik* (LCM-01)   |
| §9.1 Versienummering    | Gebaseerd op SemVer                                                                                                   | Blijft. LCM-03 legt vast dat een profiel de onderliggende internationale standaard op één versie vastpint                                   |
| (nieuw)                 | Geen toelatingscriteria en geen afwijking per standaard                                                               | Nieuw onderdeel: toelating van koppelvlakstandaarden (LCM-04), publieke hulpmiddelen (LCM-05) en tijdgebonden afwijken (LCM-06)             |

## 10. Besluitvoorstellen

Het TO wordt gevraagd dit voorstel vast te stellen en via de PTGU ter besluitvorming voor te leggen aan de PGDI.

1. **Vaststellen LCM-principes.** Besluitvoorstel: stel de vier statussen (§3) en LCM-01 tot en met LCM-06 (bijlage A) vast als wijziging van het Digikoppeling Beheermodel (§9). De termijn van de sunset (LCM-02) is een bespreekpunt; als richtwaarde stellen we 24 maanden voor.
2. **Fasering en naamgeving.** Besluitvoorstel: hanteer vier externe statussen (*In Onderzoek*, *In Gebruik*, *Uit te faseren*, *Einde ondersteuning*) met interne BOMOS-subfasen (advies, §3), in plaats van een volledige fasering van 5 + 1.
3. **Positie Grote Berichten.** Het stuurbericht loopt nu via WUS of ebMS2, dus het uitfaseren van die twee raakt ook Grote Berichten. Besluitvoorstel: bepaal hoe Grote Berichten aansluit op REST-API en/of eDelivery, en welke status het krijgt in §5.6 van de toekomstvisie.
4. **Kosten doorberekenen bij afwijking (LCM-06).** Besluitvoorstel: LCM-06 geldt zonder doorberekening, via registratie, een einddatum en rapportage. Logius en de opdrachtgever (BZK) zoeken uit of "comply or pay" juridisch en financieel past binnen de bekostiging van Logius, en wie dan besluit en int. Zij leggen de uitkomst voor aan de PGDI.
5. **Definitieve termijnen voor WUS en ebMS2.** Besluitvoorstel: het TO stelt de datums *einde ondersteuning* en *einde gebruik* voor en de PGDI stelt ze vast (Plateau 3 van het transitiepad in de toekomstvisie).
6. **Toetsingskader voor kandidaten.** Besluitvoorstel: toets kandidaten als MCP en GraphQL aan de criteria voor open standaarden van Forum Standaardisatie, voordat ze de status *In Gebruik* krijgen. De eerste toets aan LCM-04 staat in §5.
7. **Doorwerking in de toekomstvisie.** Besluitvoorstel: pas de matrix (§7) en de BOMOS-toelichting (§8) van de toekomstvisie aan op deze notitie.
8. **Meetset.** Besluitvoorstel: stel de meetset uit §8 vast, inclusief een nulmeting, en spreek af dat Logius er jaarlijks over rapporteert aan de PTGU en de PGDI.

---

## Bijlage A. De principes in NORA-format

Alle principes zijn afgeleide architectuurprincipes binnen het domein Gegevensuitwisseling, met status *Concept*. Ze dragen bij aan NAP08 *Standaardiseer waar mogelijk*.

### LCM-01 Elke koppelvlakstandaard doorloopt een voorspelbare levenscyclus

**Stelling.** Elke koppelvlakstandaard binnen Digikoppeling heeft op elk moment precies één vastgestelde status (*In Onderzoek*, *In Gebruik*, *Uit te faseren* of *Einde ondersteuning*). De PGDI stelt statuswijzigingen vast op voorstel van het TO en na advies van de PTGU, volgens het afwegingskader, met vooraf gepubliceerde datums voor *einde ondersteuning* en *einde gebruik*.

**Rationale.**
- Gebruikers en leveranciers hebben zekerheid nodig om investeringen te plannen. Een vast patroon maakt keuzes en termijnen voorspelbaar.
- De LCM-regels zijn nu niet vastgelegd (toekomstvisie, argument 4.1). Daardoor blijven WUS en ebMS2 te lang zonder duidelijk perspectief.
- Door de statussen af te leiden van de BOMOS-levenscyclus sluit Digikoppeling aan op de gangbare werkwijze voor het beheer van open standaarden bij de overheid.

**Implicaties.**
- *Grondslagen en organisatie:* de PGDI stelt statuswijzigingen formeel vast; het TO bereidt ze voor en de PTGU adviseert. Logius publiceert het statusoverzicht met datums.
- *Grondslagen:* wordt een standaard verplicht (pas-toe-of-leg-uit) of verandert het functioneel toepassingsgebied, dan toetst het Forum Standaardisatie en besluit het OBDO (Beheermodel, §4.3.3).
- *Organisatie:* bij de status *Uit te faseren* stelt de PGDI tegelijk een opvolger, een datum *einde ondersteuning* en een datum *einde gebruik* vast. Logius maakt ze bekend.
- *Informatie en applicatie:* aangesloten organisaties en leveranciers nemen statussen en datums op in hun eigen lifecycle- en portfolioplanning.
- De PGDI bepaalt de uitfaseringstermijn voor een hele standaard per besluit. De versie-sunset uit LCM-02 geldt daarvoor niet.

**Relatie met NORA.** Kwaliteitsdoelen Toekomstbestendig, Transparant, Doelmatig · NAP08

### LCM-02 Per profiel maximaal twee majorversies (N en N-1)

**Stelling.** Van elk Digikoppeling-profiel ondersteunt Logius ten hoogste twee majorversies tegelijk: de actuele versie (N) en de voorgaande (N-1). Na publicatie van een nieuwe majorversie krijgt N-1 een vooraf vastgestelde sunset. Als richtwaarde stellen we 24 maanden voor; de definitieve termijn spreken we af met het TO.

**Rationale.**
- Meer versies naast elkaar verhogen de beheerlast, de testinspanning en het risico op interoperabiliteitsproblemen.
- Een begrensde en vooraf bekende sunset geeft organisaties genoeg tijd om te migreren, zonder dat versies onbeperkt blijven bestaan.
- Het Beheermodel staat al maximaal twee opeenvolgende releases *In Gebruik* toe (§4.3.3). Nieuw is de sunset: die wijzigt het releaseprincipe dat nieuwe releases bestaande implementaties niet tot migratie dwingen (zie §9).

**Implicaties.**
- *Organisatie:* Logius publiceert bij elke nieuwe majorversie de einddatum van N-1. Versie N-2 krijgt geen ondersteuning meer.
- *Applicatie:* aangesloten organisaties plannen hun migratie naar N binnen de sunset.
- *Infrastructuur:* compliance-voorzieningen ondersteunen tijdens de sunset zowel N als N-1.
- Dit principe gaat over versies van een profiel. Het uitfaseren van een hele koppelvlakstandaard valt onder LCM-01.

**Relatie met NORA.** Kwaliteitsdoelen Doelmatig, Veilig, Toekomstbestendig · NAP08

### LCM-03 Profielen volgen Semantic Versioning

**Stelling.** Logius versioneert Digikoppeling-profielen volgens Semantic Versioning 2.0.0 (MAJOR.MINOR.PATCH). MINOR- en PATCH-wijzigingen zijn altijd achterwaarts compatibel. Alleen een MAJOR-wijziging mag niet-compatibele wijzigingen bevatten. Een profiel pint de onderliggende internationale standaard vast op één versie.

**Rationale.**
- Uit het versienummer moet direct blijken of een wijziging gevolgen heeft voor bestaande koppelingen.
- Het Beheermodel baseert de versienummering al op SemVer (§9.1), bijvoorbeeld Grote Berichten 3.8.1. Dit principe legt die praktijk vast als architectuurprincipe.
- Externe organisaties versioneren internationale standaarden (AS4, AMQP, MQTT). Door ze vast te pinnen in het profiel volgen gebruikers alleen de Digikoppeling-versie.

**Implicaties.**
- *Organisatie:* Logius classificeert elke wijziging vooraf als MAJOR, MINOR of PATCH.
- *Applicatie:* implementaties van versie X.y blijven werken met elke latere versie X.z.
- Een wijziging in een onderliggende internationale standaard leidt tot een nieuwe profielversie. De compatibiliteit bepaalt of die MAJOR of MINOR is.

**Relatie met NORA.** Kwaliteitsdoelen Transparant, Toekomstbestendig, Doelmatig · NAP08

### LCM-04 Toelating alleen bij een onderscheidend functioneel profiel (doel- of toepassingsgebied)

**Stelling.** De PGDI voegt op voorstel van het TO een koppelvlakstandaard alleen aan de toolbox toe als die (a) voor een specifieke toepassing of architectuurstijl aantoonbaar functionaliteit biedt die de bestaande standaarden niet bieden, (b) een uit te faseren standaard opvolgt, of (c) wettelijk verplicht wordt.

**Rationale.**
- Digikoppeling is een gereedschapskist (toekomstvisie, §5.4): verschillende architectuurstijlen vragen om verschillende standaarden.
- Functionele overlap, zoals nu tussen WUS en REST-API, leidt tot versnippering, dubbele beheerkosten en minder interoperabiliteit.

**Implicaties.**
- *Organisatie:* Logius toetst een kandidaat aan het afwegingskader (toekomstvisie, §5.5): onderscheidende functionaliteit, open standaard, ondersteuning door leveranciers, voldoende vraag en geen onnodige overlap.
- *Organisatie:* elke standaard *In Gebruik* heeft een vastgelegd toepassingsgebied (architectuurstijl en use cases).
- *Informatie en applicatie:* architecten kiezen een standaard op basis van dat toepassingsgebied, niet op voorkeur.
- Een eerste toets van de huidige kandidaten staat in §5.

**Relatie met NORA.** Kwaliteitsdoelen Doeltreffend, Doelmatig, Toekomstbestendig · NAP08 ("maak specifiek waar het moet")

### LCM-05 Logius verlaagt de instapdrempel met publieke hulpmiddelen

**Stelling.** Voor elke standaard *In Gebruik* stelt Logius openbaar toegankelijke hulpmiddelen beschikbaar: specificaties, referentie-implementaties of verwijzingen daarnaar, validatie- en compliance-voorzieningen en een test- of sandboxomgeving. Logius levert ze zelf, laat ze leveren door een aangewezen partij, of verwijst naar een publiek beschikbaar bouwblok.

**Rationale.**
- Lage implementatiekosten versnellen de adoptie, ook bij kleinere overheidsorganisaties en, met de uitbreiding naar G2B, bij bedrijven.
- Digikoppeling heeft al compliance-voorzieningen voor WUS, ebMS2 en Grote Berichten. Voor eDelivery biedt de EU open-sourcecomponenten, compliance-tooling en documentatie die Logius kan hergebruiken (toekomstvisie, argument 5b.2). OpenFSC is nog zo'n voorbeeld dat partijen moet helpen bij de migratie en adoptie.

**Implicaties.**
- *Applicatie en infrastructuur:* bij toelating (LCM-04) stelt het TO voor welke hulpmiddelen er moeten zijn voordat de status *In Gebruik* ingaat.
- *Organisatie:* een standaard krijgt pas de status *In Gebruik* als de PGDI de financiering van deze hulpmiddelen heeft gedekt. Zo groeit de toolbox niet sneller dan het beheer kan dragen.
- *Organisatie:* Logius hergebruikt bestaande (EU-)voorzieningen waar dat kan, in plaats van ze zelf te bouwen.
- *Organisatie:* de hulpmiddelen volgen de versiecyclus van het profiel (LCM-02 en LCM-03).

**Relatie met NORA.** Kwaliteitsdoelen Toegankelijk, Doelmatig, Ontvankelijk · NAP08

### LCM-06 Afwijken is tijdelijk, expliciet en kent consequenties

**Stelling.** Een organisatie mag een standaard of versie buiten de vastgestelde termijnen alleen gebruiken op basis van een vastgelegde en gemotiveerde afwijking (leg-uit), met een einddatum en een migratieplan. De extra inspanning die dat vraagt, zoals verlengde ondersteuning, ligt primair bij de organisatie die afwijkt.

**Rationale.**
- Zonder consequenties schuift uitfasering op en blijven verouderde standaarden bestaan. Dat ondermijnt LCM-01 en LCM-02 en brengt beveiligingsrisico's mee.
- Het principe sluit aan op het bestaande pas-toe-of-leg-uitregime (*comply or explain*) en voegt een tijdgrens en een migratieverplichting toe.

**Implicaties.**
- *Grondslagen en organisatie:* Logius registreert en volgt afwijkingen en rapporteert er periodiek over aan TO en PTGU.
- *Organisatie:* Logius accepteert geen afwijking zonder einddatum of migratieplan.
- *Organisatie:* een pilot in productie (subfase 1b) met beperkte scope, een einddatum en registratie is een erkende afwijking; de consequenties van dit principe gelden daar niet.
- *Organisatie:* of de kosten van verlengde ondersteuning echt worden doorberekend ("comply or pay"), is een beleidskeuze waarvoor de opdrachtgever (BZK) en de PGDI een bekostigingsbesluit nemen (besluitpunt 4).

**Relatie met NORA.** Kwaliteitsdoelen Transparant, Veilig, Doelmatig · NAP08

## Bijlage B. Volledige vergelijking met de huidige opzet

| Aspect                 | Nu                                                                                                                                      | Straks                                                                                                                  | Wat verandert er in de praktijk                                                                                            |
| :--------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| Scope                  | Overheid-overheid (G2G); verplicht bij uitwisseling met GDI-voorzieningen of sectoroverstijgend, als tweezijdige authenticatie nodig is | G2G en overheid-bedrijf (G2B); gesloten en open diensten                                                                | Bedrijven krijgen één uniform mechanisme; open data kan via Digikoppeling als betrouwbaarheid en verantwoording nodig zijn |
| Opbouw                 | Vaste set: REST-API, WUS, ebMS2, Grote Berichten                                                                                        | Toolbox per architectuurstijl                                                                                           | De keuze volgt het toepassingsgebied, niet wat historisch beschikbaar is                                                   |
| Statussen              | Statussen per release (Beheermodel, §4.4), zonder gevolgen voor de levenscyclus van een hele standaard                                  | Vier statussen met BOMOS-subfasen                                                                                       | Per standaard zichtbaar: bouwen, migreren of stoppen                                                                       |
| LCM-regels             | Niet vastgelegd (argument 4.1)                                                                                                          | LCM-01 t/m LCM-06                                                                                                       | Statuswijzigingen worden voorspelbaar en besluitbaar                                                                       |
| Toelating              | Geen kandidaat-status of criteria                                                                                                       | Afwegingskader en LCM-04; verkenning → pilot → opname                                                                   | Nieuwe standaarden komen gecontroleerd binnen                                                                              |
| Uitfasering            | WUS en ebMS2 niet doorontwikkeld, wel formeel onderdeel; overlap WUS en REST-API                                                        | *Uit te faseren* met opvolger en datums                                                                                 | Harde migratieopgave met tijdpad                                                                                           |
| Versiebeheer           | SemVer-nummering en maximaal twee releases *In Gebruik* (Beheermodel); geen vaste termijn voor N-1                                      | SemVer als principe, N/N-1, sunset met richtwaarde 24 maanden                                                           | Versienummer toont de migratie-impact                                                                                      |
| Ondersteuning          | Compliance-voorzieningen voor WUS, ebMS2 en Grote Berichten                                                                             | Per standaard *In Gebruik*: specificatie, referentie-implementatie, validatie en sandbox; EU-componenten voor eDelivery | Lagere instapdrempel, vooral voor bedrijven en kleinere organisaties                                                       |
| Afwijken               | Pas-toe-of-leg-uit op Digikoppeling als geheel                                                                                          | Daarnaast een tijdgebonden, geregistreerde afwijking per standaard                                                      | Afwijken wordt een tijdelijke uitzondering                                                                                 |
| Centrale voorzieningen | OIN-register en CPA-register (ebMS2)                                                                                                    | Daarnaast SMP/SML-directory voor eDelivery (Plateau 2)                                                                  | Nieuwe centrale voorziening; het CPA-register vervalt op termijn met ebMS2                                                 |

## Bijlage C. Bronnen

- Forum Standaardisatie (2012). *BOMOS2i*, levenscyclusfasen van een standaard. https://forumstandaardisatie.nl/sites/default/files/FS/2012/0904/FS-20120904.06B-BOMOS2i.pdf
- Logius. *BOMOS Fundament* en *BOMOS Verdieping*. https://gitdocumentatie.logius.nl/publicatie/bomos/fundament/ · https://gitdocumentatie.logius.nl/publicatie/bomos/verdieping/
- Logius. *BOMOS voorbeeld-beheermodel* (§1.3, de vijf levenscyclusfasen; gecontroleerd 11-11-2026). https://logius-standaarden.github.io/BOMOS-voorbeeld-beheermodel/
- Logius. *Digikoppeling Beheermodel* 1.8, vastgestelde versie van 23-09-2023 (statussen, besluitroute, releaseprincipes, versienummering, compliance-voorzieningen). https://gitdocumentatie.logius.nl/publicatie/dk/beheer/Digikoppeling-Beheermodel.pdf
- Logius. *Digikoppeling Koppelvlakstandaard Grote Berichten 3.8.1*. https://gitdocumentatie.logius.nl/publicatie/dk/gb/Digikoppeling-Koppelvlakstandaard-GB.pdf
- NORA Online. *Standaardiseer waar mogelijk* (NAP08). https://www.noraonline.nl/wiki/Standaardiseer_waar_mogelijk
- NORA Online. *Alle implicaties gerangschikt per architectuurprincipe*. https://www.noraonline.nl/wiki/Alle_implicaties_gerangschikt_per_architectuurprincipe
- Semantic Versioning 2.0.0. https://semver.org/spec/v2.0.0.html
- Logius. *Toekomstvisie Digikoppeling* (eerder als conceptstuk *Toekomstvisie Digikoppeling & Life Cycle Management*, 01-11-2026). Verwijzingen naar de toekomstvisie in deze notitie verwijzen naar dit document. https://github.com/Logius-standaarden/Digikoppeling-Toekomstvisie/blob/main/Toekomstvisie_Digikoppeling.md
- Bronstuk (concept, niet gepubliceerd): *LCM-principes & Toolbox* (28-10-2026).

> [!question] Betere onderbouwing uitfaseringskader mogelijk
> Openbare cijfers over de doorlooptijd van eerdere migraties binnen Digikoppeling en over de beheerkosten per koppelvlakstandaard zijn nog niet toegevoegd aan deze notitie. Zijn deze cijfers beschikbaar, dan kunnen we hiermee het uitfaseringskader beter onderbouwen.
