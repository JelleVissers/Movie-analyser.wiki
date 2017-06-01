# Calculate
---
## 1. Snelheid

Nadat de positie van het punt over de tijd bekend is wordt aan de hand van deze gegevens de snelheid berekend. De berekening van de snelheid gebeurd in de functie ```cal_speed()```. Als eerst worden de waardes van de x-coördinaten, y-coördinaten en de tijd gesplitst in aparte lists doormiddel van de volgende functie.

```python
x,y,t = split_xyt(list)
```

Vervolgens word de snelheid bepaalt door het bereken van ΔX,ΔY,ΔT. De snelheid wordt vervolgen apart in X en Y richting bepaalt doormiddel van de onderstaande berekeningen.

```
Speed_x = ΔX/ΔT
Speed_y = Δy/ΔT
```

De resultanten worden in een list opgeslagen en vervolgen weer samen gevoegd met de tijd tot een list. Doordat de delta van de X en Y coördinaten wordt bereken wordt de lengte van deze lists een waarde korten. om de lists goed te kunnen combineren moet ook de laatste waarde van de tijd list verwijderd worden. Dit gebeurt doormiddel van de ```.pop(-1)``` functie.

#### 1.1 Code

De volledige functie voor het bereken van de snelheid is als volgt.

```python
def cal_speed(list):
    x,y,t = split_xyt(list)

    speed_x = []
    speed_y = []

    for point in range(1,len(list),1):
        delta_x = (x[point]-x[point-1])/1000
        delta_y = (y[point]-y[point-1])/1000
        delta_t = (t[point]-t[point-1])/1000

        speed_x = speed_x + [ delta_x / delta_t]
        speed_y = speed_y + [ delta_y / delta_t]

    t.pop(-1)

    return combine_xyt(speed_x,speed_y,t)
```

## 2. Versnelling
