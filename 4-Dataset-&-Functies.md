# Datasets

**TopSongs van een gebruiker**

![TopSongs van een gebruiker](https://i.gyazo.com/b6a5c9e1c3f09f72cd6059f42f33c954.png)

**TopArtists van een gebruiker**

![TopArtists van een gebruiker](https://i.gyazo.com/9be5b682f3eb8aacbdd2e334c81c7db7.png)

**TopArtists van een genre (tag)**

![TopArtists van een genre](https://i.gyazo.com/6ebffd4a7efab0007ac29502710bfe60.png)

**Info van 1 specifieke artiest**

![Info van 1 specifieke artiest](https://i.gyazo.com/54f6182cc0fb09fbd6860b5d4e8c738c.png)

# Functies

## TopSongs functies

### fetch

Functies die aan useEffect wordt doorgegeven, worden uitgevoerd nadat de render op het scherm is gecommit.
Bij deze fetch worden de top songs data opgehaald. Hierbij moet de username en apikey worden opgegeven. De limit en period zijn optioneel.

```javascript
    useEffect(() => {
        fetch(`https://ws.audioscrobbler.com/2.0/?method=user.getTopTracks&user=${userName}&api_key=${apiKey}
      &limit=${limit}&period=${period}&nowplaying=true&format=json`)
            .then((response) => {
                if (response.status === 404) {
                    return null;
                }
                if (response.ok) {
                    //Checks whether the HTTP response is okay
                    return response.json(); //Extract the JSON from the response
                }
                throw new Error('error');
            })
            .then((data) => {
                updatelastFMData(data);
            })
            .catch(() =>
                updatelastFMData({
                    error: 'Whoops! Something went wrong with Last.fm',
                })
            );
    }, [apiKey, userName, limit, period]);
```

### createBarChart()

Deze functie maakt een barchart aan met de array topSongs. Op de y-as staan de liedjes en artiesten en op x-as staat hoe vaak dat liedje beluisterd is.

```javascript
//Creates a bar chart
    const createBarChart = () => {
        //Creates the bar chart
        const createGraph = (topSongs) => {
            //marginLeft, width & height off the svg
            const marginLeft = 500;
            const width = 1000;
            const height = 800;

            //Removes the old svg
            d3.select('#userSongBarChart').select('svg').remove();

            //Creates sources <svg> element
            const userSongBarChartSVG = d3
                .select('#userSongBarChart')
                .append('svg')
                .attr('width', '100%')
                .attr('height', height);

            //Group is used to enforce given marginLeft
            const g = userSongBarChartSVG
                .append('g')
                .attr('transform', `translate(${marginLeft},${0})`);

            //Scales setup
            const xscale = d3.scaleLinear().range([0, width]); //playCount
            const yscale = d3
                .scaleBand()
                .rangeRound([0, height])
                .paddingInner(0.2); //songName

            //Axis setup
            const yaxis = d3.axisLeft().scale(yscale);
            const g_yaxis = g.append('g').attr('class', 'y axis');

            //update the scales
            xscale.domain([0, d3.max(topSongs, (d) => d.playCount)]);
            yscale.domain(
                topSongs.map(
                    (d, i) => `${d.artistName} - ${d.songName} - #${i + 1}`
                )
            ); //Mapping on artist and song name

            //Render the y axis
            g_yaxis.call(yaxis);

            //Fix for positioning
            let labelY;
            switch (topSongs.length) {
                case 5:labelY = 62;break;
                case 6:labelY = 50;break;
                case 7:labelY = 42;break;
                case 8:labelY = 37;break;
                case 9:labelY = 32;break;
                case 10:labelY = 27;break;
                case 11:labelY = 25;break;
                case 12:labelY = 22;break;
                case 13:labelY = 20;break;
                case 14:labelY = 19;break;
                case 15:labelY = 17;break;
                case 16:labelY = 16;break;
                case 17:labelY = 15;break;
                case 18:labelY = 13;break;
                case 19:labelY = 13;break;
                case 20:labelY = 12;break;
                default:labelY = 62;break;
            }

            //gets the width of the image, turns into a negative number and changes the x coordinate of the songNames
            userSongBarChartSVG
                .selectAll('text')
                .attr('x', Math.abs(yscale.bandwidth()) * -1 - 20);
            //Source https://stackoverflow.com/questions/5574144/positive-number-to-negative-number-in-javascript

            //DATA JOIN
            const rect = g
                .selectAll('rect')
                .data(topSongs)
                .join(
                    //ENTER
                    //new DOM elements
                    (enter) => {
                        const rect_enter = enter.append('rect').attr('x', 0);
                        return rect_enter;
                    },
                    //UPDATE
                    //update existing DOM elements
                    (update) => update,
                    //EXIT
                    //removes DOM elements that aren't associated with data
                    (exit) => exit.remove()
                );

            rect.attr('class', 'bar')
                .attr('rx', 2) //rounded corners
                .attr('height', yscale.bandwidth()) //bar thickness
                .transition()
                .ease(d3.easeElastic) //Animation when the amount of shown songs gets changed
                .attr('y', (d, i) =>
                    yscale(`${d.artistName} - ${d.songName} - #${i + 1}`)
                )
                .style('fill', (d, i) => colorHash.hex(d.artistName))
                .transition() //Animation when the bars appear
                .ease(d3.easeBack)
                .delay(function (d, i) {
                    return i * 40;
                })
                .attr('width', (d) => xscale(d.playCount) / 2); //width of the bars

            //Links to the LastFM page of the song
            rect.on('click', (i, d) => window.open(d.url));
            //Source https://stackoverflow.com/questions/32305898/link-in-d3-bar-chart
            //https://stackoverflow.com/questions/7077770/window-location-href-and-window-open-methods-in-javascript

            //DATA JOIN
            const images = g
                .selectAll('image')
                .data(topSongs)
                .join(
                    //ENTER
                    //new DOM elements
                    (enter) => {
                        const image_enter = enter
                            .append('svg:image')
                            .attr('x', 0);
                        return image_enter;
                    },
                    //UPDATE
                    //update existing DOM elements
                    (update) => update,
                    //EXIT
                    //removes DOM elements that aren't associated with data
                    (exit) => exit.remove()
                );

            //Ads images in front of the bars
            images
                .attr('xlink:href', (d) => d.image) //gets image url
                .attr('x', Math.abs(yscale.bandwidth()) * -1) //gets the width of the image, turns into a negative number, so its next to the bar
                .attr('y', (d, i) =>
                    yscale(`${d.artistName} - ${d.songName} - #${i + 1}`)
                )
                .attr('width', yscale.bandwidth())
                .attr('height', yscale.bandwidth());
            //Source http://bl.ocks.org/hwangmoretime/c2c7128c5226f9199f87

            //Links to the LastFM page of the song
            images.on('click', (i, d) => window.open(d.url));

            //DATA JOIN
            const labels = userSongBarChartSVG
                .selectAll('.playCountLabel')
                .data(topSongs)
                .join(
                    //ENTER
                    //new DOM elements
                    (enter) => {
                        const label_enter = enter
                            .append('svg:text')
                            .attr('x', 0);
                        return label_enter;
                    },
                    //UPDATE
                    //update existing DOM elements
                    (update) => update,
                    //EXIT
                    //removes DOM elements that aren't associated with data
                    (exit) => exit.remove()
                );

            labels
                .attr('class', 'playCountLabel')
                .style('fill', (d, i) => {
                    let artistColor = colorHash.hex(d.artistName);
                    artistColor = invertColor(artistColor);
                    return artistColor;
                })
                .attr('x', (d) => xscale(d.playCount) / 2 + width / 2.2)
                .attr(
                    'y',
                    (d, i) =>
                        yscale(`${d.artistName} - ${d.songName} - #${i + 1}`) +
                        labelY
                )
                .attr('dy', '.75em')
                .transition()
                .delay((d, i) => i * 50) //Animation where the labels fade in one by one
                .style('opacity', 1)
                .text((d) => d.playCount);
        };
```

### filterData

Filtert de data er uit die niet gebruikt gaat worden.

```javascript
    //Gets the data value thats going to be used
    const filterData = () => {
        const { error } = lastFMData;

        if (error) {
            return <p>{error}</p>;
        } else {
            if (!lastFMData?.toptracks?.track) {
                return <h2>Loading songs data... ⏳</h2>;
            }
            lastFMData?.toptracks?.track.forEach((d) => {
                topSongs.push({
                    songName: d.name,
                    artistName: d.artist.name,
                    playCount: d.playcount,
                    url: d.url,
                    image: d.image[2]['#text'],
                });
            });
        }
    };
```

### createComponent()

Roept de andere functie op en maakt het component aan.

```javascript
    const createComponent = () => {
        filterData();
        createBarChart();

        return (
            <div id="userSongContainer">
                <h3>Top Songs 🎵</h3>
                <div id="userSongBarChart"></div>
            </div>
        );
    };
    return createComponent();
```

## TopArtists functies

### fetch

Functies die aan useEffect wordt doorgegeven, worden uitgevoerd nadat de render op het scherm is gecommit.
Bij deze fetch worden de top artists data opgehaald van de gebruiker en genre. Hierbij moet de username, genre en apikey worden opgegeven. De limit en period zijn optioneel.

```javascript
    useEffect(() => {
        //Gets top user artists with the given username, limit, period and apiKey
        if (userName !== undefined) {
            fetch(`https://ws.audioscrobbler.com/2.0/?method=user.getTopArtists&user=${userName}&api_key=${apiKey}
            &limit=${limit}&period=${period}&nowplaying=true&format=json`)
                .then((response) => {
                    if (response.ok) {
                        //Checks whether the HTTP response is okay
                        return response.json(); //Extract the JSON from the response
                    }
                    throw new Error('error');
                })
                .then((data) => {
                    updateTopArtists(data);
                })
                .catch(() =>
                    updateTopArtists({
                        error: 'Whoops! Something went wrong with Last.fm',
                    })
                );
        }
        //Gets top artists from a specific genre with the given genre, limit and apiKey
        if (genre !== undefined) {
            fetch(`https://ws.audioscrobbler.com/2.0/?method=tag.getTopArtists&tag=${genre}&api_key=${apiKey}
            &limit=${limit}&format=json`)
                .then((response) => {
                    if (response.ok) {
                        //Checks whether the HTTP response is okay
                        return response.json(); //Extract the JSON from the response
                    }
                    throw new Error('error');
                })
                .then((data) => {
                    updateGenreTopArtists(data?.topartists?.artist);
                })
                .catch(() =>
                    updateTopArtists({
                        error: 'Whoops! Something went wrong with Last.fm',
                    })
                );
        }
    }, [apiKey, userName, limit, period, genre]);
```

### getSingleArtist()

Bij deze fetch wordt de informatie van 1 specifieke artiest opgehaald. Hierbij moet de artiesten naam en apikey worden opgegeven.

```javascript
//Gets a single artist data
    const getSingleArtist = (artist) => {
        fetch(
            `https://ws.audioscrobbler.com/2.0/?method=artist.getinfo&artist=${artist}&api_key=${apiKey}&format=json`
        )
            .then((response) => {
                if (response.ok) {
                    //Checks whether the HTTP response is okay
                    return response.json(); //Extract the JSON from the response
                }
                throw new Error('error');
            })
            .then((data) => {
                updateSingleArtist(data);
            })
            .catch(() =>
                updateSingleArtist({
                    error: 'Whoops! Something went wrong with Last.fm',
                })
            );
    };
```

### createPieChart()

Deze functie maakt een piechart aan met de array topArtist. 

```javascript
//Creates a pie chart
    const createPieChart = () => {
        //Creates the pie chart
        const createGraph = (topArtists) => {
            let width = 500;
            let height = 500;
            //The radius of the pieplot is half the width or half the height (smallest one)
            let outerRadius = Math.min(width, height) / 2;

            //Removes the old svg
            d3.select('#userArtistPieChart').select('svg').remove();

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
            const arcGenerator = d3
                .arc()
                .innerRadius(90)
                .outerRadius(outerRadius);

            const pieGenerator = d3
                .pie()
                .padAngle(0)
                .value((d) => d.value);

            const userArtistPieChartSVG = svg
                .selectAll()
                .data(pieGenerator(topArtists))
                .enter();

            //Append arcs
            userArtistPieChartSVG
                .append('path')
                .style('fill', (d, i) => colorHash.hex(d.data.artistName))
                .transition()
                .delay((d, i) => i * 500)
                .attr('d', arcGenerator);

            //Append text labels
            userArtistPieChartSVG
                .append('text')
                .transition()
                .delay((d, i) => i * 500)
                .attr('text-anchor', 'middle')
                .attr('alignment-baseline', 'middle')
                .text((d) => d.data.value)
                .style('fill', (d, i) => {
                    let artistColor = colorHash.hex(d.data.artistName);
                    artistColor = invertColor(artistColor);
                    return artistColor;
                })
                .attr(
                    'transform',
                    (d) => `translate(${arcGenerator.centroid(d)})`
                ); //used to compute the midpoint of the centerline of the arc
        };
```

### filterData()

Filtert de data er uit die niet gebruikt gaat worden.

```javascript
    //Gets the data value thats going to be used
    const filterData = () => {
        const { error } = topArtistsData;

        if (error) {
            return <p>{error}</p>;
        } else {
            if (!topArtistsData?.topartists?.artist) {
                return <h2>Loading artists data... ⏳</h2>;
            }
            topArtistsData?.topartists?.artist.forEach((d) => {
                topArtists.push({
                    artistName: d.name,
                    value: d.playcount,
                    url: d.url,
                    image: d.image[2]['#text'],
                });
            });
        }
    };
```

### compareTopArtists()

Vergelijkt de top artiesten van de gebruiker met de top artiesten van het genre.

```javascript
    //Compares the top artist from a user with top artists from a genre
    const compareTopArtists = () => {
        if (topGenreArtistsData.length > 0) {
            topGenreArtistsData.forEach((topGenreArtist) => {
                topArtists.forEach((topArtist) => {
                    if (topGenreArtist.name === topArtist.artistName) {
                        sameArtists.push(topArtist.artistName);
                    }
                });
            });
        }
    };
```

### getArtistInfo() & hideArtistInfo()

getArtistInfo() haalt artiesten info op met getSingleArtist() en toont dit in een pop-up. hideArtistInfo() verbergt de pop-up.

```javascript
    const artistInfo = d3.select('#artistInfo');
    //Gets the bio summary of a specific artist
    const getArtistInfo = (artistName) => {
        getSingleArtist(artistName);
        artistInfo.style('visibility', 'visible');
        artistInfo.select('p').html(singleArtistData?.artist?.bio?.summary);
    };

    //Hides the bio summary of a specific artist
    const hideArtistInfo = () => {
        artistInfo.style('visibility', 'hidden');
    };
```


### createComponent()

Roept de andere functie op en maakt het component aan.

```javascript
const createComponent = () => {
        filterData();
        createPieChart();
        compareTopArtists();

        return (
            <div id="userArtistContainer">
                <div>
                    <h3>Top Artists 🎙️</h3>
                    <div id="userArtistPieChart" />
                </div>
                <div id="userArtistLegend">
                    <ul>
                        {topArtists.map((d, i) => {
                            return (
                                <li>
                                    <button
                                        onClick={() =>
                                            getArtistInfo(d.artistName)
                                        }
                                    >
                                        <span
                                            style={{
                                                color: 'transparent',
                                                textShadow: `0 0 0 ${colorHash.hex(
                                                    d.artistName
                                                )}`,
                                            }}
                                        >
                                            🎙️
                                        </span>{' '}
                                        #{i + 1} {d.artistName}
                                    </button>
                                </li>
                            );
                        })}
                    </ul>
                    <label>
                        {userName}'s top {limit} artists that are also the top{' '}
                        {limit} artists of {genre}:
                    </label>
                    <ul>
                        {sameArtists.map((d, i) => {
                            return <li>{d}</li>;
                        })}
                    </ul>
                </div>
                <div id="artistInfo">
                    <button onClick={() => hideArtistInfo()}>X</button>
                    <p></p>
                </div>
            </div>
        );
    };

    return createComponent();
```

## Functies in beide

### invertColor() & padZero()

Deze functies zorgen ervoor dat de gegeven kleur geinvert. Dus als de hex wit is, wordt die zwart.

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

## App.js useStates 

De useStates die ik gebruik met behulp van useLocalStorage (zie [Research](https://github.com/Txai-HvA/frontend-applications/wiki/3-Research)).

```javascript
  //useStates
  const [isLimit, setLimit] = useLocalStorage("limit", "5");
  const [isUserName, setUserName] = useLocalStorage("username", "ChaibaFM");
  const genres = [
    {value: "k-pop", text: "K-Pop"}, 
    {value: "hip-hop", text: "Hip hop"}, 
    {value: "rnb", text: "R&B"}, 
    {value: "folk", text: "Folk"}, 
    {value: "pop", text: "Pop"}, 
    {value: "rock", text: "Rock"}
  ];
  const [isGenre, setGenre] = useLocalStorage("genre", "K-Pop");
  const periods = [
    {value: "12month", text: "12 months"}, 
    {value: "6month", text: "6 months"}, 
    {value: "3month", text: "3 months"}, 
    {value: "1month", text: "1 month"}, 
    {value: "7day", text: "7 days"}, 
    {value: "overall", text: "overall"}
  ];
  const [isPeriod, setPeriod] = useLocalStorage("periode", "12month");
```