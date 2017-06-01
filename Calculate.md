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

## 2. Versnelling (Beta)

De versnelling word op de zelfde manier berekend als de snelheid. Nadat de snelheid van de verschillende punten is berekend wordt de snelheid lists gebruikt als ingang voor de berekeningen van de versnelling.

De versnelling wordt bepaalt met behulp van ΔX_v,ΔY_v,ΔT_v. Vervolgens wordt doormiddel van de onderstaande berekeningen de versnelling in x en y richting bepaalt.

```
Acceleration_x = ΔX_v/ΔT_v
Acceleration_y = Δy_v/ΔT_v
```

De resultaten van de berekeningen worden in verschillende lists opgeslagen en vervolgen gecombineerd met de T list. De T list moet in dit geval met 2 waardes ingekort worden omdat er twee maal de delta van de positie berekend word.

#### 2.1 Code

De volledige functie voor het bereken van de versnelling is als volgt.

```python 
def cal_acceleration(list):
    x,y,t = split_xyt(list)

    x = remove_range(x,max(x)/20,-max(x)/20)
    y = remove_range(y,max(y)/20,-max(y)/20)
    remove_from_list(t,0)

    speed_x = []
    speed_y = []

    for point in range(1,len(x),1):
        delta_x = (x[point]-x[point-1])/1000
        delta_y = (y[point]-y[point-1])/1000
        delta_t = (t[point]-t[point-1])/1000

        speed_x = speed_x + [ delta_x/delta_t]
        speed_y = speed_y + [ delta_x/delta_t]


    t = remove_from_list(t,1)

    acc_x = []
    acc_y = []

    for point in range(1,len(speed_x),1):
        delta_x = (speed_x[point]-speed_x[point-1])
        delta_y = (speed_y[point]-speed_y[point-1])
        delta_t = (t[point]-t[point-1])

        acc_x = acc_x + [ delta_x/delta_t]
        acc_y = acc_y + [ delta_x/delta_t]

    t.pop(-1)

    return combine_xyt(acc_x,acc_y,t)
python