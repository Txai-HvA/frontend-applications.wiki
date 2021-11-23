# useState()

Met de useState Hook kunnen we de state in een function component volgen. State verwijst over het algemeen naar data of properties die in een applicatie moeten worden gevolgd. 

**Voorbeeld**

```javascript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("");
}

```