# React


## Components

Met componenten kan je de UI opsplitsen in onafhankelijke, herbruikbare delen en elk afzonderlijk stukje bekijken (React, 2021)

In de code hieronder zijn bijvoorbeeld TopSongs en TopArtists components.

```javascript
import { TopArtists } from './components/LastFMData/TopArtists';
import { TopSongs } from './components/LastFMData/TopSongs';

return (
    <div className="App">
      <Header title="LastFM Data"/>
     
      <Routes>
        <Route path="/" element={
          <form className="filters">
            <label>Show the top </label>
            <input type="number" pattern="/[0-9]+/" placeholder="20" min="5" max="20" id="filterLimit" onChange={e => limitHandler(e)} value={isLimit}/> 
            <label> favorite artists and songs from user </label>
            <input type="text" id="filterUserName" placeholder="Your LastFM Username" onChange={e => userNameHandler(e)} value={isUserName}/>
            <label> and genre </label>
            <select name="filterGenre" id="filterGenre" onChange={e => genreHandler(e)} value={isGenre}>
               {genres.map((d) => {
                   return (<option value={d.value}>{d.text}</option>)
               })}
            </select>
            <label> in the last </label>    
            <select name="filterPeriod" id="filterPeriod" onChange={e => periodHandler(e)} value={isPeriod}>
               {periods.map((d) => {
                   return (<option value={d.value}>{d.text}</option>)
               })}
            </select>
            <div>
              <Link to="/userstats">Show user stats 📊</Link>
            </div>
        </form>
        } />
        <Route path="/userstats" element={
          <div id="stats">
            <h2><a href={`https://www.last.fm/user/${isUserName}`}>{isUserName}'s stats 📊</a></h2>
            <TopSongs apiKey={process.env.REACT_APP_KEY} userName={isUserName} limit={isLimit} period={isPeriod}/>
            <TopArtists apiKey={process.env.REACT_APP_KEY} userName={isUserName} genre={isGenre} limit={isLimit} period={isPeriod}/>
          </div>
          } />
      </Routes>
    </div>
  );
``` 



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

## localStorage

localStorage is een van de 2 mechanismen van de web opslag van een browser. Met localStorage kunnen gebruikers data opslaan als key-value paren in de browser om later te gebruiken. Het andere mechanisme is sessionStorage, dat data in de browseropslag bewaart zolang het huidige browser tabblad actief is. In tegenstelling tot sessionStorage wist localStorage geen gegevens wanneer de browser wordt gesloten. Dit maakt het ideaal voor het bewaren van gegevens die niet gebonden zijn aan het huidige browsertabblad (Mojeed, 2021). 

**useLocalStorage.js**

```javascript
function getStorageValue(key, defaultValue) {
  // getting stored value
  const saved = localStorage.getItem(key);
  const initial = JSON.parse(saved);
  return initial || defaultValue;
}

export const useLocalStorage = (key, defaultValue) => {
  const [value, setValue] = useState(() => {
    return getStorageValue(key, defaultValue);
  });

  useEffect(() => {
    // storing input name
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
};
```

**App.js**

```javascript
const [isLimit, setLimit] = useLocalStorage("limit", "5");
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