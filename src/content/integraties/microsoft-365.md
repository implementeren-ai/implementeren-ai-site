---
title: "Claude koppelen aan Microsoft 365"
titleTag: "Claude koppelen aan Microsoft 365: de officiële connector"
metaDescription: "Zo zet je de Microsoft 365 connector van Claude aan: Entra-toestemming, wat Claude per app leest en schrijft, en wat er met je data gebeurt."
h1: "Claude koppelen aan Microsoft 365: de officiële connector voor Outlook, SharePoint en Teams"
targetKeywords:
  - claude koppelen aan microsoft 365
  - claude microsoft 365 connector
  - microsoft 365 connector
  - claude outlook koppelen
  - claude sharepoint
  - claude in copilot
wordCountTarget: 1650
priority: 2
tier: 3
cases:
  - copilot-studio-agent
  - sdr-sales-agent
internalLinks:
  - /compliance/dpia-stappenplan
  - /integraties
  - /prijs/pro-vs-team-vs-enterprise
  - /compliance/anthropic-dpa
  - /compliance/eu-hosting
  - /compliance/zero-data-retention
  - /compliance/is-claude-veilig
  - /vergelijken/claude-vs-copilot
  - /cases/copilot-studio-agent
  - /cases/sdr-sales-agent
  - /claude-in-30-dagen
schemaTypes:
  - Article
  - FAQPage
  - BreadcrumbList
author: camiel
competitors:
  - support.claude.com
  - learn.microsoft.com
  - marketplace.microsoft.com
status: published
publishDate: 2026-11-09
updatedDate: 2026-12-30
changelogLine: null
reviewedBy: "Camiel Wits"
reviewedDate: 2026-11-09
disclaimer: null
kortAntwoord: "Claude heeft een officiële Microsoft 365 connector van Anthropic. Die leest Outlook-mail, agenda, SharePoint, OneDrive en Teams, altijd met de rechten van de ingelogde gebruiker. Voor een werkaccount in een Microsoft Entra-tenant geeft een Global Administrator eenmalig toestemming; op Free, Pro, Max en Ultra kan ook een persoonlijk account. De beheerder bepaalt of Claude ook mag schrijven, zoals mail versturen."
bronnen:
  - titel: "Claude Help Center, Set up the Microsoft 365 connector"
    url: "https://support.claude.com/en/articles/12542951-set-up-the-microsoft-365-connector"
    geraadpleegd: "2026-12-30"
  - titel: "Claude Help Center, Microsoft 365 connector security guide"
    url: "https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide"
    geraadpleegd: "2026-12-30"
  - titel: "Microsoft Learn, Claude models from Anthropic in Microsoft Online Services (bijgewerkt 23 december 2026)"
    url: "https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor"
    geraadpleegd: "2026-12-30"
  - titel: "Microsoft Learn, Copilot in Microsoft 365 apps with Anthropic models (bijgewerkt 12 december 2026)"
    url: "https://learn.microsoft.com/en-us/copilot/implement/copilot-anthropic-apps"
    geraadpleegd: "2026-12-30"
faq:
  - question: "Heeft Claude een officiële Microsoft 365 connector?"
    answer: "Ja. Anthropic levert zelf een Microsoft 365 connector voor Claude. Die werkt op Free, Pro, Max, Ultra, Team en Enterprise. De connector leest Outlook-mail, agenda's, SharePoint, OneDrive en Teams. Een Global Administrator in Microsoft Entra geeft eenmalig toestemming voor de hele tenant. Je hoeft zelf geen app-registratie of eigen MCP server te bouwen."
  - question: "Werkt de connector met een persoonlijk Microsoft-account?"
    answer: "Alleen op Free, Pro, Max en Ultra. Daar kun je een persoonlijk account zoals outlook.com of hotmail.com koppelen, zonder stap van een beheerder. Op Team en Enterprise bestaat die optie niet: daar heb je een werkaccount in een Microsoft Entra-tenant nodig, met een actieve Microsoft 365-licentie."
  - question: "Kan Claude via de connector mail versturen?"
    answer: "Ja, als de schrijftools aanstaan. Heeft je organisatie de connector na 9 november 2026 voor het eerst toegevoegd, dan staan ze vanaf het begin aan. Bij oudere organisaties kunnen ze ook al aanstaan. Een beheerder kan ze blokkeren. Bijlagen worden niet ondersteund. Verstuurde mail krijgt een header die aangeeft dat een agent de mail verstuurde."
  - question: "Kan Claude alle mailboxen in mijn organisatie lezen?"
    answer: "Nee. De connector gebruikt delegated permissions. Claude werkt dus als de ingelogde gebruiker en ziet alleen wat die persoon in Microsoft 365 al mag zien. Dat geldt ook voor SharePoint: Claude zoekt in de hele tenant, maar alleen in sites waar de gebruiker zelf toegang toe heeft. Gedeelde mailboxen tellen mee als de gebruiker gedelegeerde toegang heeft."
  - question: "Is Claude in Microsoft Copilot hetzelfde als de connector?"
    answer: "Nee, het zijn twee routes. Met de connector werk je in Claude en haalt Claude data uit Microsoft 365. In Microsoft Copilot kies je een Claude-model binnen Microsofts eigen product, met Anthropic als subverwerker van Microsoft. Microsoft zet Claude-modellen voor de meeste zakelijke klanten standaard aan. Sinds 9 december 2026 kunnen klanten die onder de EU Data Boundary van Microsoft vallen en daarvoor in aanmerking komen, Claude Opus 5.5 en Sonnet 5.5 binnen die grens laten verwerken. De beheerder kiest dat in het Microsoft 365-beheercentrum."
