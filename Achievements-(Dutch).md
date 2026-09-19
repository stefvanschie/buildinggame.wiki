Talen: [Engels (English)](https://github.com/stefvanschie/buildinggame/wiki/Achievements)

Met prestaties kunnen spelers een bericht ontvangen op het moment dat ze een bepaalde hoeveelheid van een statistiek bereiken. Jij kan er eentje maken in de `config.yml` in de sectie `achievements`. Bedenk eerst een naam voor de prestatie. Dit kan van alles zijn, zolang de naam maar uniek is. Hieronder kan je de `stat`, `amount-required` en `message` configureren. De `stat` kan elk soort statistiek zijn, deze kan je [hier](https://github.com/stefvanschie/buildinggame/wiki/Statistics) vinden. De `amount-required` is de hoeveelheid die je nodig hebt om deze prestatie the behalen. De `message` is het bericht dat aan de speler geestuurd zal worden op het moment dat ze deze prestatie behalen. Een sectie zou er als volgt uit kunnen zien:
```yaml
achievements:
  mijn-prestatie:
    stat: "plays"
    amount-required: 100
    message: "Je hebt de prestatie 'Speel 100 spellen!' behaald"
```