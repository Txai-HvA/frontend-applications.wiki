# useState()

Met de useState Hook kunnen we de state in een function component volgen. State verwijst over het algemeen naar data of properties die in een applicatie moeten worden gevolgd. 

**Voorbeeld**

```javascript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("");
}

```

De eerste waarde, color, is de huidige state. De tweede waarde, setColor, is de functie die wordt gebruikt om de state bij te updaten.

# useEffect()

De functie die aan useEffect wordt doorgegeven, wordt uitgevoerd nadat de render op het scherm is gecommit.

Standaard wordt useEffect na elke voltooide render uitgevoerd, maar je kunt ervoor kiezen ze alleen te activeren wanneer bepaalde waarden zijn gewijzigd. 