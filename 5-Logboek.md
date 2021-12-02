# Dag 1 (22 november)

Vandaag heb ik een start React project aangemaakt en een useState() geprobeerd om een div te tonen. Verder heb ik gekeken hoe ik de LastFM API implementeer in React, omdat de structuur natuurlijk anders is. Ik heb een mapje gemaakt voor de componenten en een .env file toegevoegd.

```javascript
export const RecentTracks = ({ apiKey, userName }) => {
  const [lastFMData, updatelastFMData] = useState({});
  
  useEffect(() => {
    fetch(`https://ws.audioscrobbler.com/2.0/?method=user.getRecentTracks&user=${userName}&api_key=${apiKey}&limit=1&nowplaying=true&format=json`)
      .then(response => {
        if (response.ok) {//Checks whether the HTTP response is okay
          return response.json();//Extract the JSON from the response
        }
        throw new Error('error');
      })
      .then(data => updatelastFMData(data))
      .catch(() =>
        updatelastFMData({ error: 'Whoops! Something went wrong with Last.fm' })
      );
  }, []);
  
  const buildLastFmData = () => {
    const { error } = lastFMData;

    if (error) {
      return <p>{error}</p>;
    } else {
      const recentTrack = lastFMData?.recenttracks?.track;

      if (!recentTrack) {
        return <p>Loading</p>;
      }
    
      const [
        { name: songName, artist: { '#text': artistName } = {} } = {}
      ] = recentTrack;
    
      return <p>Currently listening to: {songName} by {artistName}</p>;
    }
  };

  return buildLastFmData();
};
```

# Dag 2 (23 november)

Ik had een Filter component gemaakt, maar ik uiteindelijk die code toch in App.js geplaatst. Dit omdat ik de useStates van de filters nodig heb voor de TopArtists en TopSongs components. Tenslotte heb ik de wiki geupdate.

Ik wil dat TopArtists en TopSongs components reloaden als de username veranderd wordt. Dat gebeurt ook, maar als er een onbekende username wordt ingevuld, dan spammed de fetch 404 errors.

# Dag 3 (24 november)

Vandaag heb ik geprobeerd mijn barchart van frontend-data in dit project te zetten. Dit is nog niet gelukt.

# Dag 4 (25 november)

Vandaag heb ik voor elkaar gekregen een piechart te implenteren in React.
Uiteindelijk wil ik voor elkaar krijgen dat dit geupdate wordt aan de hand van de ingevulde username.

```javascript
  const createPieChart = () => {
    const { error } = lastFMData;

    if (error) {
      return <p>{error}</p>;
    } else {
      const topArtists = lastFMData?.topartists?.artist;

      if (!topArtists) {
        return <p>Loading</p>;
      }

      let topArtistsNew = [];

      topArtists.map((d) => {
        topArtistsNew.push({
          artistName: d.name,
          value: d.playcount,
          url: d.url,
          image: d.image[2]["#text"]
        })
      });

      let width = 500;
      let height = 500;
      //The radius of the pieplot is half the width or half the height (smallest one)
      let outerRadius = Math.min(width, height) / 2;

      //ordinalScalePie, where each slice has a different color depending on playCount
      let ordinalScalePie = d3.scaleOrdinal()
        .domain(topArtistsNew)
          .range(["#cdf564", "#4100f5", "#cb1582", "#191414", "#ffffff"]);

      //ordinalScaleText, where text has different colors depending on playCount
      let ordinalScaleText = d3.scaleOrdinal()
        .domain(topArtistsNew)
          .range(["#4100f5", "#cdf564", "#a5ffef", "#ffffff", "#191414"]);


      //Removes the old svg
      d3.select('#userArtistPieChart')
        .select('svg')
        .remove();

      //Creates new svg
      const svg = d3
        .select('#userArtistPieChart')
        .append('svg')
          .attr('width', width)
          .attr('height', height)
          .append('g')
            .attr('transform', `translate(${width / 2}, ${height / 2})`);

      //Creates the circle
      //where .innerRadius() is the hole in the middle
      //and where .outerRadius() is the actual radius of the circle
      const arcGenerator = d3.arc().innerRadius(90).outerRadius(outerRadius);

      const pieGenerator = d3
        .pie()
        .padAngle(0)
        .value((d) => d.value);

      const userArtistPieChartSVG = svg
        .selectAll()
        .data(pieGenerator(topArtistsNew))
        .enter();

      //Append arcs
      userArtistPieChartSVG
        .append('path')
          .style('fill', (_, i) => ordinalScalePie(i))
            .transition()
              .delay((d, i) => i * 500)
            .attr('d', arcGenerator)
            .style("opacity", "1");

      //Append text labels
      userArtistPieChartSVG
        .append('text')
          .transition()
            .delay((d, i) => i * 500)
          .attr('text-anchor', 'middle')
          .attr('alignment-baseline', 'middle')
          .text((d) => d.data.value)
            .style('fill', (_, i) => ordinalScaleText(i))
            .attr('transform', (d) => `translate(${arcGenerator.centroid(d)})`);//used to compute the midpoint of the centerline of the arc


      return (<div id="userArtistContainer"> 
                <div>
                  <label>Top Artists</label>
                  <div id="userArtistPieChart" />
                </div>
                <ul id="userArtistLegend">
                  {topArtistsNew.map((d, i) => {
                    return (<li>
                              <a href={d.url}>
                                <span style={{color: "transparent", textShadow: `0 0 0 ${ordinalScalePie(i)}`}}>🎵</span> #{i+1} {d.artistName} 
                              </a>
                            </li>)
                  })}
                </ul>
              </div>);
    }    
  };
