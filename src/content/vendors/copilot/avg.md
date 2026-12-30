---
title: 'Copilot en de AVG: wat Microsoft regelt en wat jij nog moet doen'
titleTag: 'Copilot AVG: privacy, DPIA en EU-datagrens (2026)'
metaDescription: 'Mag Microsoft 365 Copilot met persoonsgegevens werken? Wat Microsoft belooft, wat de DPIA van de Rijksoverheid vond en wat jij regelt. Stand 5 nov 2026.'
h1: 'Copilot en de AVG: is Microsoft 365 Copilot veilig voor persoonsgegevens?'
targetKeywords:
  - copilot avg
  - microsoft copilot privacy
  - copilot dpia
  - is copilot veilig
  - microsoft 365 copilot
wordCountTarget: 1300
priority: 2
tier: 2
cases:
  - consultant-brief
internalLinks:
  - /compliance/dpia-stappenplan
  - /compliance/ai-geletterdheid
  - /compliance/eu-hosting
  - /vergelijken/claude-vs-copilot
  - /cases/consultant-brief
  - /ai-enablement-scan
schemaTypes:
  - Article
  - FAQPage
  - BreadcrumbList
author: camiel
status: review
publishDate: 2026-11-05
updatedDate: 2026-12-30
reviewedBy: "Camiel Wits"
reviewedDate: 2026-11-05
vendor: copilot
soort: avg
claudeSibling: /compliance/is-claude-veilig
disclaimer: juridisch
kortAntwoord: 'Microsoft 365 Copilot met een werkaccount valt onder de verwerkersvoorwaarden (DPA) van Microsoft, en prompts, antwoorden en bedrijfsdata worden niet gebruikt om de onderliggende modellen te trainen. Dat maakt Copilot nog niet vanzelf AVG-proof. De DPIA van de Rijksoverheid (tweede update, 27 mei 2026) houdt twee middelhoge en negen lage risico''s over, en jij moet zelf een DPIA doen, rechten in SharePoint en OneDrive opschonen en afspraken maken met je medewerkers. Stand 5 november 2026.'
bronnen:
  - titel: 'Microsoft Learn, Claude models from Anthropic in Microsoft Online Services (bijgewerkt 23 december 2026)'
    url: https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor
    geraadpleegd: 30 december 2026
  - titel: 'Microsoft Learn, Data, Privacy, and Security for Microsoft Copilot'
    url: https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Learn, Enterprise data protection in Microsoft Copilot and Copilot Chat'
    url: https://learn.microsoft.com/en-us/copilot/microsoft-365/enterprise-data-protection
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Learn, Microsoft Copilot Chat Privacy and Protections'
    url: https://learn.microsoft.com/en-us/copilot/privacy-and-protections
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Learn, Flex routing (EU and EFTA)'
    url: https://learn.microsoft.com/en-us/microsoft-365/copilot/copilot-flex-routing
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Learn, Learn about retention for Copilot and AI apps'
    url: https://learn.microsoft.com/en-us/purview/retention-policies-copilot
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Licensing, Products and Services Data Protection Addendum (DPA)'
    url: https://www.microsoft.com/licensing/docs/view/Microsoft-Products-and-Services-Data-Protection-Addendum-DPA
    geraadpleegd: 5 november 2026
  - titel: 'Microsoft Support, Privacy FAQ for Microsoft Copilot (consumentenversie)'
    url: https://support.microsoft.com/en-us/topic/privacy-faq-for-microsoft-copilot-27b3a435-8dc9-4b55-9a4b-58eeb9647a7f
    geraadpleegd: 5 november 2026
  - titel: 'Rijksoverheid, Memo toelichting bij DPIA Microsoft 365 Copilot (18 december 2024)'
    url: https://www.rijksoverheid.nl/documenten/2024/12/18/memo-toelichting-bij-dpia-microsoft-365-copilot
    geraadpleegd: 5 november 2026
  - titel: 'SLM Rijk, Update DPIA Microsoft 365 Copilot, versie 1.4 (11 september 2025)'
    url: https://open.overheid.nl/documenten/b460a68f-9d7f-4b0f-9852-c5732a183871/file
    geraadpleegd: 5 november 2026
  - titel: 'SLM Rijk, Memo stand van zaken SLM (15 december 2025)'
    url: https://open.overheid.nl/documenten/ee251f1f-e6f3-47a5-b5b1-2d2044e89e38/file
    geraadpleegd: 5 november 2026
  - titel: 'SLM Rijk, 2nd Update DPIA Microsoft 365 Copilot, versie 1.8 (27 mei 2026)'
    url: https://open.overheid.nl/documenten/df789dd8-a669-4893-a455-fb04e0274cda/file
    geraadpleegd: 5 november 2026
  - titel: 'Autoriteit Persoonsgegevens, Hulpmiddel generatieve AI en de AVG + VR Microsoft Copilot (13 juli 2026)'
    url: https://www.autoriteitpersoonsgegevens.nl/documenten/hulpmiddel-generatieve-ai-en-de-avg-vr
    geraadpleegd: 5 november 2026
