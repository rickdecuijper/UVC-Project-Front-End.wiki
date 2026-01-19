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

### 2.1 Developers are informed when a build fails

### 2.2 The development pipeline produces working software

### 2.3 The operation of the pipeline is made clear by means of a UML sequence diagram

### 2.4 The software code is packaged, tested, and deployed with all the required dependencies e.g. using Docker (containerization is applied)

### 3.1 Environmental parameters are managed separately

## Learning outcome 4

### 1.1 The software is released to the end user

//

### 1.2 Every release is based on well formatted user stories

<FOTO VAN DE USER STORIES OF GITHUB ISSUES>

We bouwen onze applicatie aan de hand van onze opgestelde User Story. Elke toevoeging aan de app begint met een User Story die is opgezet. Dit zorgt ervoor dat we altijd bouwen wat de gebruiker nodig heeft of wilt.

### 1.3 A sprint planning is being held, and a sprint planning is made

Images showing a sprint planning we made for Sprint 1 starting the 17 of November. It shows the tasks assigned to each team member and at which date they are expected to work at their tasks.

<img width="924" height="967" alt="LO4 1 3 Proof1" src="https://github.com/user-attachments/assets/8946a1b6-351e-4494-bc7f-2840ea95fbe8" />
<img width="922" height="726" alt="LO4 1 3 Proof2" src="https://github.com/user-attachments/assets/f1797ea7-3ad3-45c0-8a9f-e5464b4f7b3d" />

### 1.4 The new software is smoke tested

<img width="426" height="1093" alt="image" src="https://github.com/user-attachments/assets/11201c62-44e4-4a30-b34a-702951702753" />

Na elke release hebben we een smoke test gedaan. Dit is een korte check van de belangrijkste functies om te kijken of de app niet meteen ermee stopt na een update

### 2.1 A feature release has been realized

<img width="1238" height="962" alt="image" src="https://github.com/user-attachments/assets/42b04404-58ac-4359-b0c5-57629a238c5b" />

We hebben een volledige nieuwe functies (bijvoorbeeld het Frontend deel van de Avatar-module) afgerond en toegevoegd aan de hoofdversie van de software

### 2.2 An overview exists of all released user stories (and in which release)



### 2.3 The backlog contains all the items for _a_ available development days per sprint * _n_ sprints * _m_ developers

<img width="713" height="1010" alt="image" src="https://github.com/user-attachments/assets/356c613c-1f75-4721-b452-25b214417dc2" />
<img width="709" height="1002" alt="image" src="https://github.com/user-attachments/assets/1aa3c389-6551-47c2-b196-29eb5660a731" />
<img width="707" height="1005" alt="image" src="https://github.com/user-attachments/assets/609d37ea-9cce-4256-a339-a465edbfff2e" />
<img width="705" height="224" alt="image" src="https://github.com/user-attachments/assets/05dbbdda-9035-4c31-94a3-a4995a15934b" />

Onze backlog is gevuld op basis van de beschikbare capaciteit. We hebben berekend hoeveel ontwikkelingsdagen we hebben per sprint, vermenigvuldigd met het aantal ontwikkelaars. Dit zorgde voor een realistische planning waarbij de backlog groot genoeg is voor de gehele tijd dat we aan het project werkten.

### 2.4 The new software is tested locally (system test)

//

### 2.5 A release has been rolled-back to an earlier stable version

<img width="1244" height="911" alt="image" src="https://github.com/user-attachments/assets/a255c90f-9242-42d4-8643-03af6bb1fd33" />

Toen een update (Pull request #23) voor problemen zorgde, hebben we direct een Roll-back uitgevoerd (Pull request #24) om terug te keren naar de laatste stabiele versie. Dit bewijst dat we snel fouten ongedaan kunnen maken als dit nodig is.

### 2.6 A hotfix release has been realized

<img width="1234" height="1250" alt="image" src="https://github.com/user-attachments/assets/c9269c46-4875-419f-bd25-3c35d7ee889e" />
<img width="985" height="1214" alt="image" src="https://github.com/user-attachments/assets/52b1afa9-e00a-4bf0-829a-51ba90d48da0" />
<img width="917" height="816" alt="image" src="https://github.com/user-attachments/assets/c25d935d-719f-4f4f-9776-d9c3f2948d60" />

Toen de pipeline kapot ging, hebben we een hotfix uitgevoerd die nodig was buiten de normale planning, zodat het ontwikkelingsproces niet stil kwam liggen en iedereen nog door kon.

### 2.7 Project documentation has been updated for every release (to support onboarding a new developer / tester)

<FOTO VAN DE README.md WAAR STAAT HOE WE DE BACKEND EN FRONTEND MOETEN OPSTARTEN>

Bij elke release houden we documentatie bij. Hierdoor kan een nieuwe developer direct zien hoe de nieuwste versie van de software lokaal gedraaid moet worden

### 2.8 The new software is tested with the end user (acceptance test)

//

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