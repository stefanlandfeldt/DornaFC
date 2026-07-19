# Dorna FC Quiz ⚽

Ett snabbt fotbollsquiz för barn — 50 frågor om kända spelare, stora
turneringar och fotbollens regler.

## Så funkar det

- Alla får **samma 50 frågor i samma ordning**, så poängen går att jämföra rättvist
- 15 sekunder per fråga — snabbare svar ger fler poäng
- Bonuspoäng för många rätt i rad (svit!)
- Skriv ditt namn och ta en plats på **topplistan** (sparas på varje enhet)

## Kör igång

En enda `index.html`-fil utan beroenden. Öppna den i valfri webbläsare,
eller publicera på Vercel / GitHub Pages / Netlify.

På mobilen: öppna länken och välj **Dela → Lägg till på hemskärmen** så blir
det som en riktig app.

## Ändra frågorna

Alla frågor ligger högst upp i `index.html` i listan `QUESTIONS`.
Varje fråga ser ut så här:

```js
{q:"Frågan?", o:["Alternativ A","Alternativ B","Alternativ C","Alternativ D"], a:2},
```

`a` är platsen för rätt svar, räknat från 0
(så `a:2` betyder Alternativ C). Lägg till hur många ni vill!
