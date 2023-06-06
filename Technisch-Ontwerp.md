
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

# Camera Tilt
## Oude systeem (Angle Snap)

![Old Angle Snap System](https://cdn.discordapp.com/attachments/1085706917835444226/1115619039331483778/Aimsnap.gif)

Het huidige (oude) systeem dat we nu hebben laat je 3 verschillende hoeken zien om je tegenstanders te kunnen aanvallen. Hiervoor moet je op Q en E drukken om te kiezen welke angel je wilt zien.

Deze hoeken zijn alleen een beetje matig. We hebben meerdere keren commentaar gekregen van de user tests dat deze niet zo goed aanvoelen omdat je bijvoorbeeld een tegenstander net ‘out of frame’ ziet en je erop mikt maar vervolgens de camera angel veranderd Gaat je crosshair gelijk mee en moet je weer je muis van plek veranderen alleen maar om op je tegenstander te kunnen schieten.

Dus voor dit commentaar hebben we 2 mogelijke alternatieven bedacht.
## Nieuwe Systemen
### Linear Rotation

![Linear Rotation Design](https://cdn.discordapp.com/attachments/1085706917835444226/1115618060624212048/image.png)

De manier hoe de linear rotation werkt is dat je je een maximale draai radius hebt, je kunt vervolgens met “Q” of “E” je Camera kantelen maar dan lineair in plaats van dat ie “Snapt” 

Maar als je tegenstander aan de andere kant van het scherm staat kan het lastig zijn om van Links helemaal naar rechts te moeten draaien dus hadden we hiervoor een “Reset Angle” knop (“W”) om je weer terug op het midden te zetten.

**Pro's**
* Meer controle over de camera angle
* Makkelijker om te produceren

**Con's**
* Snelheid kan makkelijk te hoog of te laag zijn
* Lastig om van maximale linker angel naar de maximale rechter te gaan

### Angle Snap Adjusted

![Angle Snap Adjusted Design](https://cdn.discordapp.com/attachments/1085706917835444226/1115618094900052068/image.png)

Voor de Snap Angle Adjusted hebben we het originele systeem als een basis genomen omdat van andere user tester ze het wel fijn vonden dat het lekker snel en responsieve was maar het probleem bleef de crosshair placement

Voor dit hadden we bedacht dat je bepaalde “Overlap” Area’s had als je crosshair in deze area zit dan “Flipt” ie de positie van de crosshair zodat voor de speler zijn muis relatief op de zelfde plek blijft richten.

Als je in de linker “Overlap” zit en daarna naar rechts gaat kijken dan moet er niets nieuws gebeuren, omdat deze scenario zo uniek is en niet echt van toepassing komt voor de speler hebben we gekozen om alleen maar de positie te “Flippen” als de speler draait naar de kant waar die naartoe wilt richten

**Pro's**
* Vlot en “snappy”
* Control Scheme blijft het zelfde dus hoeven spelers zicht niet aan te passen aan het nieuwe systeem als ze de oude niet slecht vonden

**Con's**
* Meer development resources, omdat je moet vaststellen waar de crosshair zit voordat je van angel veranderd
* Kan desoriënterend zijn voor sommige spelers