```

# Dag 5 (26 november)

Vandaag is het gelukt om de barchart toe te voegen. Probleem is nu wel dat de barchart en piechart niet direct inladen, terwijl de gegevens wel inladen als het console.log. Ook ik heb routing toegevoegd. Op de homepage kan de gebruiker zijn LastFM gebruikersnaam invullen, de hoeveelheid artiesten/liedjes per grafiek invullen en de luister periode. Zodra er op "Show stats" wordt geklikt, wordt er gelinkt naar "/userstats". Verder was het mogelijk letters in te vullen bij de limit input bij de filters. Dit was gek, omdat het type "numbers" is. Dit heb ik [gefixed](https://stackoverflow.com/questions/43067719/how-to-allow-only-numbers-in-textbox-in-reactjs).

```javascript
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
            <TopArtists apiKey={process.env.REACT_APP_KEY} userName={isUserName} limit={isLimit} period={isPeriod}/>
          </div>
          } />
      </Routes>
    </div>
  );
```

# Dag 6 (29 november)

Door gebruik te maken van een setTimeout(), laden beide grafieken nu correct in. Ook had ik het probleem dat grafieken meer dan 1 keer werden ingeladen. Dit heb ik opgelost door .remove() te gebruiken.

```javascript
        if (topSongs.length > 0) {
            setTimeout(function () {
                createGraph(topSongs);
            }, 1000);
        }
```

```javascript
d3.select('#userSongBarChart').select('svg').remove();
```

Bij frontend-data kreeg ik feedback dat de kleuren die ik gebruikte in mijn grafieken eigenlijk geen betekenis hadden. Ik heb dus gebruik gemaakt van de [color-hash package](https://github.com/zenozeng/color-hash), die een kleur genereert op basis van een string. 
Voor de tekst op de grafiek worden deze hex codes [geinvert](https://stackoverflow.com/questions/35969656/how-can-i-generate-the-opposite-color-according-to-current-color). Verder heb ik de wiki geupdate en de styling aangepast.

```javascript
            rect.attr('class', 'bar')
                .attr('rx', 2) 
                .attr('height', yscale.bandwidth()) 
                .transition()
                .ease(d3.easeElastic) 
                .attr('y', (d, i) =>
                    yscale(`${d.artistName} - ${d.songName} - #${i + 1}`)
                )
                .style('fill', (d, i) => colorHash.hex(d.artistName))
                .transition() 
                .ease(d3.easeBack)
                .delay(function (d, i) {
                    return i * 40;
                })
                .attr('width', (d) => xscale(d.playCount) / 2); 
