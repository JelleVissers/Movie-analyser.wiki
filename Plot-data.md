# Plot tracking data
---
## 1. plotting

Voor het plotten van de data wordt er gebruik gemaakt van de library ```matplotlib```. Er wordt hiebij gebruik gemaakt van een standaard 2D grafiek. de grafiek voor X positie wordt als volgt gemaakt.

```python
x_place = plt.figure("Place X")
plt.title('Place X')
plt.xlabel('time (ms)')
plt.ylabel('place X (mm)')
plt.plot(t_pu,x_pu,'gx',t_p,x_p,"black")
```
vervolgen wordt doormiddel van het ```.savefig()``` command het figuur opgeslagen.

Er worden verschillend signalen in de zelfde grafiek geplot. Voor de plaats zijn dit zowel de datapunten als het gefilterd signaal. Voor de snelheid zijn dit de berekende datapunten, gefilterde datapunten een het gefilterd signaal. Bij de acceleratie worden de zelfde datapunten weergegeven.