softwareName: "Microsoft 365"
softwareUrl: "https://www.microsoft.com/nl-nl/microsoft-365"
---

Claude koppelen aan Microsoft 365 doe je met de officiële Microsoft 365 connector van Anthropic. Je hoeft geen eigen app-registratie of MCP server meer te bouwen. Een beheerder zet de connector aan, geeft in Microsoft Entra eenmalig toestemming, en daarna kunnen medewerkers Claude laten zoeken in hun mail, agenda, SharePoint, OneDrive en Teams. Hieronder lees je wat daarvoor nodig is, wat werkt per app en wat er met je data gebeurt. Meer koppelingen vind je op de pagina [integraties](/integraties).

## Welke abonnementen kunnen de Microsoft 365 connector gebruiken?

Volgens het Claude Help Center werkt de connector op alle abonnementen: Free, Pro, Max, Ultra, Team en Enterprise. Voor een werkaccount gelden aan de Microsoft-kant twee eisen. Je hebt een werkaccount nodig in een Microsoft Entra-tenant die bij een zakelijk Microsoft-abonnement hoort. En de gebruiker moet een actieve Microsoft 365-licentie hebben. Op Free, Pro, Max en Ultra kun je ook een persoonlijk Microsoft-account zoals outlook.com of hotmail.com koppelen. Dan zijn er geen Teams-tools en geen beheerdersinstellingen, en gelden de consumentenvoorwaarden van Anthropic.

Voor bedrijfsdata raden we een zakelijk Claude-abonnement aan. Alleen Team, Enterprise en de API vallen onder de verwerkersovereenkomst van Anthropic. Het verschil tussen de abonnementen lees je in [Pro, Team of Enterprise](/prijs/pro-vs-team-vs-enterprise), en wat de DPA dekt in [de Anthropic verwerkersovereenkomst](/compliance/anthropic-dpa).

## Hoe zet een beheerder de Microsoft 365 connector aan?

Er zijn twee rollen nodig. Een eigenaar van de Claude-organisatie zet de connector aan (alleen bij Team en Enterprise). Een Global Administrator in Microsoft Entra geeft eenmalig toestemming voor de hele tenant. Vaak is dat in een MKB-bedrijf dezelfde persoon.

1. Log in op Claude en ga naar **Organization settings** > **Connectors**.
2. Klik op **+ Add** en daarna op **All available**.
3. Zoek Microsoft 365 en klik op **Add to your team**.
4. Laat de Global Administrator in Claude naar **Customize** > **Connectors** gaan en bij Microsoft 365 op **Connect** klikken.
5. De Global Administrator logt in met het Microsoft-account en accepteert de rechten namens de hele organisatie.
6. Medewerkers gaan daarna zelf naar **Customize** > **Connectors** en loggen in. Zij krijgen geen toestemmingsvraag meer.

Heeft de Global Administrator geen Claude-account? Dan kan de toestemming ook handmatig in Microsoft Entra ID. Je maakt dan via Graph Explorer twee service principals aan (M365 MCP Client for Claude en M365 MCP Server for Claude) en geeft per app toestemming via de adminconsent-URL van je tenant. De exacte app-ID's staan in het Help Center-artikel bij de bronnen.

Wil je dat alleen bepaalde collega's de connector gebruiken, dan regel je dat in Entra:

1. Open op entra.microsoft.com de enterprise application **M365 MCP Server for Claude**.
2. Zet onder **Properties** de optie **Assignment required?** op **Yes**.
3. Voeg onder **Users and groups** de toegestane gebruikers of groepen toe.
4. Herhaal dit voor **M365 MCP Client for Claude**, met precies dezelfde mensen.

Je kunt ook losse Graph-rechten intrekken onder **Permissions** > **Admin consent**. Een tool die dat recht nodig heeft, geeft daarna de melding "Failed to call tool".

## Wat leest de Claude Microsoft 365 connector per app?