faq:
  - question: Is Microsoft 365 Copilot AVG-proof?
    answer: 'Geen enkel product is op zichzelf AVG-proof, want de AVG gaat over hoe jij persoonsgegevens verwerkt. Microsoft treedt voor Copilot met een werkaccount op als verwerker onder de DPA en traint de modellen niet op je prompts en bedrijfsdata. Of jouw gebruik rechtmatig is, hangt af van je DPIA, je rechteninrichting en je afspraken met medewerkers.'
  - question: Traint Microsoft Copilot op mijn bedrijfsdata?
    answer: 'Volgens Microsoft niet. Prompts, antwoorden en data uit Microsoft Graph worden niet gebruikt om de foundation-modellen te trainen. Dat geldt voor gebruik met een werk- of schoolaccount. Voor de consumentenversie met een persoonlijk Microsoft-account schrijft Microsoft wel dat gesprekken voor AI-training worden gebruikt, met een opt-out. Copilot in de Microsoft 365-apps met een Personal- of Family-abonnement is daarvan uitgezonderd.'
  - question: Heb ik een DPIA nodig voor Copilot?
    answer: 'Als Copilot bij persoonsgegevens kan, zoals mail, klantdossiers of HR-documenten, is een DPIA in de praktijk nodig. De Rijksoverheid en de Autoriteit Persoonsgegevens behandelen Copilot als een verwerking met risico''s die je vooraf moet beoordelen. De DPIA van SLM Rijk kun je als bron gebruiken, maar die vervangt je eigen DPIA niet.'
  - question: Blijven mijn Copilot-gegevens in de EU?
    answer: 'Voor EU-klanten valt Microsoft 365 Copilot onder de EU Data Boundary. Er zijn uitzonderingen: zoekopdrachten naar Bing, een deel van de Claude-modellen van Anthropic en flex routing. Sinds 9 december 2026 kunnen klanten die daarvoor in aanmerking komen Claude Opus 5.5 en Sonnet 5.5 binnen de EU Data Boundary laten verwerken. Flex routing staat aan voor tenants die na 25 maart 2026 zijn aangemaakt en kan verwerking in de VS, Canada of Australië toestaan bij piekbelasting. Je beheerder kan het uitzetten.'
  - question: Kan Copilot documenten zien die een medewerker niet mag zien?
    answer: 'Nee, Copilot toont alleen gegevens waar de gebruiker minstens leesrechten op heeft. Het probleem zit in rechten die te ruim staan. Een salarisbestand in een open SharePoint-map kan Copilot gewoon vinden en samenvatten voor iedereen met toegang tot die map.'
  - question: Wat is het verschil tussen Copilot Chat en Microsoft 365 Copilot?
    answer: 'Copilot Chat is de gratis chat voor werkaccounts. Die werkt standaard met webdata en met wat je zelf aanlevert. Microsoft 365 Copilot is de betaalde licentie die ook in je mail, agenda, chats en documenten zoekt. Beide vallen onder enterprise data protection. Microsoft noemt ze sinds kort Microsoft Copilot en Microsoft Copilot Chat.'
---

Wie op "copilot avg" zoekt, wil meestal één ding weten: mag ik Microsoft 365 Copilot loslaten op mail, klantdossiers en documenten met persoonsgegevens? Het korte antwoord is dat Microsoft veel regelt via zijn contracten, maar dat een deel van het werk bij jou blijft liggen. Dat zegt Microsoft zelf ook. De Rijksoverheid en de Autoriteit Persoonsgegevens (AP) zeggen het nog stelliger.

Hieronder lees je wat Microsoft belooft, wat de DPIA van de Rijksoverheid vond en wat je als MKB-bedrijf nog moet doen. Alles komt uit de documentatie van Microsoft, de DPIA-rapporten zelf en de AP, bekeken op 5 november 2026. Een let op vooraf: Microsoft heeft Microsoft 365 Copilot onlangs hernoemd naar Microsoft Copilot. Veel licenties en schermen gebruiken nog de oude naam.

## Werkaccount of consumentenversie: het eerste verschil

Er bestaan twee soorten Copilot, en voor de AVG is dat het belangrijkste onderscheid.

