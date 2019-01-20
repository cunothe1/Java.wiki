# Functions:
* main(String[]);
* start(Stage);
* drawMoves(Characters);
* draw(GraphicsContext, World);

## main();
syntax: main(String [] args);

Deze functie wordt gebruikt voor het uitvoeren van alle codes, oftewel het startknop van de game.

## start();
syntax: start(Stage primaryStage) throws Exception ;

In deze functie wordt canvas van de game gemaakt en alle op gezet. Dus de wereld, blokken en units worden hierin aangeroepen en gezet op de canvas. Daarnaast wordt ook in de start(); van muis een object gemaakt, waardoor muisinteractie mogelijk wordt gemaakt.

## drawMoves();
syntax: drawMoves(Characters c);

In deze functie wordt aangegeven tot hoe ver de geselecteerde unit kan bewegen, dus naar welke blokken een unit op dat gegeven moment en positie kan gaan.

## draw();
syntax: draw(GraphicsContext g, World w);

In deze functie wordt de werkelijke tekenopdracht van de blokken, o.a. forest, dunes, mountain, uitgevoerd. Die vervolgens in de start functie wordt aangeroepen.    