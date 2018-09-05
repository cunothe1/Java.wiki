## Functions:
* worldGeneration(forest,dunes,mountains,river,ravine,ocean);
* randomRange(minimum,maximum);
* growPreset(type,i,j,k,l);
* growSea(i,j,k,l);

### worldGeneration();
_syntax: worldGeneration(int,int,int,int,int,int);_

_recommended: worldGeneration(30,25,5,10,4,10);_

Deze functie wordt gebruikt voor het genereren van de functie. De waardes zijn niet in procenten of gestandaardiseerd door de mannier waarop de wereld generatie werkt. Bij (forest) en (dunes) kan men verwachten dat de ingevulde waarde x5 het werkelijke percentage wordt. (Mountains) is wel in procenten. (River) en (Ravine) is de kans dat een spawnblock wordt gegenereerd. Deze getallen zijn in promille omdat de resultaten ernstig geamplificeerd zijn. (Ocean) is de kans dat een oceanblock aan de zijkant spawned. deze wordt vervolgens omringd door een 5x7 veld van water.

### randomRange(minimum,maximum);
_syntax: randomRange(int,int);

geeft een random getal tussen de minimum waarde en maximum waarde.

### growPreset(type,i,j,k,l);
_syntax: growPreset(String,i,j,k,l);_

Een benodigdheidsfunctie voor de wereldgenerator, waarbij i&j de x&y zijn van het spawnblock en k&l de coordinaten zijn van de te plaatsen blokken om het spawnblock heen. 

(type) is een string en momenteel zijn alleen
* "River"
* "Ravine"

### growSea(i,j,k,l);
_syntax: growSea(i,j,k,l);_

Een benodigdheidsfunctie voor de wereldgenerator, i&j zijn de x&y van het spawnblock en k&l is de x&y van eente ontwijken tile.

