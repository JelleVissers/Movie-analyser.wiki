# Keypoint tracking
---

## 1. Tracking

Om de kwaliteit van de resultaten te verbeteren wordt er gebruik gemaakt van een tracking algoritme. Het tracking algoritme zoekt naar het punt dat hoogstwaarschijnlijk een translatie van het laatste meetpunt is. Hierbij wordt er gekeken naar de snelheid van het object en de translatie en coordinaten van de verschillende punten.

### 1.1 Start point

Voor het startpunt wordt er gebruik gemaakt van een vooraf geselecteerd punt dat gevolgd moet worden. Het punt kan doormiddel van een rechter muisklik geselecteerd worden.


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