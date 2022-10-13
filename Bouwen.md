# Bouwen
Tijdens de bouwfase kwam ik een paar uitdagingen tegen. De content die ik wilde toevoegen op de website had code afgebeeld. Dus ik moest een manier zoeken om code af te beelden op de website zonder dat hij de code in het `HTML` bestand om vormde tot daadwerkelijke code die wordt uitgevoerd.

## Pre tag
Tijdens het bouwwen van de website moest ik content toevoegen waarin code zichtbaar moest zijn op de website. Ik heb tijdens het bouwen geleerd hoe dit moet. Ik heb hiervoor een pre tag gebruikt.

_De code pre definieert voorgeformatteerde tekst. Tekst in een pre-element wordt weergegeven in een lettertype met een vaste breedte, en de tekst behoudt zowel spaties als regeleinden. De tekst wordt precies zo weergegeven als in de HTML-broncode staat._

```css
pre {
  background: #88888853;
  border: 1px solid;
  padding: 10px;
  box-shadow: 5px 5px;
}
```

## Overflow
Op de telefoon is de zichtbaarheid van het element kleiner waardoor de tekst buiten het element komt. Ik heb dit opgelost door een media query toe te voegen. In de media query heb ik een `overflow-x: scroll;` gezet waardoor de code niet buiten het element zal komen.

_Overflow-x geeft aan of de inhoud moet worden ingekort en of er een scrol(schuif)balk moet worden toegevoegd._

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

