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

.

# Dag 8 (1 december)

.

# Dag 9 (2 december)

.


# Dag 10 (3 december)

.