# React

## useState()

Met de useState Hook kunnen we de state in een function component volgen. State verwijst over het algemeen naar data of properties die in een applicatie moeten worden gevolgd. 

**Voorbeeld**

```javascript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("");
}

```

De eerste waarde, color, is de huidige state. De tweede waarde, setColor, is de functie die wordt gebruikt om de state bij te updaten.

## useEffect()

De functie die aan useEffect wordt doorgegeven, wordt uitgevoerd nadat de render op het scherm is gecommit.

Standaard wordt useEffect na elke voltooide render uitgevoerd, maar je kunt ervoor kiezen ze alleen te activeren wanneer bepaalde waarden zijn gewijzigd.

**Voorbeeld uit mijn code**

```javascript
    useEffect(() => {
        fetch(`https://ws.audioscrobbler.com/2.0/?method=user.getTopArtists&user=${userName}&api_key=${apiKey}
      &limit=${limit}&period=${period}&nowplaying=true&format=json`)
            .then((response) => {
                if (response.ok) {
                    //Checks whether the HTTP response is okay
                    return response.json(); //Extract the JSON from the response
                }
                throw new Error('error');
            })
            .then((data) => updateTopsingleArtistData(data))
            .catch(() =>
                updateTopsingleArtistData({
                    error: 'Whoops! Something went wrong with Last.fm',
                })
            );
    }, [apiKey, userName, limit, period]);
```

## StrictMode 

StrictMode is een tool om potentiële problemen in een applicatie aan te geven. StrictMode geeft geen zichtbare UI weer. Het activeert extra checks en warnings voor zijn nakomelingen (React, 2021). 


## Routing 

### BrowserRouter 

BrowserRouter is een router implementatie die de HTML5 history API (pushState, ReplaceState en de popstate-gebeurtenis) gebruikt om jouw UI gesynchroniseerd te houden met de URL. Het is de parent component die wordt gebruikt om alle andere componenten op te slaan (ReactJS, 2021). 

```javascript
ReactDOM.render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
  document.getElementById('root')
);
```

### Route

Route is een component die een bepaalde UI weergeeft wanneer het path overeenkomt met de huidige URL (ReactJS, 2021).

```javascript
<Route path="/userstats" element={
  <div>
  </div>
} />
```

### Link

De Link component wordt gebruikt om links naar verschillende routes te maken en de navigatie voor de applicatie te implementeren. Het werkt als een HTML-anchor tag (ReactJS, 2021).

```javascript
<div>
  <Link to="/userstats">Show user stats</Link>
  <Link to="/genrestats">Show genre stats</Link>
</div>
```
