# Filtering of tracking data
---
## 1. Data formaat

De data die uit de film volgt wordt opgeslagen in een list. In de list wordt van ieder punt de x-coördinten, y-coördintanen en een tijdswaarde opgeslagen. Dit is opgeslagen in onderstaande formaat.

```python
data = [[X0,Y0,T0],[X1,Y1,T1],[X2,Y2,T2]]
```

Door het opslaan in dit formaat wordt alle dat in een list opgeslagen. Doordat er een tijdswaarde in bij de coördinaten wordt opgeslagen is het ook mogelijk om de functies te gebruiken bij data die niet aan een vast tijdsinterval gebonden zijn. Dit voorkomt dat er fouten in het plotten van data ontstaan wanneer het keypoint in enkele frames niet gevonden kan worden.

in de functies zelf worden de x,y en t waardes gesplitst in verschillende lists, omdat hierdoor het uitvoeren van berekeningen en het toepassen van filtering makkelijker wordt. Het is ook alleen mogelijk om de data te plotten als de x,y en t waardes gesplit zijn.

## 2. Filtering

Er wordt gebruik gemaakt van verschillende filter methodes om foute datapunten uit de datapunten op te sporen en een verwachte snelheid uit de punten te berekenen. De datapunten worden gefilterd op onverwachte waardes. De snelheid uit de punten wordt berekend doormiddel van het gemiddelde van de verschillende meetpunten.

#### 2.1 Filter datapunten 

Na het berekenen van de snelheid is gebleken dat er regelmatig weinig verschil in tussen de afstand tussen 2 datapunten. Hierdoor ontstaan er een snelheid met de grote die ongeveer gelijk is aan 0 meter per seconden. Om te voorkomen dat deze foute berekeningspunten invloed hebben op de resultaten worden deze verwijderd uit de list.
Dit gebeurd doormiddel van de ```remove_range()``` functie. De functie stuurt een list waarbij de punten binnen een range zijn verwijderd.

``` python
def remove_range(list,boven,onder):
    newlist = []

    for nummer in range(0,len(list),1):
        if len(newlist) == 0:
            newlist = newlist + [list[nummer]]
        else:
            if list[nummer] > onder and list[nummer] < boven:
                newlist = newlist + [newlist[nummer-1]]
            else:
                newlist = newlist + [list[nummer]]

    return newlist
```

#### 2.2 Bereken gemiddelde

Voor het bepalen van de uiteindelijke snelheid worden een moving average filter gebruikt. De berekeningen worden gedaan met behulp van de library ```Numpy``` doormiddel van de ```convolve()``` functie. De functie gaat uit van onderstaande berekening 

![](https://docs.scipy.org/doc/numpy/_images/math/7684e2e27ec39e9a8cdc8f40b7b668cfa06f8dd6.png)

Deze functie is omgeschreven naar een functie waar alleen de list en het nummer of de kernel ingesteld worden. Hieruit volgt de onderstaande functie.

```python
def speed_filter(x, N):
    return np.convolve(x, np.ones((N,)) / N)[(N - 1):]
```