De connector werkt met delegated permissions. Claude handelt als de ingelogde gebruiker en kan alleen bij data die die gebruiker in Microsoft 365 al mag zien. Lezen en zoeken werken na de toestemming. Of Claude ook mag schrijven, hangt af van de schrijftools.

Tabel: wat de Microsoft 365 connector per app kan met een werkaccount, stand 30 december 2026.

| App | Lezen | Schrijven (met schrijftools aan) | Beperking |
|---|---|---|---|
| Outlook-mail | Eigen mailbox, de map Archief en gedeelde mailboxen met gedelegeerde toegang | Mail versturen, concepten beheren, mailboxinstellingen wijzigen | Geen Online Archive, geen bijlagen bij versturen |
| Agenda | Eigen afspraken en gedeelde agenda's | Afspraken maken, wijzigen, verwijderen en beantwoorden | Deelnemers krijgen een uitnodiging of update van Microsoft 365 |
| SharePoint | Zoeken in de hele tenant, binnen de rechten van de gebruiker | Bestanden maken, bijwerken, verplaatsen en verwijderen | Zoeken beperken tot één site kan niet |
| OneDrive | Eigen bestanden en bestanden waar de gebruiker bij kan | Bestanden maken, bijwerken, verplaatsen en verwijderen | Verwijderde items gaan naar de prullenbak |
| Teams | Chats, kanaalberichten, vergaderingen, transcripties en opnames | Berichten sturen en beantwoorden, nieuwe chat starten | Teams-instellingen en rechten wijzigen kan niet |

Claude leest Word, Excel en PowerPoint (ook de oude .doc, .xls en .ppt), pdf en platte tekst zoals .txt, .md en .csv. OneNote-bestanden kan de connector niet lezen.

## Hoe regel je de schrijfrechten van de connector?

Lezen en zoeken werken direct. Of schrijven aanstaat, hangt af van wanneer je organisatie de connector heeft toegevoegd. Was dat na 9 november 2026 voor het eerst, dan staan de schrijftools vanaf het begin aan. Bij oudere organisaties kunnen ze ook al aanstaan. Wil je dat Claude alleen leest, zet dan elke schrijftool op **Blocked**.

1. Laat de Global Administrator opnieuw toestemming geven als je tenant al toestemming gaf voordat de schrijfrechten bestonden.
2. Kies in Claude onder **Organization settings** > **Connectors** > **Microsoft 365** per schrijftool **Always allow**, **Always ask** of **Blocked**.
3. Op Enterprise kun je schrijven beperken tot bepaalde gebruikers via custom roles.
4. Wil je dat medewerkers elke mail, agenda-actie en elk Teams-bericht bevestigen, zet die tools dan op **Always ask**. Met **Always allow** kan Claude een tool gebruiken zonder eerst te vragen.
5. Test het door Claude een mail te laten opstellen zonder te versturen.

Houd rekening met een paar regels. Mail die Claude verstuurt, krijgt een header die aangeeft dat een agent hem verstuurde. Bestanden, afspraken en Teams-berichten krijgen dat label niet. Bijlagen worden niet ondersteund bij versturen, doorsturen en concepten. Er gelden limieten per gebruiker op het aantal acties en ontvangers.

## Wat gebeurt er met je data bij de koppeling?

Je originele documenten en mail blijven in je eigen Microsoft-tenant. De connector haalt data op als een vraag erom vraagt en bewaart de inhoud van bestanden niet in een cache. Volgens de security guide kijkt Claude Duet daarnaast om de paar uur en voor de ochtendbriefing in je gekoppelde apps. Van sommige bestanden en mailbijlagen kan Claude een kopie buiten Microsoft 365 opslaan; die functie wordt geleidelijk uitgerold. Wat Claude ophaalt, blijft bewaard bij het gesprek als je dat bewaart. In een gedeeld gesprek zien anderen alleen het antwoord van Claude, en collega's kunnen mogelijk bestanden openen die Claude je daarin gaf.

Elke Graph-aanroep van de connector komt in het Microsoft 365-auditlog van je organisatie, met tijd, gebruiker, actie en bron. Anthropic logt zelf het inloggen en de toolaanroepen. Toegang loopt standaard af na 90 dagen zonder gebruik. Een medewerker kan de koppeling verbreken onder **Customize** > **Connectors**, en een eigenaar kan de connector voor de hele organisatie verwijderen.

Een punt voor je Conditional Access-beleid: na het inloggen doen de servers van Anthropic de verzoeken. Entra ziet die als afkomstig van de IP-bereiken 160.79.104.0/21 en 153.61.216.0/21 van Anthropic. Een locatieregel die alleen je kantoornetwerk toelaat, blokkeert de connector dan voor iedereen. Het Help Center beschrijft hoe je die bereiken als named location uitsluit.

