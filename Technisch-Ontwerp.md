
![Waypoint Example](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/344eb581-7715-406e-92b8-6987ab9902c9)
# Waypoint System

Waypoints worden verzameld in de Waypoint Manager Singleton, en worden vervolgens een Bezier path erdoor aangewezen. Deze gebruikt een Quadratic Bezier calculatie waar de curve strength de deviatie van de twee onzichtbare punten voorstelt. Hieronder heb ik een voorbeeld van mijn workflow in Unity, waar ik gebruik maak van editor buttons om een level lay-out te creëren. 

![Een gif van hoe het waypoint systeem werkt](https://cdn.discordapp.com/attachments/1090535677290086440/1106490616780685322/Animation.gif)

Hier is een visueel voorbeeld hoe een Bezier Curve werkt in een wiskundige manier.

![Bezier path wiskunde](https://upload.wikimedia.org/wikipedia/commons/d/db/B%C3%A9zier_3_big.gif)

Lijnen worden getrokken, allemaal met dezelfde positite tussen A en B gerepresenteerd door t die tussen 0.0 en 1.0 staat. Het bezier punt is waar al deze lijnen gezamelijk bij elkaar komen. De formule daarvoor is: 

![High Contrast Formula](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/7d2274dd-ebab-4132-9d3f-577e28e5b227)

# Waypoints

Via inheritance maken wij gebruik van 4 verschillende Waypoint types, allemaal gebaseerd vanuit de originele waypoint. Het Railmovement systeem controleert dan welk type waypoint het is bij aangekomen, en dan 

:green_square:

:red_square::blue_square::yellow_square:

# Railmovement