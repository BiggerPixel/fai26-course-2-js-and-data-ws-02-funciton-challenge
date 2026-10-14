# Mål

Vi skapar tre egna arrow functions. Varje funktion tar emot värden genom parametrar, returnerar ett resultat och anropas med argument.

Vi arbetar individuellt i `script.js`.

# Startpunkt

Vi använder dessa filer:

- `index.html` innehåller den färdiga sidan och laddar `script.js`.

- `script.js` innehåller tre kommentarer som visar var funktionerna ska skrivas.

Öppna `index.html` i webbläsaren. Öppna sedan DevTools Console. Spara `script.js` och ladda om sidan efter varje del.

# 1. Beräkna en delsumma

Skapa arrow-funktionen `calculateSubtotal` med parametrarna `quantity` och `unitPrice`.

Funktionen ska returnera `quantity * unitPrice`.

Anropa funktionen med argumenten `3` och `100`. Spara returvärdet i `subtotal` och skriv ut det med `console.log`.

Efter första delen ska Console visa:

```plaintext
300
```

Om du ser rätt resultat, testa att köra funktionen med argumenten `2` och `250`. Spara returvärdet i `secondSubtotal` och skriv ut det. Du ska då se:

```plaintext
500
```

# 2. Lägg till frakt

Skapa arrow-funktionen `addShipping` med parametrarna `subtotal` och `shippingCost`.

Funktionen ska returnera `subtotal + shippingCost`.

Anropa funktionen med argumenten `300` och `40`. Spara returvärdet i `total` och skriv ut det med `console.log`.

Efter andra delen ska nästa värde i Console vara:

```plaintext
340
```

Om du ser rätt resultat, testa att köra funktionen med argumenten `120` och `30`. Spara returvärdet i `secondTotal` och skriv ut det. Du ska då se:

```plaintext
150
```

# 3. Beräkna lagersaldot

Skapa arrow-funktionen `calculateRemainingStock` med parametrarna `stock` och `orderedQuantity`.

Funktionen ska returnera `stock - orderedQuantity`.

Anropa funktionen med argumenten `20` och `3`. Spara returvärdet i `remainingStock` och skriv ut det med `console.log`.

Efter tredje delen ska nästa värde i Console vara:

```plaintext
17
```

Om du ser rätt resultat, testa att köra funktionen med argumenten `10` och `4`. Spara returvärdet i `secondRemainingStock` och skriv ut det. Du ska då se:

```plaintext
6
```

# Kontroll när vi är klara

Vi är klara när:

- `script.js` innehåller tre separata arrow functions.

- Varje funktion har parametrar och använder `return`.

- Varje funktion anropas två gånger med olika argument.

- Console visar `300`, `500`, `340`, `150`, `17` och `6` i den ordningen utan fel.

# Om vi får ett fel

Om Console visar `ReferenceError`, kontrollera att funktionsnamnet är exakt likadant där funktionen skapas och där den anropas.

Om Console visar `undefined`, kontrollera att funktionen innehåller `return`.

Om ett tal blir fel, kontrollera operatorn i funktionen och ordningen på argumenten.
