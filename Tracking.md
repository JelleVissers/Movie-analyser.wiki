# Keypoint tracking
---

## 1. Tracking

Om de kwaliteit van de resultaten te verbeteren wordt er gebruik gemaakt van een tracking algoritme. Het tracking algoritme zoekt naar het punt dat hoogstwaarschijnlijk een translatie van het laatste meetpunt is. Hierbij wordt er gekeken naar de snelheid van het object en de translatie en coordinaten van de verschillende punten.

#### 1.1 Start point

Voor het startpunt wordt er gebruik gemaakt van een vooraf geselecteerd punt dat gevolgd moet worden. Het punt kan doormiddel van een dubbele rechter muisklik geselecteerd worden.

De functie voor het instellen van het keypoint als startpunt wordt gedaan doormiddel van de onderstaande functie.

```python
self.panel.bind('<Double-Button-2>', self.select_point)
```

Deze functie verwijst naar het subprogramma  ```select_point()``` in de class ```getcolor```. 
De functie ```select_point()``` zoekt het keypoint dat het dichtst bij de muis coördinaten ligt en slaat het keypoint op een een globale waarde ```mouseblob```,doordat deze functie wordt opgeslagen kan er later de x en y coördinaten van het keypoint terug worden gehaald.

#### 1.2 Tracking

Nadat het startpunt van het keypoint bekent is kan het worden getrackt in de video. Het tracken gebeur doormiddel van een zelf gemaakt algoritme. Het algoritme maakt gebruik van de snelheid en en positie van het object voor het bepalen van het volgende punt.

Omdat er in de video's zijn opgenomen met een zeer hoge frame rate (500fps) is de verplaatsing van de verschillende blobs relatief laag. Hierdoor is het mogelijk om het keypoint te tracken doormiddel van de verplaatsing ten opzichten van het laatste gemeten punt. 

Het volgende punt wordt gezocht door het volgende punt te bepalen met de kleinste afstand te opzichten van het oude punt. de afstand tussen de punten wordt bepaalt doormiddel van de stelling van Pythagoras. Dit gebeurt in het command ```find_next_blob```.

De code van dit command is als volgt:
```python 
def find_next_blob(keypoints,data):
    global pixel_mm

    last_point = data[len(data)-1]

    old_x = last_point[0] / pixel_mm
    old_y = last_point[1] / pixel_mm

    print old_x,old_y

    smallest_distance = 99999999
    smallest_point    = None

    for points in keypoints:
        delta_x = abs(points.pt[0]-abs(old_x))
        delta_y = abs(points.pt[1]-abs(old_y))

        delta = math.sqrt(math.pow(delta_x,2)+math.pow(delta_y,2))

        if delta < smallest_distance:
            smallest_point = points
            smallest_distance = delta

    print smallest_point.pt[0],smallest_point.pt[1]

    print "\n"

    return  smallest_point

```

Wanneer het punt bekend is wordt er gecontroleerd of deze niet de verwachte snelheid overschrijft,Dit gebeurt ter controle van de berekeningen. Wanneer dit wel gebeurd word het data punt niet meegenomen in de berekeningen.

## 2. Code

De volledige code van het tracken is in onderstaande tekstblok te vinden.

```python
if len(data) == 0:

    x = mouse_blob.pt[0]
    y = mouse_blob.pt[1]

    point = color.find_mouse_blob(keypoints,x,y)
    print point.pt[0], point.pt[1]
    data = [[point.pt[0] * pixel_mm, point.pt[1] * pixel_mm, framenummer * time]]
else:
    if len(keypoints) == 1:
         change = change_place(keypoints[0], data[len(data) - 1])

         print 'first:\t'+str(change)

         if change < (speed*pixel_mm):
             data = data + [[keypoints[0].pt[0]*pixel_mm,keypoints[0].pt[1]*pixel_mm,framenummer * time]]

    elif len(keypoints) == 0:
         print "no points found"

    else:
         point = find_next_blob(keypoints, data)

         change = change_place(point, data[len(data) - 1])
         print 'second:\t' + str(change)

         if change < (speed*pixel_mm):
             data = data + [[point.pt[0] * pixel_mm, point.pt[1] * pixel_mm, framenummer * time]]
```