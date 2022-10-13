## Bouwen
Tijdens het bouwwen van de website moest ik content toevoegen waarin code zichtbaar moest zijn op de website. Ik heb tijdens het bouwen geleerd hoe dit moet. Ik heb hiervoor een pre element gebruikt.
```css
pre {
  background: #88888853;
  border: 1px solid;
  padding: 10px;
  box-shadow: 5px 5px;
}
```
Op de telefoon is de zichtbaarheid van het element kleiner waardoor de tekst buiten het element komt. Ik heb dit opgelost door een media query toe te voegen. In de media query heb ik een `overflow-x: scroll;` gezet waardoor de code niet buiten het element zal komen.
```css
@media screen and (max-width: 400px) {
  pre {
    background: #88888853;
    border: 1px solid;
    padding: 10px;
    box-shadow: 5px 5px;
    overflow-x: scroll;
  }
}
```