De security guide zegt niet in welke regio de data wordt verwerkt. Op het eigen platform van Anthropic slaat Anthropic data op in de Verenigde Staten, zie [Claude-data in de EU houden](/compliance/eu-hosting). Zet je gevoelige persoonsgegevens in Claude, kijk dan ook naar [zero data retention](/compliance/zero-data-retention) en naar [is Claude veilig voor bedrijfsdata](/compliance/is-claude-veilig). Verwerk je via de connector persoonsgegevens met een hoog risico, maak dan eerst een DPIA met het [DPIA-stappenplan voor Claude](/compliance/dpia-stappenplan).

## Kun je Claude ook in Microsoft Copilot gebruiken?

Ja, dat is een tweede route. Microsoft biedt Claude-modellen aan in zijn eigen producten, zoals Microsoft Copilot, Researcher, Copilot Studio, Power Platform en Copilot in de Microsoft 365-apps. Microsoft noemt Microsoft 365 Copilot inmiddels Microsoft Copilot. Anthropic werkt hier als subverwerker van Microsoft en de Product Terms en de Data Protection Addendum van Microsoft gelden.

Sinds 9 december 2026 kunnen klanten die onder de EU Data Boundary van Microsoft vallen en daarvoor in aanmerking komen, Claude Opus 5.5 en Claude Sonnet 5.5 gebruiken met verwerking binnen de EU Data Boundary. Microsoft zet Claude-modellen voor de meeste zakelijke klanten standaard aan. Welke klanten daarbuiten vallen, staat er niet bij, dus controleer je eigen tenant. Dat doet een beheerder met de rol AI Administrator of Global Administrator:

1. Ga in het Microsoft 365-beheercentrum naar **Copilot** > **Settings** > **View all**.
2. Kies **AI providers operating as Microsoft subprocessors**.
3. Selecteer onder **Available subprocessors for your organization** de optie **Anthropic**.
4. Kies onder **Choose which users can access Anthropic models** wie de modellen mag gebruiken en klik op **Save**.
5. Kies welke modellen beschikbaar zijn. Met **Models hosted within the EU** zijn dat nu alleen Opus 5.5 en Sonnet 5.5. Met **Models hosted within and outside the EU** zijn alle Claude-modellen beschikbaar en kan de verwerking buiten de EU Data Boundary plaatsvinden.

Had je Claude al vóór 9 december 2026 aangezet, dan staat **Models hosted within and outside the EU** geselecteerd. Wil je dat alle verwerking binnen de EU Data Boundary blijft, kies dan **Models hosted within the EU** en zet flex routing uit. Anders kan verwerking bij piekdrukte toch daarbuiten plaatsvinden.

De aparte keuze voor alleen de Microsoft 365-apps verviel op 9 december 2026. Wie die had gekozen, of nog niets, staat nu op **All users**. Andere keuzes, ook **No users**, bleven gelijk. Voor sommige nieuwe modellen, door Microsoft "Covered Models" genoemd, zoals de Fable-modellen en Opus 5.6, kunnen andere voorwaarden gelden. Bij sommige organisaties is Anthropic ook daarvoor subverwerker en gelden alleen de voorwaarden van Microsoft, zonder extra opt-in. Andere organisaties moeten ze apart aanzetten onder "Anthropic models with Data Retention". Dan gelden de voorwaarden en de DPA van Anthropic en bewaart Anthropic de meeste invoer en uitvoer tot 30 dagen, gemarkeerde inhoud langer.

<!-- figuur:1 -->

Wanneer je welke route kiest, lees je in [Claude of Copilot](/vergelijken/claude-vs-copilot).

## Wat is onze ervaring met Claude en Microsoft 365?

Met de officiële connector hebben we nog geen eigen klantcase. Wel bouwden we eerder koppelingen via de Microsoft Graph API, voordat deze connector er was. Voor de [rapportage-agent](/cases/copilot-studio-agent) bouwden we in 3 weken een agent achter de bedrijfslogin van de klant, via Azure AD en de OAuth on-behalf-of flow. Een rapport ging van 45 minuten handwerk naar 2 minuten, en elke klant ziet alleen de eigen data. Bij de [sales-agent](/cases/sdr-sales-agent) gaan goedgekeurde mails via de Graph API vanuit het eigen mailaccount van de salesmedewerker.

Dat delegated-model gebruikt de connector nu ook. Voor lezen en zoeken in mail, agenda en documenten is de connector daarom de eerste keuze. Een eigen Graph-koppeling blijft zinvol als je bijlagen moet versturen, op één SharePoint-site wilt zoeken of een vast proces zonder chat wilt draaien. Wil je hulp bij het inrichten, dan zit dat in [Claude in 30 dagen](/claude-in-30-dagen).
