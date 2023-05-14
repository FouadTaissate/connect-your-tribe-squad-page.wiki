# Analyseren
Bij het beginnen van de opdracht ben ik in de analyse fase begonnen met het lezen van de meegeleverde [INSTRUCTIONS.md](https://github.com/fdnd-task/connect-your-tribe-squad-page/blob/main/docs/INSTRUCTIONS.md) document. Daaruit heb ik het volgende begrepen:

Voor deze leertaak heb ik begrepen dat de opdracht is dat we een overzichtspagina maken met kaartjes van elke member in de API van de opleiding. Elke student heeft een eigen member op zijn of haar naam en die draagt allerlei verschillende data. Met deze opdracht is het dus de bedoeling dat je meerdere members per squad page laat zien en de data die in de API zit laat vertonen in een kaartje.

We moesten ook de pagina maken met Node js en ejs zoals in de vorige sprint met onze visitekaartjes. Het zal dus ongeveer hetzelfde zijn qua code maar dan wel anders want nu moeten we andere data laten kunnen zien op basis van de query parameter in de url van de API. Ik zat ook te denken om een filter systeem toe te voegen aan me website zodat het fijner is om te bekijken en een paar ideeën schrijven in mijn ontwerp.

# Ontwerp
In de ontwerpfase heb ik een ontwerp gemaakt op papier op school:
![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/3a266810-192e-4025-9bcc-e3d82b8954fe)

Ik heb een beetje afgeweekt van mijn ontwerp in mijn laatste versie van de squadpage omdat er sommige dingen niet in de API gestopt kon worden of te lastig waren. Ik ben er wel voor gegaan dat op een desktop normaal 3 rijen naast elkaar staan omdat ik 4 te krap vond en 2 te klein. Verder heb ik de filter en sort functie samen in een dropdown neergezet omdat ik het gevoel had dat het niet nodig was om ze in aparte dropdowns neer te zetten.

# Bouwen
Ik heb EJS syntax gebruikt en daarmee kan ik gegevens uit de API halen die ik nodig heb en de partials meegeven in mijn EJS bestand.
![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/176645d6-1ba3-43d2-a56d-172179c84fb3)

Met de volgende code laad ik partials in. Partials zijn stukken code in een apart bestand waarvan je heel zeker weet dat ze vaker terug komen en hoef je dus niet meerdere keren al je code in de head copy pasten en in meerdere bestanden plakken. Wanneer code in een partial staat hoef je hem enkel alleen aan te roepen en de code is al gelinkt aan het bestand waar je hem hebt aangeroepen.
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/5ed836a9-107b-4c57-b4ed-9124bcfd4c6a)
![image](https://github.com/FouadTaissate/connect-your-tribe-profile-card/assets/112860051/4335f336-93c5-4217-abbc-21bdc6b11c15)

**For each loop**
In mijn code zit een for each statement. Deze for each loop loopt door de api en geeft "voor elke"/"for each" bestaande member de code die ik in de foreach loop schrijf. Dus dan krijg je voor elke member per squad een kaartje:

![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/54276911-9734-44d3-ad2b-e3d6afb387a8)

Hierboven zit ook een if else statement in, en dat zorgt ervoor dat als er bij een persoon geen link zit bij 
![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/3d940105-2709-4d36-b5bb-2503b70ecc56) in de API dat er dan een placeholder image wordt gebruikt die ik in mijn /assets folder heb zitten die in /public staat.

**Filter**
In mijn code heb ik een filter functie aangemaakt. Ik had serverside en clientside code beide nodig om het te kunnen maken.
![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/e8e6970d-cc28-43f4-8533-b4bced5568de)

^ is in /partials het bestand genaamd head.ejs en hier kan je de dropdown en het filtersysteem dat clientside is vinden.
![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/f32ed20a-e910-47b5-a026-5341bc724651)

^hierboven kan je de serverside code zien die ik nodig had om het filtersysteem te kunnen laten werken. Ik heb een switch case gebruikt voor de sort functie omdat dat makkelijker was om te gebruiken en het is ook netjes in de code.

![image](https://github.com/FouadTaissate/connect-your-tribe-squad-page/assets/112860051/0df6ad07-c486-4d93-a0f9-7c8b52287006)

Ik wilde de onderste manier gebruiken om mijn code te gebruiken maar het was niet gelukt. Ik zet het wel als een issue neer zodat ik het de volgende keer als ik het dan wel precies weet hoe ik het moet gebruiken het dan wel kan toepassen.

# Integreren
Voor het integreren van het project heb ik gebruik gemaakt van github desktop en de cyclic app. Dankzij de cyclic app heb ik mijn site live kunnen zetten en is deze te vinden via deze link: [https://busy-plum-duckling-sock.cyclic.app/](https://busy-plum-duckling-sock.cyclic.app/)

# Testen
We zaten samen in een groep van 4 met allemaal onze eigen squadpage, maar die van [Rick Vellingaa](https://github.com/RickVellingaa/connect-your-tribe-squad-page) had het meeste positiviteit gekregen toen we onze websites allemaal aan elkaar hadden laten zien. Zijn website kun je hier vinden: [https://viridian-camel-boot.cyclic.app/](https://viridian-camel-boot.cyclic.app/)