The Developers of this application have been given the assignment to document proof of various aspects of Continuous Integration.

This set of pages will feature all proof for these assignments.

## Learning Outcome 2

### 1.1 Pull-requests are used to add new software to the main repository

<img width="741" height="978" alt="image" src="https://github.com/user-attachments/assets/387ec77b-0fb0-4883-9bab-9afa6dcb6df9" />

Dit zijn al onze afgesloten pull requests van de Frontend

<img width="1477" height="693" alt="image" src="https://github.com/user-attachments/assets/ee1b538c-dbd1-4f73-aa65-bf5da60e306f" />

Dit zijn al onze afgesloten pull requests van de Backend

### 2.1 A branching model exists that supports collaboration between team members

<img width="720" height="400" alt="image" src="https://github.com/user-attachments/assets/6194f658-d082-4b44-9912-e4436a9f236e" />

Dit is onze branching model

<img width="1027" height="129" alt="network graph frontend goed" src="https://github.com/user-attachments/assets/51bc7eac-1720-40d8-b7da-fb25d35777b9" />

Dit is onze branching model van de Frontend

[Network Graph Frontend](https://github.com/rickdecuijper/UVC-Project-Front-End/network)

<img width="914" height="362" alt="image" src="https://github.com/user-attachments/assets/02e6309f-ec54-434a-8654-97ed8d25b5b9" />

Dit is onze branching model van de Backend

[Network Graph Backend](https://github.com/rickdecuijper/UVC-project-Back-End/network)

Deze grafieken laten zien dat we niet allemaal in 1 lijn werkten, maar dat er verschillende takken naast elkaar liepen. Dit laat zien dat we een systeem hadden waardoor we als teamleden tegelijkertijd aan de code konden werken zonder elkaar in de weg te zitten.

### 2.2 The branching model supports multiple feature development

Op de grafieken hierboven zie je de Network Graphs van onze Frontend en Backend. Hier is goed te zien dat we een branching model hebben gebruikt waardoor we makkelijk het hele team tegelijk konden werken. De verschillende lijnen met namen zoals login, database en avatar-service-setup laten zien dat iedereen zijn eigen branch had en aan deze branches tegelijkertijd is gewerkt. Hierdoor konden we aan verschillende dingen bouwen zonder dat we elkaars code kapot maakten of per ongeluk overschreven

### 2.3 The branching model support multiple releases

<img width="817" height="1149" alt="image" src="https://github.com/user-attachments/assets/4b53afc4-027e-458d-949c-6772648d400b" />

In de grafieken en de lijst met Pull Requests zien we dat alle losse takken uiteindelijk weer samenkomen in de dev branch en daarna samenkomen in de witte main lijn. Elke keer als we een hoop features af hadden of we met de sprint een release moesten doen en deze naar de main hebben gezet, hebben we een nieuwe release van de software gedaan. Zo bleef de website vanaf de main altijd werken terwijl wij in de achtergrond alweer aan de volgende versie werkten op de dev branch.

### 2.4 The branching model support a hotfix scenario (on released software)

<img width="815" height="598" alt="image" src="https://github.com/user-attachments/assets/b628096f-b380-4e8a-8940-de27dd8fc5f9" />

We hebben ook laten zien dat we snel fouten kunnen fixen als de software al live staat maar er nog een foutje is. In de Backend grafiek zie je aan het einde de branch hotfix_avatar_seed. Er zat een foutje in de database-data van de avatars, dus hebben we snel een aparte branch gemaakt om dit te repareren en direct weer in de main te zetten. Ook zie je in de Pull Request-lijst een Hotfix pipeline 2.4 staan, wat aangeeft dat we dit model echt gebruiken voor noodreparaties.

### 3.1 Other branching models / workflows are useful as well but did not fit the teams way of working

<img width="1027" height="129" alt="network graph frontend goed" src="https://github.com/user-attachments/assets/51bc7eac-1720-40d8-b7da-fb25d35777b9" />

<img width="914" height="362" alt="image" src="https://github.com/user-attachments/assets/02e6309f-ec54-434a-8654-97ed8d25b5b9" />

We hebben gekeken naar andere branching models, zoals Trunk-based development (waarbij iedereen direct in de main werkt). Dat is misschien sneller, maar voor ons project vonden we dat te riskant en niet handig. Omdat we met meerdere mensen aan verschillende onderdelen werkten, gaven de aparte branches en de Pull Requests ons een extra check om zeker te weten dat goede code op github kwam. Dit zorgde ervoor dat de main branch altijd stabiel bleef en de dev branch voor ontwikkelen was en we elkaars fouten konden zien en opmerken voordat ze live gingen. Daarom paste dit model het beste bij hoe wij als team wilden samenwerken.

## Learning outcome 3

### 1.1 A suitable development pipeline is chosen for the application

We used Github Actions for our CI pipelene

<img width="1817" height="580" alt="image" src="https://github.com/user-attachments/assets/db725073-9766-4265-a99d-16e582a3b8fd" />

### 1.2 The build process is automatically triggered on push

<img width="1385" height="454" alt="image" src="https://github.com/user-attachments/assets/3b3b6263-16cd-4926-9723-e09449de6111" />

### 2.1 Developers are informed when a build fails

<img width="1092" height="637" alt="image" src="https://github.com/user-attachments/assets/e23b894e-298e-4842-9f59-6b69ab7f2361" />

<img width="1240" height="246" alt="image" src="https://github.com/user-attachments/assets/b67dafce-a75c-4521-98ba-f23861225bf4" />

### 2.2 The development pipeline produces working software

<img width="1816" height="746" alt="image" src="https://github.com/user-attachments/assets/b589f866-9d0f-45c5-b268-fb35d55b6fb8" />

### 2.3 The operation of the pipeline is made clear by means of a UML sequence diagram

![uml sequence diagram](https://github.com/user-attachments/assets/da714baa-8888-4462-9dfa-c9417ff38db0)

### 2.4 The software code is packaged, tested, and deployed with all the required dependencies e.g. using Docker (containerization is applied)

<img width="1309" height="592" alt="image" src="https://github.com/user-attachments/assets/8f8d2766-d096-4631-ad1c-5d6d42cc3b05" />

### 3.1 Environmental parameters are managed separately

<img width="1190" height="219" alt="image" src="https://github.com/user-attachments/assets/f6633021-6c9b-485f-8d50-d36924f64fe1" />

<img width="1068" height="321" alt="image" src="https://github.com/user-attachments/assets/e6e0bb65-087d-43d6-b371-693495a7536c" />

## Learning outcome 4

### 1.1 The software is released to the end user

<img width="1864" height="996" alt="image" src="https://github.com/user-attachments/assets/589990fc-807b-472a-b826-7a48df31b3ee" />

De applicatie is succesvol uitgebracht. De applicatie is niet alleen lokale code op GitHub, maar is live gehost. Hierdoor is de app voor de klant en de gebruikers toegankelijk via een publieke URL.

### 1.2 Every release is based on well formatted user stories

📚 Leraren (30 user stories)
Taken aanmaken & beheren

Als leraar wil ik taken kunnen aanmaken zodat leerlingen weten wat er in de schooltuin moet gebeuren.
Als leraar wil ik een deadline aan taken kunnen koppelen zodat ouders en kinderen weten wanneer het af moet zijn.
Als leraar wil ik taken een moeilijkheidsgraad kunnen geven zodat de beloning eerlijk kan zijn.
Als leraar wil ik foto’s kunnen toevoegen aan een taak zodat duidelijk is wat er moet gebeuren.
Als leraar wil ik video-instructies kunnen toevoegen zodat kinderen het werk beter begrijpen.
Als leraar wil ik taken kunnen dupliceren zodat ik terugkerende taken snel opnieuw kan plannen.
Als leraar wil ik taken kunnen laten terugkeren (dagelijks/wekelijks/maandelijks) zodat onderhoud doorloopt.
Als leraar wil ik taken kunnen toewijzen aan specifieke groepen of klassen zodat niet iedereen alles ziet.
Als leraar wil ik urgentietaken kunnen markeren zodat die bovenaan de lijst verschijnen.
Als leraar wil ik het maximale aantal uitvoerders per taak kunnen instellen zodat werk wordt verdeeld.

Overzicht & monitoring

Als leraar wil ik kunnen zien welke taken zijn afgerond zodat ik kan beoordelen hoe het gaat.
Als leraar wil ik bij elke taak de ingezonden foto’s kunnen zien zodat ik het resultaat kan controleren.
Als leraar wil ik statistieken zien over hoeveel taken zijn gedaan zodat ik zicht heb op betrokkenheid.
Als leraar wil ik kunnen zien welke leerlingen actief meedoen zodat ik positieve feedback kan geven.
Als leraar wil ik meldingen krijgen wanneer taken worden afgerond zodat ik snel kan controleren.
Als leraar wil ik commentaar kunnen geven op voltooide taken zodat leerlingen kunnen leren.
Als leraar wil ik foute of onvolledige taakresultaten kunnen afkeuren zodat het opnieuw wordt gedaan.
Als leraar wil ik streaks van kinderen kunnen zien zodat ik motivatie kan belonen.
Als leraar wil ik kunnen zien welke taken populair zijn zodat ik daar rekening mee kan houden.
Als leraar wil ik rapporten kunnen exporteren zodat ik ouders kan informeren.

Beloningen & Gamification

Als leraar wil ik coinbeloningen kunnen instellen zodat kinderen worden gemotiveerd.
Als leraar wil ik bonusbeloningen kunnen geven voor uitzonderlijk werk zodat ik inzet kan waarderen.
Als leraar wil ik events kunnen instellen (bijv. dubbele coins-week) zodat ik extra participatie stimuleer.
Als leraar wil ik speciale zeldzame beloningen kunnen activeren zodat kinderen enthousiast blijven.
Als leraar wil ik klassencompetities kunnen aanmaken zodat groepen samen doelen halen.

Schooltuinbeheer

Als leraar wil ik per hoek van de tuin taken kunnen instellen zodat werk eerlijk verspreid wordt.
Als leraar wil ik een kalenderoverzicht van de tuinplanning zodat alles op tijd gebeurt.
Als leraar wil ik plantinformatie kunnen toevoegen zodat kinderen leren over wat ze verzorgen.
Als leraar wil ik zien welke plantensoorten extra aandacht nodig hebben zodat ik dat kan plannen.
Als leraar wil ik noodmeldingen (bijv. plant droog) kunnen uitsturen zodat ouders/kinderen snel kunnen helpen.

👨‍👩‍👧 Ouders (30 user stories)
Agenda & planning

Als ouder wil ik de taken van mijn kind zien zodat ik hen kan helpen plannen.
Als ouder wil ik agenda-items kunnen filteren op moeilijkheid zodat ik passende taken kan kiezen.
Als ouder wil ik herinneringen krijgen voor geplande taken zodat we het niet vergeten.
Als ouder wil ik kunnen zien hoe lang een taak duurt zodat ik tijd kan vrijmaken.
Als ouder wil ik kunnen zien welke taken dicht bij huis/school zijn zodat we effectief kunnen plannen.
Als ouder wil ik de kalender kunnen synchroniseren met mijn eigen kalender-app zodat alles overzichtelijk blijft.

Begeleiding van kinderen

Als ouder wil ik instructies kunnen bekijken zodat ik mijn kind goed kan helpen.
Als ouder wil ik samen met mijn kind kunnen afmelden voor taken zodat anderen het kunnen overnemen.
Als ouder wil ik de voortgang van mijn kind kunnen zien zodat ik hen kan stimuleren.
Als ouder wil ik notificaties krijgen wanneer mijn kind coins verdient zodat ik die prestaties kan vieren.
Als ouder wil ik zien waar mijn kind zijn coins aan uitgeeft zodat ik inzicht heb.
Als ouder wil ik berichten van de leraar ontvangen zodat ik op de hoogte blijf.
Als ouder wil ik vragen kunnen stellen bij taken zodat onduidelijkheden snel opgelost worden.
Als ouder wil ik zien hoeveel andere kinderen een taak doen zodat ik weet of hulp nodig is.
Als ouder wil ik veiligheidswaarschuwingen zien zodat ik kan beoordelen of een taak geschikt is.

Avatar & beloningen

Als ouder wil ik de avatar van mijn kind kunnen bekijken zodat ik kan zien hoe zij personaliseren.
Als ouder wil ik aankopen kunnen beperken zodat mijn kind niet alles in één keer uitgeeft.
Als ouder wil ik muntgeschiedenis kunnen bekijken zodat ik zicht heb op verdiensten.

Boom Royale integratie

Als ouder wil ik kunnen zien hoe coins worden gebruikt in Boom Royale zodat ik weet wat er gebeurt.
Als ouder wil ik spelstatistieken kunnen zien zodat ik weet hoeveel tijd mijn kind in het spel stopt.
Als ouder wil ik spelcontent kunnen beperken (bv. speeltijd) zodat ik grenzen kan stellen.

Sociale & educatieve features

Als ouder wil ik kunnen zien wat mijn kind leert over natuur zodat ik betrokken ben.
Als ouder wil ik updates zien over de schooltuin zodat ik weet hoe die evolueert.
Als ouder wil ik groepsactiviteiten kunnen zien zodat ik kan helpen met vervoer.
Als ouder wil ik belangrijke tuindagen in de agenda zien zodat we aanwezig kunnen zijn.
Als ouder wil ik een overzicht met alle taken van de maand zodat ik op tijd kan plannen.
Als ouder wil ik meldingen krijgen wanneer nieuwe taken beschikbaar komen zodat we snel kunnen kiezen.
Als ouder wil ik dat de app me waarschuwt bij slecht weer zodat we buitenwerk veilig uitvoeren.
Als ouder wil ik een chatmogelijkheid met de leraar voor snelle vragen.
Als ouder wil ik meerdere kinderen in één account beheren zodat ik alles overzichtelijk heb.

🧒 Kinderen (30 user stories)
Taken & agenda

Als kind wil ik een duidelijk overzicht van mijn taken zodat ik weet wat ik moet doen.
Als kind wil ik een melding krijgen wanneer een taak bijna klaar moet zijn zodat ik het niet vergeet.
Als kind wil ik foto’s kunnen uploaden als bewijs zodat ik kan laten zien wat ik heb gedaan.
Als kind wil ik uitleg-video’s kunnen kijken zodat ik taken goed kan uitvoeren.
Als kind wil ik zien hoeveel coins ik krijg voor een taak zodat ik gemotiveerd ben.
Als kind wil ik samen met een vriend taken kunnen doen zodat het leuker wordt.
Als kind wil ik streaks verdienen door elke week taken te doen zodat ik extra beloningen krijg.
Als kind wil ik badges verdienen voor speciale prestaties zodat ik trots kan zijn.

Avatar & shop

Als kind wil ik mijn eigen character kunnen maken zodat ik mezelf kan uitdrukken.
Als kind wil ik nieuwe haren, kleren en accessoires kunnen kopen zodat mijn avatar uniek is.
Als kind wil ik zeldzame outfits kunnen vrijspelen zodat ik iets speciaals heb.
Als kind wil ik zien hoeveel items ik al heb zodat ik mijn verzameling kan volgen.
Als kind wil ik seizoensgebonden outfits kunnen kopen zodat mijn avatar verandert door het jaar heen.
Als kind wil ik een outfit kunnen opslaan als favoriet zodat ik het snel kan wisselen.

Boom Royale

Als kind wil ik mijn coins kunnen gebruiken in Boom Royale zodat ik daar nieuwe dingen kan kopen.
Als kind wil ik boomkaarten kunnen kopen zodat ik sterker word in het spel.
Als kind wil ik gevechten kunnen doen tegen andere kinderen zodat ik kan winnen.
Als kind wil ik rankings kunnen zien zodat ik weet hoe goed ik ben.
Als kind wil ik coöperatieve gevechten kunnen doen zodat ik samen met vrienden kan spelen.
Als kind wil ik speciale schooltuin-bomen ontgrendelen zodat mijn deck uniek is.

Motivatie & feedback

Als kind wil ik complimenten van de leraar kunnen zien zodat ik me goed voel.
Als kind wil ik animaties krijgen wanneer ik coins krijg zodat het leuk voelt.
Als kind wil ik tussendoelen kunnen halen (bijv. 5 taken gedaan) zodat ik gemotiveerd blijf.
Als kind wil ik zien hoeveel ik al heb bijgedragen aan de tuin zodat ik trots kan zijn.
Als kind wil ik vrienden kunnen volgen zodat ik kan zien wat zij doen.
Als kind wil ik notificaties krijgen wanneer vrienden een taak afronden zodat ik gemotiveerd word.
Als kind wil ik een profielpagina hebben zodat ik kan laten zien wie ik ben.
Als kind wil ik mijn favoriete taken kunnen opslaan zodat ik ze sneller kies.
Als kind wil ik een leuke animatie zien wanneer ik een taak afrond zodat het voldoening geeft.
Als kind wil ik een verjaardagsbeloning krijgen zodat ik die dag iets extra’s kan.

We bouwen onze applicatie aan de hand van onze opgestelde User Story. Elke toevoeging aan de app begint met een User Story die is opgezet. Dit zorgt ervoor dat we altijd bouwen wat de gebruiker nodig heeft of wilt. We gebruiken als format 'Als [rol] wil ik [actie] zodat [waarom]'. Dit zorgt ervoor dat we altijd de focus houden op de eindgebruiker

### 1.3 A sprint planning is being held, and a sprint planning is made

Images showing a sprint planning we made for Sprint 1 starting the 17 of November. It shows the tasks assigned to each team member and at which date they are expected to work at their tasks.

<img width="924" height="967" alt="LO4 1 3 Proof1" src="https://github.com/user-attachments/assets/8946a1b6-351e-4494-bc7f-2840ea95fbe8" />
<img width="922" height="726" alt="LO4 1 3 Proof2" src="https://github.com/user-attachments/assets/f1797ea7-3ad3-45c0-8a9f-e5464b4f7b3d" />

### 1.4 The new software is smoke tested

<img width="985" height="709" alt="image" src="https://github.com/user-attachments/assets/04a6d00a-39c1-4909-b540-3cecd0ebcbb4" />

<img width="426" height="1093" alt="image" src="https://github.com/user-attachments/assets/11201c62-44e4-4a30-b34a-702951702753" />

Na elke release hebben we een smoke test gedaan. Dit is een korte check van de belangrijkste functies om te kijken of de app niet meteen ermee stopt na een update

### 2.1 A feature release has been realized

<img width="1238" height="962" alt="image" src="https://github.com/user-attachments/assets/42b04404-58ac-4359-b0c5-57629a238c5b" />

We hebben een volledige nieuwe functies (bijvoorbeeld het Frontend deel van de Avatar-module) afgerond en toegevoegd aan de hoofdversie van de software

### 2.2 An overview exists of all released user stories (and in which release)

User Story | Sprint / Release
-- | --
As a user, I want to create a new task with a title, description, date and timeframe so that I can plan my activities. | Sprint 1 – Release 1.0
As a user, I want to view an overview of all my tasks so that I can easily see what I need to do. | Sprint 1 – Release 1.0
As a user, I want my tasks to be stored in a database so that my data is saved and persists between sessions. | Sprint 2 – Release 1.1
As a user, I want to edit an existing task so that I can update task information when needed. | Sprint 2 – Release 1.1
As a user, I want to delete a task so that I can remove tasks that are no longer relevant. | Sprint 2 – Release 1.1
As a user, I want to register an account so that I can create a personal profile. | Sprint 3 – Release 1.2
As a user, I want to remain logged in using cookies so that I do not have to log in every time. | Sprint 3 – Release 1.2
As a user, I want to choose an avatar so that I can personalize my account. | Sprint 3 – Release 1.2

### 2.3 The backlog contains all the items for _a_ available development days per sprint * _n_ sprints * _m_ developers

<img width="713" height="1010" alt="image" src="https://github.com/user-attachments/assets/356c613c-1f75-4721-b452-25b214417dc2" />
<img width="709" height="1002" alt="image" src="https://github.com/user-attachments/assets/1aa3c389-6551-47c2-b196-29eb5660a731" />
<img width="707" height="1005" alt="image" src="https://github.com/user-attachments/assets/609d37ea-9cce-4256-a339-a465edbfff2e" />
<img width="705" height="224" alt="image" src="https://github.com/user-attachments/assets/05dbbdda-9035-4c31-94a3-a4995a15934b" />

Onze backlog is gevuld op basis van de beschikbare capaciteit. We hebben berekend hoeveel ontwikkelingsdagen we hebben per sprint, vermenigvuldigd met het aantal ontwikkelaars. Dit zorgde voor een realistische planning waarbij de backlog groot genoeg is voor de gehele tijd dat we aan het project werkten. Ook hebben we 90 user stories die ons genoeg werk gaven voor meerdere sprints.

### 2.4 The new software is tested locally (system test)

<img width="1248" height="819" alt="image" src="https://github.com/user-attachments/assets/4a365fcc-48cc-4199-82b9-ee16ae724295" />

### 2.5 A release has been rolled-back to an earlier stable version

<img width="1244" height="911" alt="image" src="https://github.com/user-attachments/assets/a255c90f-9242-42d4-8643-03af6bb1fd33" />

Toen een update (Pull request #23) voor problemen zorgde, hebben we direct een Roll-back uitgevoerd (Pull request #24) om terug te keren naar de laatste stabiele versie. Dit bewijst dat we snel fouten ongedaan kunnen maken als dit nodig is.

### 2.6 A hotfix release has been realized

<img width="1234" height="1250" alt="image" src="https://github.com/user-attachments/assets/c9269c46-4875-419f-bd25-3c35d7ee889e" />
<img width="985" height="1214" alt="image" src="https://github.com/user-attachments/assets/52b1afa9-e00a-4bf0-829a-51ba90d48da0" />
<img width="917" height="816" alt="image" src="https://github.com/user-attachments/assets/c25d935d-719f-4f4f-9776-d9c3f2948d60" />

Toen de pipeline kapot ging, hebben we een hotfix uitgevoerd die nodig was buiten de normale planning, zodat het ontwikkelingsproces niet stil kwam liggen en iedereen nog door kon.

### 2.7 Project documentation has been updated for every release (to support onboarding a new developer / tester)

<img width="676" height="1147" alt="LO4 2 7 Proof1" src="https://github.com/user-attachments/assets/e29e864b-26b3-4c41-97c0-9d10963ecabd" />

Bij elke release houden we documentatie bij. Hierdoor kan een nieuwe developer direct zien hoe de nieuwste versie van de software lokaal gedraaid moet worden. De bijgesloten foto van de readme geeft instructies hoe een gebruiker de repositories moet clonen, opzetten, en laten draaien.

### 2.8 The new software is tested with the end user (acceptance test)

<img width="658" height="1087" alt="image" src="https://github.com/user-attachments/assets/7865430d-e0db-46c6-8307-c62745dc78ed" />
<img width="750" height="1000" alt="image" src="https://github.com/user-attachments/assets/886e6f01-47ef-4551-9b70-8bd80ee6bf66" />
<img width="750" height="1000" alt="image" src="https://github.com/user-attachments/assets/1eb2e382-b5d4-451c-863c-acc7b1b1e7f5" />
<img width="750" height="1000" alt="image" src="https://github.com/user-attachments/assets/d6e3e6a9-e4c9-4c4c-8a49-aa982aeef7bb" />
<img width="1027" height="1240" alt="image" src="https://github.com/user-attachments/assets/98dd8d60-b861-4018-946f-4ace67871cf9" />
<img width="1027" height="937" alt="image" src="https://github.com/user-attachments/assets/09cdef91-5cb3-4316-82e6-818732057c41" />


Om te controleren of de applicatie wel goed aansluit bij wat de doelgroep wilt, hebben we een acceptatietest uitgevoerd bij basisschool Het Kompas en bij familie die ook binnen de doelgroep valt. Hierbij hebben we een onderwijsassistent, 2 leraren en meerdere leerlingen de applicatie en het prototype laten testen en hier nuttige feedback uit verzameld.



### 3.1 A (release schedule) planning is made for the long run, coördinated with the end user and developers

//

## Learning outcome 5

### 1.1 Unit tests are executed locally inside the IDE

<img width="1415" height="617" alt="image" src="https://github.com/user-attachments/assets/968fcdf0-23d3-462b-8416-2020cf048bde" />

### 2.1 Unit tests are automatically executed inside the development pipeline

<img width="1259" height="546" alt="image" src="https://github.com/user-attachments/assets/5b90c012-e859-496a-bb76-5d698c534abd" />

### 2.2 A linter is added to the pipeline and adjusted in accordance to the teams coding standard

<img width="569" height="758" alt="image" src="https://github.com/user-attachments/assets/b80db9be-e4e0-4429-9ce5-03b3631ea795" />

<img width="890" height="704" alt="image" src="https://github.com/user-attachments/assets/afbd1558-831d-4f72-a1a1-2899649e63b0" />

<img width="1250" height="760" alt="image" src="https://github.com/user-attachments/assets/7ae239ad-62ca-4525-943d-ff4692a501ce" />

### 2.3 An advanced static code analysis tool is run by the CI pipeline reporting code metrics such as: code smells and cyclomatic complexity, code coverage

<img width="1340" height="567" alt="image" src="https://github.com/user-attachments/assets/60ec54ff-e650-4e18-b04b-14f960a57378" />

<img width="1182" height="206" alt="image" src="https://github.com/user-attachments/assets/b471ccee-7aee-40d8-9083-d630d847e7c8" />

<img width="1320" height="670" alt="image" src="https://github.com/user-attachments/assets/f6ffbd3d-b86b-4aa9-8866-9f22f5fc79f5" />

<img width="1290" height="780" alt="image" src="https://github.com/user-attachments/assets/7bee888b-3ab6-4582-86a0-1e6043732980" />

### 3.1 Every sprint, the code coverage is increased, proven with output of metric tools

N/A