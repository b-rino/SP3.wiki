**Funktionelle krav**
Der er følgende krav til systemet:

1. Der skal være en startmenu (i tekst), hvor brugeren kan vælge mellem at
*.  Oprette sig som bruger
*.  Logge sig ind som bruger

2. Der skal være en hovedmenu (i tekst), hvor brugeren kan vælge mellem at
*. Søge efter en bestemt film
*.  Søge alle film i en kategori
*.  Se sin liste over sete film
*.  Se sin liste over gemte film

3. Når brugeren får præsenteret en liste over alle film i en kategori, alle sete film
eller alle gemte film, skal brugeren kunne vælge én af filmene

4. Når brugeren har valgt en film, skal det være muligt at vælge mellem at afspille
filmen (dette gøres naturligvis ikke ”rigtigt” men blot ved at skrive ”Titanic
afspilles nu..” eller noget lignende), gemme filmen i sin liste over film, han eller
hun ønsker at se senere eller slette filmen fra listen over film, han eller hun vil
se senere. Vælger brugeren at afspille filmen, skal den gemmes i hans eller
hendes liste over afspillede film.

5. Brugernes login-oplysninger (brugernavn og password) skal gemmes i en fil, så
de kan indlæses når programmet startes op igen.

6. Der skal være fornuftig håndtering af fejl. Hvis der opstår fejl i programmet
skal de håndteres passende steder og brugeren skal informeres, hvis det er
relevant. Overvej hvem fejlen skal kommunikeres til. En IOException (som kan
opstå, når man læser ind fra en fil) vil fx gøre, at programmet fra brugerens
synspunkt ikke virker. Hvordan formidler vi til brugeren, at der er opstået en
fejl?

EKSTRA FUNKTIONER:
Der kan tænkes en masse ekstra features ind, som fx (ikke prioriteret rækkefølge)

1e En bruger vil gerne søge efter film, der har rating større end 8,5

2e En bruger vil gerne søge efter film fra 80’erne

3e Der skal kunne tilføjes og fjernes kategorier på en nem måde, fx ”Christmas”
eller ”Halloween”

4e Der skal kunne tilføjes film, serier, sæsoner og episoder hvis brugeren er
administrator

5e Data om brugeres lister skrives ned i en fil, når programmet lukkes.

6e En bruger kan være klassificeret som ”barn” og må således kun se film i
kategorien ”Family”

7e Der skal kunne tilføjes nye typer medier, som fx e-bøger, lydbøger eller spil

8e I kan lave en grafisk brugergrænseflade med Processing eller med Java Swing
eller Java FX