**Copilot met een werkaccount.** Log je in met je werk- of schoolaccount (Microsoft Entra ID), dan geldt wat Microsoft enterprise data protection noemt. Het gebruik valt onder de Data Protection Addendum (DPA) en de Product Terms, met Microsoft als verwerker. Dat geldt voor de betaalde Microsoft 365 Copilot-licentie en voor de gratis Copilot Chat.

**Copilot met een persoonlijk account.** In de privacy-FAQ voor de consumentenversie schrijft Microsoft dat het gesprekken met Copilot gebruikt voor AI-training, met een opt-out. Gebruikers die met een organisatieaccount zijn ingelogd, zijn daarvan uitgezonderd, net als Copilot in de Microsoft 365-apps met een Personal- of Family-abonnement.

Gebruikt een medewerker thuis de gratis app met zijn privéaccount voor klantwerk, dan zit je dus buiten je zakelijke afspraken. Dat heet schaduw-AI: medewerkers die op eigen houtje een AI-tool gebruiken. Een duidelijke afspraak over welke accounts mogen, plus het blokkeren van de consumentenversie op werkapparaten, voorkomt het meeste.

## Microsoft Copilot privacy: wat Microsoft belooft

Voor gebruik met een werkaccount staan dit de toezeggingen in de documentatie van Microsoft:

- **Geen training op jouw data.** Prompts, antwoorden en data uit Microsoft Graph worden niet gebruikt om de foundation-modellen te trainen.
- **Verwerker onder de DPA.** De meest recente versie van de DPA op de licentiepagina van Microsoft is die van november 2026.
- **Opslag zoals je andere Microsoft 365-data.** Prompts en antwoorden worden versleuteld opgeslagen en vallen onder dezelfde contractuele afspraken als je mail en bestanden.
- **Bewaren en verwijderen.** Beheerders kunnen met Microsoft Purview bewaarbeleid instellen voor Copilot-interacties. Die staan in een verborgen map in de Exchange-mailbox van de gebruiker en zijn doorzoekbaar met eDiscovery. Gebruikers kunnen hun eigen Copilot-geschiedenis verwijderen via het My Account-portaal.
- **Audit.** Interacties worden gelogd voor audit en eDiscovery. Welke controles je precies krijgt, hangt volgens Microsoft af van je abonnement.

Eén uitzondering valt op. Als Copilot op internet zoekt, stuurt het een korte zoekopdracht naar Bing. Voor die zoekopdrachten is Microsoft geen verwerker maar zelfstandig verwerkingsverantwoordelijke, onder de Microsoft Services Agreement. Microsoft schrijft dat er geen gebruikers- of tenantgegevens in zitten.

## Copilot en de EU Data Boundary

Voor EU-gebruikers blijft het verkeer van Copilot binnen de EU Data Boundary, schrijft Microsoft. Er zijn drie uitzonderingen die je moet kennen:

1. Zoekopdrachten naar Bing vallen niet onder de EU Data Boundary.
2. Modellen van Anthropic, die Microsoft als subverwerker in Copilot aanbiedt, vallen er maar deels onder. Sinds 9 december 2026 kunnen klanten die daarvoor in aanmerking komen Claude Opus 5.5 en Sonnet 5.5 binnen de EU Data Boundary laten verwerken. Andere Claude-modellen nog niet. De beheerder kiest daarvoor **Models hosted within the EU**.
3. **Flex routing.** Daarmee mag de verwerking door het taalmodel bij piekbelasting buiten de EU gebeuren, volgens Microsoft in de Verenigde Staten, Canada of Australië. Flex routing staat standaard aan voor tenants die na 25 maart 2026 zijn aangemaakt. Opgeslagen data blijft in de EU, op beperkte gepseudonimiseerde gegevens na.

Je beheerder zet flex routing uit in het Microsoft 365-beheercentrum, onder Copilot, Instellingen, Alles weergeven, Flex routing during peak load periods. Kies daar Do not allow flex routing. Meer over Europese verwerking lees je in ons stuk over [EU-hosting](/compliance/eu-hosting).

## Wat de Copilot DPIA van de Rijksoverheid vond

De Rijksoverheid laat via Strategisch Leveranciersmanagement Rijk (SLM Rijk) DPIA's uitvoeren op software van Microsoft. Voor Microsoft 365 Copilot zijn er inmiddels drie versies.

**December 2024.** De eerste DPIA vond vier hoge risico's. In het begeleidende memo van 18 december 2024 schreef SLM dat Microsoft 365 Copilot op dat moment nog niet compliant te gebruiken was. De risico's kwamen vooral uit gebrekkige transparantie van Microsoft over de verwerking van persoonsgegevens.

**September 2025.** Na overleg met Microsoft volgde op 11 september 2025 een update. Microsoft nam maatregelen, zoals betere inzage in diagnostische gegevens en nieuwe documentatie. De hoge risico's zakten naar twee middelhoge risico's.

