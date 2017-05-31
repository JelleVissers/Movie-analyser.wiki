# Filtering of tracking data
---
## 1. Data formaat

De data die uit de film volgt wordt opgeslagen in een list. In de list wordt van ieder punt de x-coördinten, y-coördintanen en een tijdswaarde opgeslagen. Dit is opgeslagen in onderstaande formaat.

```python
data = [[X0,Y0,T0],[X1,Y1,T1],[X2,Y2,T2]]
```

Door het opslaan in dit formaat wordt alle dat in een list opgeslagen. Doordat er een tijdswaarde in bij de coördinaten wordt opgeslagen is het ook mogelijk om de functies te gebruiken bij data die niet aan een vast tijdsinterval gebonden zijn. Dit voorkomt dat er fouten in het plotten van data ontstaan wanneer het keypoint in enkele frames niet gevonden kan worden.

in de functies zelf worden de x,y en t waardes gesplitst in verschillende lists, omdat hierdoor het uitvoeren van berekeningen en het toepassen van filtering makkelijker wordt. Het is ook alleen mogelijk om de data te plotten als de x,y en t waardes gesplit zijn.

## Filtering

Er wordt gebruik gemaakt van verschillende filter methodes om foute datapunten uit de datapunten op te sporen en een verwachte snelheid uit de punten te berekenen. De datapunten worden gefilterd op onverwachte waardes. De snelheid uit de punten wordt berekend doormiddel van het gemiddelde van de verschillende meetpunten.


