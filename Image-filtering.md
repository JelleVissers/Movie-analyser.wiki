# Image mask color filtering
___

## 1. Set colors

De kleurwaardes voor de mask kan zowel gezet worden doormiddel van een muisklik als door het instellen met behulp van enkel sliders.
De keuren worden worden gefilterd op RGB waarde.

Voor het uitfilteren van de kleuren wordt er gebruik gemaakt van een range van kleuren die een boven en ondergrens gezet.
De kleuren die buiten dit gebied vallen worden door de ```cv2.inRange()``` functie eruit gefilterd.

het maken van de mask en het filteren van de kleuren gebeurd door onderstaande code:

```Python
# generate color mask
mask = cv2.inRange(frame, low_array, high_array)

mask = cv2.blur(mask, blur_mask)

# make new image
frame_mask = cv2.bitwise_and(frame, frame, mask=mask)
```

De ```cv2.blur()``` wordt gebruikt voor het filteren van de mask die over de image wordt gelegd zodat de ruis uit de image wordt gefilterd.
Hiernaast wordt er een gebied om het pixels die eruit gefilterd moet worden. Er wordt op deze manier een gebied of interest gecreëerd die later verder verwerkt kan worden

#### 1.1 Sliders

Een mogelijkheid om de kleuren range in te stellen is doormiddel van sliders. Deze sliders zijn gemaakt in ```Tkinter``` doormiddels van de onderstaande functies. In deze functie wordt gebruik om de ondergrens te bepalen van de rode slider

```python
self.red_low_slider = Scale(self.root, from_=0, to=255, length=200, orient=HORIZONTAL)
self.red_low_slider.set(self.low_color[0])
self.red_low_slider.place(x=80, y=40)
```

De ```Scale()``` functie wordt gebruikt om een Scaler aan te maken, doormiddel van de ```orient``` kan de oriëntatie van de slider worden gezet.
Doormiddel van de ```slider.set(self.low_color[0])``` functie wordt er een begin waarde aan de slider gegeven bij het opstarten. Vervolgen wordt de slider doormiddel van ```slider.place(x=80, y=40)``` op de juiste plaats in het scherm geplaatst.

Er zijn in totaal 6 sliders voor het bepalen van de range van de mask. Ieder kleur heeft een aparte slider voor de boven en onder grens van de kleur.

Voor het uitlezen van de slider wordt er gebruik gemaakt van de ```slider.get()``` functie. Deze waardes worden opgeslagen in twee tulps en vervolgens in de settings van de mask geladen.

#### 1.2 Mouse event

De kleuren kunnen ook naar de juiste waarde gezet worden doormiddel van een muisklik. Bij het gebruik van deze functie wordt de keurwaarde van de pixel die aangeklikt is gebruikt voor de mask.
Door een enkele klik kan de onderwaarde ingesteld worden, doormiddel van dubbel klikken is het mogelijk om de bovenwaarde van de filter in te stellen.

De functie maakt gebruik van een ``` Tkinter``` event waarbij het dubbel/enkel klikken gelinkt wordt aan een functie. Dit wordt gedaan doormiddel van de onderstaande code:

```python
self.panel.bind("<Button-1>",self.get_low_collor)
self.panel.bind("<Double-Button-1>", self.get_high_collor)
```

De functie zijn zo ingesteld dat deze werken op het coördinaten systeem van de image waardoor de gewenste pixel makkelijk verkregen kan worden.

de kleur van de pixel wordt in dit geval ook opgeladen in een tulp omdat het dan mogelijk is om het direct in het filter toe te passen. De RGB waarden van de pixel wordt verkregen doormiddel van de onderstaande code:

```python
cv2_image[event.y,event.x,0]         # get red color value
cv2_image[event.y,event.x,1]         # get green color value
cv2_image[event.y,event.x,2]         # get blue color value
```

Deze gekregen data word vervolgen opgeslagen in ```self.low_color``` of ```self.high_color```. De variabele worden later in het programma weer aangeroepen voor het filteren van de image.

## 2. Filtering

Nadat de kleur verkregen is en opgeslagen in de waardes ```self.low_color``` of self.high_color``` wordt deze tijdens de analyse en het update van het scherm gebruikt voor het maken van het mask en uit uitfilteren van de gewenste kleuren.

#### 2.1 Mask

De mask wordt gemaakt doormiddel van de ```cv2.inRange()``` functie. Hierbij wordt een binair plaatje gevormd waarbij de pixels die binnen het kleurenbereik vallen wit kleuren. Vervolgens wordt doormiddel van de ```cv2.bitwise_and(cv2_image, cv2_image, mask=mask)``` functie een plaatje geproduceerd die alleen de pixels weergeeft die binnen het keuren bereik valt. De pixels die niet binnen het bereik vallen worden als zwart weergegeven.

#### 2.2 Blur filter van mask

Om er voor te zorgen dat er een gebied om de geselecteerde kleur wordt doorgelaten en kleine punten met de overeenkomende kleur eruit worden gefilterd wordt er gebruik gemaakt van een blur filter die over de mask heen word gelegd. De functie die hiervoor gebruikt wordt is ```cv2.blur()```. Het verschil tussen een afbeelding met en zonder toepassen van de blur is in onderstaande afbeeldingen te zien.

![Afbeelding zonder blur filter](https://github.com/JelleVissers/Movie-analyser/blob/master/image/Schermafbeelding%202017-05-26%20om%2023.40.58.png)  ![Afbeelding met blur filter](https://github.com/JelleVissers/Movie-analyser/blob/master/image/Schermafbeelding%202017-05-26%20om%2023.41.48.png)

Een andere functie die hiervoor gebruikt kan worden is opening en closing een voorbeeld van deze functies is in onderstaande code block te zien.

```python

# kernel for opening
kernel_open  = np.ones((6,1), np.uint8)

# kernel for closing
kernel_close = np.ones((1,6), np.uint8)

# Open image
Image = cv2.imread("file path")

#make new image with opening 
open_img  = cv2.morphologyEx(Image, cv2.MORPH_OPEN, kernel_open)

# make new image with closing
close_img = cv2.morphologyEx(Image, cv2.MORPH_ClOSE, kernel_close)
```

#### 2.3 Blur filter van afbeelding

Zowel het toepassen van een blur filter op de mask als in de afbeelding kan het zoeken naar keypoints vergemakkelijken. Hiernaast kan dit er voor zogen dat er een kenpoint in het hele film gedetecteerd wordt waardoor het resultaat van het tracken van het object en verbetert. De blur kan doormiddel van 2 sliders in zowel x als y richting afgesteld worden binnen een range van 1 tot 50.

De waarde geeft het aantal pixels in die richting aan die er gebruikt worden voor het berekenen van de nieuwe kleurwaarden van de pixels. De gebruikte functie hiervoor is in onderstaande voorbeeld te zien:

```python
frame = cv2.blur(frame,blur_img)
```

Hierbij is ```blur_img``` een tulp met de breedte en hoogte van de gebruikte matrix voor het blur filter.