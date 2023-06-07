# Game Concept

## Orgineel concept

Project Kaiju, nu titelt Zeebeest, begon als een 3-speler gezamelijk multiplayer spel waar je gezamenlijk een boot bemande en moest communiceren tussen spelers om nuttige informatie zoals monster locaties, en de benodigde rotatie van het schip kon doorgeven. Dit level aan teamwerk bracht een level aan tactiek in het spel.

## Pivot concept

Nu is Zeebeest een single-player, on-rail shooter. De speler bemand een turret-stijl geweer aan de boeg van een FRISC, klein genoeg om door de kleine havens te varen waar de oktopus aanvalt. In een donkere atmosfeer vecht je met het monster groter dan leven. 

## Gameplay en Doel

De speler maakt gebruik van een waypoint systeem om van punt A naar B te gaan met een automatische snelheid. Hier wordt bezier wiskunde toegepast zodat de speler soepelle bochten maakt door het water heen inplaats van harde rotaties. De speler kan een kleine deviatie maken van dit pad door links en rechts te varen om obstakles, aanvallen, en projectielen te vermijden. Eens de boot bij specefieke waypoints aankomt komt deze tot een stop en neemt de speler beheer van het geweer. Schiet alle tentacles neer en verdedig jezelf om zo snel mogelijk weer weg te kunnen varen. Het doel is uiteindelijk om binnen de tijd met voldoende levens-punten naar het eind te komen, en de monster octopus te verslaan. 

## Doelgroep en Doelsteling

De doelstelling van Zeebeest is het trekken en werven van potentiele werknemers voor de Marine. De ideale doelgroep zijn dus mannen en vrouwen tussen de leeftijd 17 en 21 met een affiniteit met denken in stresvolle situaties en strategisch inzicht.

## Userskills



## OnePage

![image](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/63a2d315-2a76-4a0b-8d13-724eb4a686f9)

## Gameplay Loop

![image](https://github.com/RekCus/Project_Kaiju_Redemption_Arc/assets/54799110/2552ea7c-8af5-465d-958d-6994dc045413)

# Interacties

## GunLook

Tentakels en anderen doelwitten zullen niet altijd voor recht voor de speler's neus komen, daarom kan de speler links en rechts kijken om deze nog steeds in het vezier te krijgen. Dit maakt gebruik van de Q en E knoppen voor links en rechts De hoeveelheid rotatie is vast, en werkt in een snelle hoofd omdraai. 

```mermaid
  flowchart TD;
      idStart(( ))-->idMouseEvent(Player moved mouse);
      idMouseEvent-->idRot(Rotate gun towards mouse position);
      idStart-->idA(Player pressed the A key);
      idA-->idPanRight(Pan camera to the right and rotate the gun with it);
      idStart-->idD(Player pressed the D key);
      idD-->idPanLeft(Pan camera to the left and rotate the gun with it);
      idRot-->idStop(( ));
      idPanRight-->idStop;
      idPanLeft-->idStop;
```

## Tentacle Attack

De tentakel zal een visueel effect hebben om te indiceren dat hij bijna gaat aanvallen. Val de tentakel snel genoeg aan, en zijn aanval breekt af. Dit creëert een nood voor de speler om snel te reageren en zijn doelwitten te prioriseren. Vaalt de speler in dit aspect? Dan word hij geraakt en krijgt hij schade. 

```mermaid
 flowchart TD;
      idStart(( ))-->idAttack(Tentacle starts attack);
      idAttack-->idLean(Tentacle leans back);
      idLean-->idPause(Tentacle pauses);
      idPause-->idParticle(Show particle effect);
      idParticle-->idCheckPlayerDmg{ };
      idCheckPlayerDmg-->|Player did enough damage during pause|idFlinch(Tentacle flinches and stops it's attack);
      idCheckPlayerDmg-->|Player didn't do enough damage during pause|idResumeAttack(Tentacle attacks player);
      idFlinch-->idStopAnim(Tentacle stops animation);
      idResumeAttack-->idStopAnim;
      idStopAnim-->idStop(( ));
```

## Equipment