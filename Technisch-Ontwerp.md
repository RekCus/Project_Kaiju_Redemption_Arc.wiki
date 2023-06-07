
# Waypoint System

Eens, wegens de pivot, we een Way point Systeem nodig hadden, hebben we een basis systeem gemaakt die punten op de kaart zetten en de speler er tussen zal bewegen in constante motie en zonder draai. Dit voelde natuurlijk in gameplay zeer stijf en elke keer als de camera snapte naar de nieuwe look at rotatie, bracht het de speler uit de immersie. Hiervoor was een oplossing nodig.

![Waypoint Example](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/344eb581-7715-406e-92b8-6987ab9902c9)




## Quadratic Bezier Curves

![Animation](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/23d0bcb6-f320-487c-8705-cf9b55103198)

Een wiskundige formule die, aan de hand van 4 punten en een index t die van 0 tot 1 een positie bepaald die over de index een curve representeert. Dit doet het door drie lijnen te tekenen tussen de 4 punten, deze zijn genoteerd; <br>
P0 –P1, [Grijs] <br>
P1 – P2, [Grijs] <br>
P2 – P3. [Grijs] <br>
Vanuit deze drie lijnen worden twee lijnen getekend op het index t punt. <br>
P0P1 – P1P2 [Groen] <br>
P1P2 – P2P3 [Groen] <br>
En hieruit wordt de laatste lijn getrokken tussen de laatste twee lijnen [Blauw]. De index t op die laatste lijn is vervolgens het punt die de Bezier curve opmaakt [Rood]. In praktijk ziet het er zo uit. 

![Bezier path wiskunde](https://upload.wikimedia.org/wikipedia/commons/d/db/B%C3%A9zier_3_big.gif)
<br>
![High Contrast Formula](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/7d2274dd-ebab-4132-9d3f-577e28e5b227)
## Aftstand en ‘Curve Strength’

Toen ik dit testte deed ik dit op een klein schaal met een static nummer [1] als amplificatie zoals de calculatie hierboven. Hier kwamen problemen mee later toen we het omhoog schaalde naar grotere afstanden tussen way points. Dit paste ik aan door een CurveStrength variabel in mijn way points. Deze worden geupdate vanuit de WaypointManager. Dit zorgt er voor dat curves hetzelfde werken op grotere afstanden 

## Editor Tools

Om constant gesleep te voorkomen en een goede workflow te hebben om levels op te bouwen maken we gebruik van verschillende editor buttons. Functions die nergens in de code aangeroepen wordt behalve voor wanneer editor knop ingedrukt wordt. 

![Een gif van hoe het waypoint systeem werkt](https://cdn.discordapp.com/attachments/1090535677290086440/1106490616780685322/Animation.gif)

***

# Railmovement

## Basic set-up

Een rail follower script doet twee dingen, het volgt het pad en geeft aan wanneer hij bij zijn destinatie is aangekomen. Het doet dit door de afstand te pollen tussen 0 en 1, dit wordt gerepresenteerd door de currentProgress variable. Deze kon toen alleen linear over deze lijn bewegen zonder vertraging, acceleratie, en pauzes. 

## Ease-In & Out

Gebruik maakend van de Mathf.Max kunnen we calculaties maken die langzaam de snelheid verminderen We zetten de snelheid precentage gelijk tot de progress, of inversed als hij versneld. Door het gebruik van een minimum speed percentage zorgen we er voor dat deze snelheid nooit lager dan die percentage.

## Toekomstige veranderingen

Om de harde stop te voorkomen zonder het spel te langzaam te laten voelen willen we dit omzetten naar een expentionele curve inplaats van een linear curve

***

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

