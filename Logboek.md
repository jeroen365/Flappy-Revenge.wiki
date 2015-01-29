
##Maandag  5 januari
* SKscene opgezet.
* Bewegende grond gemaakt.

##Dinsdag 6 januari
* Sprites gemaakt voor de lucht
* Sprites gemaakt voor de grond
* Sprites van de bird gemaakt
* Sprites voor de pipes gemaakt

##Donderdag 7 janari
* Physics body’s gemaakt voor alle spriteNodes
* Pipes worden gespawned
* vogel hangt in het midden

##Vrijdag 8 januari
* Vlieg functie voor de vogel toegevoegd
* Lucht beweegt nu langzaam mee/ parralax scrolling gemaakt.
* Spel is speelbaar, maar je kan nog niet af.


##Maandag 12 januari
* ContactBitMasks toegevoegd, je kan nu af als je een pipe raakt
* Je kan wel dood, maar niet opnieuw beginnen..

##Woensdag 14 januari
* Een retry knop toegevoegd als je af bent.
* Gravity aangepast en fly functie aangepast, spel is responsiever
* Bug: als je retry-d komen er 2x zoveel pipes, als je nog een keer retry-d 3x zoveel, etc etc

##Donderdag 15 januari
* Bug fix van de pipes
* Retry fucntie opnieuw geschreven, alsmede de begin game functie.
* Naam van het project gewijzigd, nu compiled hij niet meer.


##Vrijdag 16 januari
* Nieuw project gemaakt en code gekopieerd, nu compiled hij weer.
* core van het spel werkt
* Volgende week punten telling

##Maandag 19 januari
* Internet punten telling werkt. Globaal en per game.
* ScoreLabel toegevoegd. 
* Score wordt weergegeven samen met retry knop als je af bent.

##Dinsdag 20 januari
* Begonnen met het bouwen van een shop
* Shop in UIView scaled heel raar, zelfs na duizend constraints.
* Ook de seque naar en van de UIView is heel buggy, overgang kan alleen als de Shop UIView initial View is, niet ideaal.

##Woensdag 21 januari
* Elle lang gezocht naar een goede manier om van een SKScene naar een UIview te gaan.
* Is er niet
* IPV een UIView een tweede SKScene aangemaakt, deze segue gaat wel soepel, shop button toegevoegd.

##Donderdag 22 Januari
* Sprites gemaakt voor de shop.
* Class gemaakt om 1 shop item te laden, class gemaakt om alle shop items in te laden, en die tweede class vervolgens in de shop te zetten, zodat ze altijd onder elkaar geschaald zijn. 
* Code aangepast zodat hij checkt op gekochte items, NSUserdefaults aangemaakt voor de inventory.
Bug onstaan met lasers, die pas de tweede pipe schieten.


##Vrijdag 23 Januari
* Punten worden visueel aangepast als een item gekocht wordt. 
* Laser upgrade werkt nog steeds niet naar behoren, easy game wel.

##Maandag 24 januari
* Hele dag aan de lasers gezeten
* Dynamic lasers pakte wel de eerste pipe die ze zagen, maar bewogen abnormaal haperig. 
* Bug van de lasers uiteindelijk gefixt, alles in de shop werkt naar behoren.

##Woensdag 26 januari
* Sounds toegevoegd.
* Code schoongemaakt
* Een extra upgrade toegevoegd.
* Per ongeluk git gepullt, alles van vandaag voor niks gedaan
* Alles opnieuw gemaakt vanuit een vorige commit, sounds zaten er nog in.
werkt weer.

##Donderdag 27 januari
* Documentatie op orde krijgen.
* (brand alarm)
* Code opgeschoond. 
* GameMenu class gemaakt 