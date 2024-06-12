# Analyseren

[Exploration](https://github.com/MokhtarAkle/personal-site/wiki/Exploration)

# Ontwerpen
[Designs](https://github.com/MokhtarAkle/personal-site/wiki/Designs#schetsen-persoonlijke-site)
# Bouwen

Na gekozen te hebben voor threlte als basis van mijn project ben ik begonnen met het project opzetten. Ik heb uiteraard voor svelte gekozen als framework en heb met hun npx command een nieuw project opgezet volgens geleerde standaarden. Na de basisstructuur opgezet te hebben ben ik begonnen met threlte installeren en initialiseren. De installatie bestond uit de core en extras modules downloaden via npm en een toevoeging aan svelte.config om te voorkomen dat three.js niet als een externe dependency wordt gezien tijdens het bouwen van de website met SSR. Threlte heeft ook een aanbevolen bestand structuur voor de vele componenten die nodig zijn om een 3d object te weergeven. Hiervoor heb ik buiten de gewoonlijke +page.svelte in mijn routes, ook een Scene.svelte bestand. Ten slotte moest ik de scene importeren naar mijn page.svelte. Dit word gedaan door het Canvas element van threlte te gebruiken om vervolgens de Scene.svelte hierin te plaatsen als component.

_Initiele opzet project_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/bc63eb36-13be-45d0-be55-7793478d9b18)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/5ad53a5c-2bf5-46dc-bbd6-76e8e8e7b5fd)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/2e43db11-207c-4485-a4fa-e4b07fae61ce)

Nu moest ik een object toevoegen aan de scene om te weergeven en een camera om deze te bekijken. Dit is makkelijk gemaakt met threlte door een Mesh object toe te voegen. Omdat ik cubes wil voor de verschillende websites kan ik gebruik maken van het BoxGeometry object om een cube op te stellen. Ook wilde ik uiteraard de websites weergeven in de cubes dus ben ik gaan uitvogelen hoe ik dit zou kunnen toevoegen. Threlte maakt dit ook makkelijk door de Three.js textureLoader te versimpelen waardoor je gemakkelijk foto's kan gebruiken als texture voor een object. De textures laad je in met de texture loader en voeg je toe aan een variabele. Vervolgens kan je de Mesh.standardMaterial definen per cube en de textures hier aan mappen. Vervolgens attach je de materials aan de cubes, op deze manier kan je elke kant individueel definieren.

_Texture implementatie_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/96b3385c-16b9-41e5-a779-810410306067)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/0a673757-9ec6-4e51-9bb8-ed6d56490c78)

Ik had uiteraard ook een manier nodig om de content te weergeven. Hiervoor maak je gebruik van een PerspectiveCamera object. Deze importeer je en voeg je  toe aan je scene met de gewenste opties. Voor deze eerste implementatie heb ik deze statisch een positie gegeven met een uitkijk op de cube. Ook had ik een lichtbron nodig dus heb ik een directionalLight toegevoegd, een licht dat een schaduw achterlaat. Ten slotte heb ik verschillende events toegevoegd om te testen en te leren wat mogelijk is.

_Camera en experimentatie_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/5cd2b29a-e28e-4412-bde8-f819069f4b71)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/c61c652d-17b6-47aa-8e42-3a3a62384514)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/2bfba0c1-7c87-4ca7-bef4-db33fd983ffc)

Na meer documentatie te lezen realiseerde ik me dat het een best-practice was om de camera in een los bestand op te zetten dus heb ik deze verplaatst. Ik wilde natuurlijk ook interactiviteit dus heb ik Orbitcontrols toegevoegd aan de Orthographic camera waardoor je de camera met de muis kan rond verplaatsen in 3d. Beide componenten horen bij threlte en voeg je toe aan een html bestand waarna je deze verschillende opties kan meegeven. Wel is het belangrijk dat je de OrbitControls extend in de page.svelte om deze werkend te krijgen in je project.

_Implementatie interactiviteit_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/89daa351-9be7-4bb9-91e9-b3068ad29098)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/e6243237-5631-4885-a57a-59ec0ea62a89)

Ik wilde nu meerdere cubes toevoegen om de verschillende websites hun eigen textures en plaats te geven. Om de ruimte te verduidelijken heb ik er voor gekozen om een grid toe te voegen. De grid is ook een ingebouwd threlte object waardoor je deze makkelijk importeert en je gewenste opties meegeeft. Gebaseerd op mijn huidige begrip moet je de textures allemaal individueel met de textureloader initialiseren en toevoegen als material. Hetzelfde geldt voor de verschillende cubes dus ik heb de verschillende texture images geimporteerd en toegevoegd aan de boxes. Vervolgens heb ik de boxes een andere positie gegeven op het grid om een circel te vormen met alle websites. Ten slotte heb ik on:click events toegevoegd voor in en uit zoomen.

_Opzet meerdere cubes, textures en grid_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/3c1ba78c-1818-4427-a842-a2a58f249420)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/d3a5b997-8ac6-4f3b-ae47-9cff65c6fa04)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/8e8e578b-1805-4838-8204-67e926eddab0)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/25f52905-3b32-4ad8-b64c-788eb9fb6c60)

Om de toekomstige cubes dynamisch textures te geven heb ik besloten de github API te gebruiken om mijn repos op te halen. Hieruit wil ik thumbnails ophalen gebaseerd op de site link om deze te weergeven als een textujre. Om deze data op te halen heb ik gebruik gemaakt van een simpele fetch waarmee ik alle repos geregistreerd op mijn naam heb opgehaald en heb gemapd naar een nieuw object. Ik check daarna de namen van de repos op speciale karakters waarna ik deze vervang.

_Github API implementatie_  
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/04aeaebe-c71f-4ead-b99c-bea6e2d8af27)
![image](https://github.com/MokhtarAkle/personal-site/assets/45001009/ac7598ad-7950-4d4d-9645-03ce6124ded5)



# Integreren

De site is live gezet met vercel met gebruik van de svelte auto-adapter.
# Testen