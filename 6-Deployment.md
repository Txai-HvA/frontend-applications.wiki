Ik heb gedeployed met Vercel. Hierbij had ik 1 issue. De build command moest blijkbaar [overschreven](https://github.com/vercel/vercel/discussions/5566) worden. Het deployen met Vercel is vrij simpel en dat is ook de reden waarom ik er voor gekozen heb.

Je logt in met je github en je kiest je repository. Vervolgens configureer je je project.

![Configure Project](https://i.gyazo.com/4d46567f6dbf5cb589af61fe35e5a4b0.png)

Je overschrijft de build command, als dat nodig is.

![Build command overschrijven](https://i.gyazo.com/ef284fc403c2289aa1cc3b9aa58d0c16.png)

Je geeft Environmental Variables op die staan in je .env (die ik nodig heb voor de LastFM API) en deployed vervolgens de app.

![Environmental Variables](https://i.gyazo.com/f8d21f7c9d16b1ae6efaa005c67a73ce.png)

Ik had ook geprobeert Netlify geprobeert, maar dat was niet gelukt.

[Link naar mijn app op Vercel](https://frontend-applications-inky.vercel.app/)