**Mei 2026.** De tweede update van 27 mei 2026 komt uit op twee middelhoge en negen lage risico's. De twee middelhoge risico's gaan over:

- persoonsgegevens in de antwoorden van Copilot die onjuist of onvolledig kunnen zijn;
- een bewaartermijn van 18 maanden voor gepseudonimiseerde diagnostische gegevens, zonder dat Microsoft uitlegt wanneer het korter bewaart.

Het negende lage risico is nieuw: flex routing. Omdat klanten het kunnen uitzetten, telt SLM het als laag.

Twee kanttekeningen. De DPIA gaat over overheidsorganisaties met een E5-licentie en het raamcontract van de Rijksoverheid. Jouw bedrijf heeft de standaardvoorwaarden. En de AP schreef in een advies dat op 13 juli 2026 is gepubliceerd, over Copilot bij een gemeente, dat de referentie-DPIA van SLM niet voldoet aan de eisen van artikel 35 AVG. Hij biedt wel waardevolle inzichten in hoe Copilot werkt. Je eigen DPIA blijft nodig.

## Is Copilot veilig? Rechten bepalen wat het ziet

Microsoft 365 Copilot toont alleen gegevens waar de gebruiker minstens leesrechten op heeft. Klinkt veilig, maar in veel bedrijven staan rechten te ruim. Copilot zoekt slimmer dan een medewerker die door mappen klikt.

De DPIA geeft een voorbeeld: een HR-medewerker zet per ongeluk loonstroken in een open SharePoint-map. Wie Copilot dan naar salarissen vraagt, kan ze te zien krijgen. SLM noemt zo'n situatie een datalek met ernstige gevolgen. De AP noemt het beperken van toegang met autorisaties een voorwaarde voor generatieve AI met toegang tot je bestanden.

Controleer daarom vóór de uitrol welke sites en mappen voor de hele organisatie openstaan, en welke externe gebruikers via gedeelde kanalen in Teams meekijken. Ook die rechten neemt Copilot mee.

## Copilot AVG: wat je als bedrijf nog moet doen

Uit de documentatie van Microsoft, de DPIA van SLM en het advies van de AP komt dezelfde lijst. Voor een MKB-bedrijf ziet die er zo uit:

1. **Doe een DPIA.** Leg vast welke persoonsgegevens Copilot kan raken, met welk doel, en welke maatregelen je neemt. Gebruik de bevindingen van SLM als bron. Ons [DPIA-stappenplan](/compliance/dpia-stappenplan) helpt je op weg.
2. **Ruim rechten op.** Loop SharePoint, OneDrive en Teams na op mappen die voor iedereen openstaan. Ruim oude bestanden op volgens je bewaartermijnen en label gevoelige documenten met gevoeligheidslabels.
3. **Beperk licenties.** SLM adviseert om licenties eerst niet te geven aan accounts met toegang tot gevoelige data zoals HR-gegevens.
4. **Zet instellingen goed.** Overweeg webzoeken via Bing uit te zetten, controleer flex routing en blokkeer consumentenversies van Copilot op werkapparaten.
5. **Schrijf een AI-beleid.** Spreek af wat wel en niet in Copilot mag en wie controleert. Leg vast wie eigenaar is van het gebruik.
6. **Informeer en train medewerkers.** Vertel dat Copilot-gesprekken worden opgeslagen en doorzocht kunnen worden. Leer ze antwoorden met persoonsgegevens altijd te controleren. Die kennis is sinds 2025 ook een plicht uit de EU AI Act, zie [AI-geletterdheid](/compliance/ai-geletterdheid).

## Een voorbeeld: klantgesprekken zorgvuldig verwerken

Bij een IT-consultancybureau bouwden we een werkwijze die opnames van klantgesprekken omzet in een korte brief. Een gesprek van 1 uur uitwerken ging van 45 naar 5 minuten. Die oplossing draait op Claude, en we moesten dezelfde vragen beantwoorden die je bij Copilot krijgt. Wie mag de opnames zien? Hoe lang bewaren we ze? Wat staat er in de brief over de klant? Je leest het in de case [vergadernotities naar actiepunten](/cases/consultant-brief).

## Copilot of een ander model?

Werkt je bedrijf in Microsoft 365, dan ligt Copilot voor de hand. Wil je weten hoe het zich verhoudt tot Claude op functies en gegevensbescherming, lees dan [Claude vs Copilot](/vergelijken/claude-vs-copilot). Wil je eerst weten waar AI in jouw processen iets oplevert en welke gegevens daarbij komen kijken? Met de [AI Enablement Scan](/ai-enablement-scan) loopt Camiel samen met je je werkprocessen langs, voordat je licenties koopt.
