# Dag 1 (22 november)

Vandaag heb ik een start React project aangemaakt en een useState() geprobeerd om een div te tonen. Verder heb ik gekeken hoe ik de LastFM API implementeer in React, omdat de structuur natuurlijk anders is. Ik heb een mapje gemaakt voor de componenten en een .env file toegevoegd.


# Dag 2 (23 november)

Ik had een Filter component gemaakt, maar ik uiteindelijk die code toch in App.js geplaatst. Dit omdat ik de useStates van de filters nodig heb voor de TopArtists en TopSongs components. Tenslotte heb ik de wiki geupdate.

Ik wil dat TopArtists en TopSongs components reloaden als de username veranderd wordt. Dat gebeurt ook, maar als er een onbekende username wordt ingevuld, dan spammed de fetch 404 errors.


# Dag 3 (24 november)

Vandaag heb ik geprobeerd mijn barchart van frontend-data in dit project te zetten. Dit is nog niet gelukt.

# Dag 4 (25 november)

Vandaag heb ik voor elkaar gekregen een piechart te implenteren in React.
Uiteindelijk wil ik voor elkaar krijgen dat dit geupdate wordt aan de hand van de ingevulde username.

# Dag 5 (26 november)

Vandaag is het gelukt om de barchart toe te voegen. Probleem is nu wel dat de barchart en piechart niet direct inladen, terwijl de gegevens wel inladen als het console.log. Ook ik heb routing toegevoegd. Op de homepage kan de gebruiker zijn LastFM gebruikersnaam invullen, de hoeveelheid artiesten/liedjes per grafiek invullen en de luister periode. Zodra er op "Show stats" wordt geklikt, wordt er gelinkt naar "/usergraphs". Verder was het mogelijk letters in te vullen bij de limit input bij de filters. Dit was gek, omdat het type "numbers" is. Dit heb ik [gefixed](https://stackoverflow.com/questions/43067719/how-to-allow-only-numbers-in-textbox-in-reactjs).

# Dag 6 (29 november)

Door gebruik te maken van een setTimeout(), laden beide grafieken nu correct in. Ook had ik het probleem dat grafieken meer dan 1 keer werden ingeladen. 
Dit heb ik opgelost door .remove() te gebruiken.

Bij frontend-data kreeg ik feedback dat de kleuren die ik gebruikte in mijn grafieken eigenlijk geen betekenis hadden. Ik heb dus gebruik gemaakt van de [color-hash package](https://github.com/zenozeng/color-hash), die een kleur genereert op basis van een string. 
Voor de tekst op de grafiek worden deze hex codes [geinvert](https://stackoverflow.com/questions/35969656/how-can-i-generate-the-opposite-color-according-to-current-color). Verder heb ik de wiki geupdate en de styling aangepast.

# Dag 7 (30 november)

Vandaag heb ik geprobeerd om de switch bij de barchart weg te werken. Ik heb gekeken naar [toegankelijke kleuren](http://www.sussex.ac.uk/tel/resource/tel_website/accessiblecontrast/?q=FFFFFF~003b49~1d4289~94a596~e56db1~d3273e~00bfb2~d6d2c4~ffc845~dc582a~41b6e6~1b365d~be84a3~5d3754~7da1c4~f2c75c~d0d3d4~007a78~000000), de styling aangepast en de READ.ME geupdate. Verder heb ik [localStorage](https://blog.logrocket.com/using-localstorage-react-hooks/) toegevoegd, zodat ingevulde gegevens (zoals username) worden opgeslagen als de pagina gerefreshed wordt.

# Dag 8 (1 december)

Vandaag heb ik geprobeert mijn app te deployen via Netlify. Dit was niet gelukt, dus ik heb Vercel gebruikt en dat werkt [wel](https://frontend-applications-inky.vercel.app/). Ik had een issue, maar dat had ik [gefixed](https://github.com/vercel/vercel/discussions/5566). 

Ik heb de functies TopArtists en TopSongs meer opgesplitst in losse functies. Ook ben ik begonnen aan een pop-up met artiesten info. Deze pop-up verschijnt zodra je op een artiest in de legenda klikt.

Verder heb ik [feedback](https://github.com/Txai-HvA/frontend-applications/wiki/6-Peer-Review) gegeven en gekregen van Maylinn en Jordy. Aan de hand van de feedback heb ik:
- alle files uit de my-app folder gehaald
- css bestanden in de component map verplaatst naar een apart css mapje
- Link naar de live demo in de about gezet 
- Afbeelding (gifje) in mijn READ.ME gezet
- Deployment pagine gemaakt

# Dag 9 (2 december)

.


# Dag 10 (3 december)

.