```

```javascript
        //Inverts the color of the given hex
        const invertColor = (hex) => {
            if (hex.indexOf('#') === 0) {
                hex = hex.slice(1);
            }
            // convert 3-digit hex to 6-digits.
            if (hex.length === 3) {
                hex = hex[0] + hex[0] + hex[1] + hex[1] + hex[2] + hex[2];
            }
            // invert color components
            let r = (255 - parseInt(hex.slice(0, 2), 16)).toString(16),
                g = (255 - parseInt(hex.slice(2, 4), 16)).toString(16),
                b = (255 - parseInt(hex.slice(4, 6), 16)).toString(16);
            // pad each with zeros and return
            return '#' + padZero(r) + padZero(g) + padZero(b);
        };

        //Adds 0's if needed
        const padZero = (str, len) => {
            len = len || 2;
            let zeros = new Array(len).join('0');
            return (zeros + str).slice(-len);
        };
        //Source https://stackoverflow.com/questions/35969656/how-can-i-generate-the-opposite-color-according-to-current-color
```

# Dag 7 (30 november)

Vandaag heb ik geprobeerd om de switch bij de barchart weg te werken. Bij de feedback van frontend-data zei Suwi dat de kleuren die ik gebruikte  "funky" waren en niet toegankelijk zijn. Ik heb gekeken naar [toegankelijke kleuren](http://www.sussex.ac.uk/tel/resource/tel_website/accessiblecontrast/?q=FFFFFF~003b49~1d4289~94a596~e56db1~d3273e~00bfb2~d6d2c4~ffc845~dc582a~41b6e6~1b365d~be84a3~5d3754~7da1c4~f2c75c~d0d3d4~007a78~000000), de styling aangepast en de READ.ME geupdate. Verder heb ik [localStorage](https://blog.logrocket.com/using-localstorage-react-hooks/) toegevoegd, zodat ingevulde gegevens (zoals username) worden opgeslagen als de pagina gerefreshed wordt.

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

# Dag 8 (1 december)

Vandaag heb ik geprobeerd mijn app te deployen via Netlify. Dit was niet gelukt, dus ik heb Vercel gebruikt en dat werkt [wel](https://frontend-applications-inky.vercel.app/). Ik had een issue, maar dat had ik [gefixed](https://github.com/vercel/vercel/discussions/5566). 

Ik heb de functies TopArtists en TopSongs meer opgesplitst in losse functies. Ook ben ik begonnen aan een pop-up met artiesten info. Deze pop-up verschijnt zodra je op een artiest in de legenda klikt.

Verder heb ik [feedback](https://github.com/Txai-HvA/frontend-applications/wiki/6-Peer-Review) gegeven en gekregen van Maylinn en Jordy. Aan de hand van de feedback heb ik:
- alle files uit de my-app folder gehaald
- css bestanden in de component map verplaatst naar een apart css mapje
- Link naar de live demo in de about gezet 
- Afbeelding (gifje) in mijn READ.ME gezet
- Deployment pagine gemaakt

# Dag 9 (2 december)

Vandaag heb ik de wiki en applicatie afgerond aan de hand van de feedback die ik heb gekregen en wat ik nog wilde en moest doen.

De pop-up, die informatie geeft over een artiest, maakt gebruik van artist.getinfo methode. Het viel mij op dat er geen playcount is bij het ophalen van top artiesten van een genre (tag.getTopArtists), dat die geen playcount bevatten. Ik was van plan om de artist.getinfo methode te gebruiken om dat op te halen. Maar in het geval dat 20 artiesten worden opgehaald (artist.getinfo), worden er dus ook 20 extra API calls gemaakt (tag.getTopArtists). Dit kan natuurlijk niet en LastFM gaf ook snel aan dat ik over mijn Rate Limit was van API calls. Hetzelfde geldt voor de top tracks van een genre.

In plaats van dat wordt er nu gekeken welke top artiesten van de gebruiker overeenkomen met de top artiesten van het aangegeven genre.

# Dag 10 (3 december)

.