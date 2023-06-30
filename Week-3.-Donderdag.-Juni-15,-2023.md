<br>

###### 'Feedback van een expert op mijn ontwerp'.
### 'Feedback van een expert op mijn ontwerp'.
Vandaag had ik me aangemeld voor een 'Design Review' met een van de op ontwerp gerichte docenten van de 'Minor Web Design and Development', namelijk Vaslis van Gemert. Ik ging naar deze 'Design Review' met de vraag of hij mij kon adviseren over het integreren van de speelse huisstijl in een ontwerp dat op zichzelf erg modern en daardoor mogelijk wat saai is. Ik presenteerde alle schermen die ik tot nu toe had ontworpen en toonde daarnaast het prototype van de detailpagina. 

De achtergrondkleur van de header van deze pagina verandert op basis van de kleur uit de afbeelding van de betreffende plant. Hierop haakte hij in.

<br>

![...](https://github.com/Marengd/meesterproef-2223/blob/main/docs/img/Productbiografie/Header%20Alternatieven.jpg)

<br>
<br>

###### 'Het advies van een expert'.
### 'Het advies van een expert'.
Het advies over het gebruik van kleur in mijn ontwerp was enorm waardevol. Vasilis gaf me namelijk mee dat, als ik verzadigde kleuren wil gebruiken, ik me zou moeten verplaatsen in de bewoners van de buurt in Amsterdam Oost. 

Beschikken zij over de nieuwste modellen telefoons die deze verzadigde kleuren nauwkeurig kunnen weergeven? Of zien deze kleuren er minder accuraat uit op de telefoonmodellen die zij hebben?

<br>

###### 'Het belang van een frisse blik'.
### 'Het belang van een frisse blik'.
Een ander voordeel van een 'Design Review' is dat er iemand naar je ontwerp kijkt die niet betrokken is geweest bij het ontwerpproces. Deze persoon kan met een frisse blik kijken en punten aanstippen die je zelf misschien niet hebt gezien omdat je zo diep in het ontwerpproces zit. Het baseren van de achtergrondkleur van de header op een kleur uit de afbeelding van de plant is een interessante benadering voor de detailpagina's. 

Ik kreeg echter de vraag wat er zou gebeuren als de afbeelding voornamelijk groen is? Een groene achtergrond, omdat de plant groen is, terwijl de bloem bijvoorbeeld roze is, kan ongewenst zijn. In dat geval zou de achtergrondkleur roze moeten zijn, omdat de focus op de bloem ligt.

<br>

###### 'Feedback van een expert op onze code'.
### 'Feedback van een expert op onze code'.
Voor de 'code review' had ik me aangemeld bij onze projectcoach. Wat ik vooral interessant vond aan deze code review was het mogen meekijken bij de andere projecten. Zo vond ik het bijvoorbeeld boeiend om een kijkje te mogen nemen achter de schermen bij 'Brain'. Uit de code review met onze projectcoach kwam naar voren dat hij ons toegang zal verlenen tot het CMS dat Buurtcampus Oost momenteel gebruikt voor de "Plant Swap" applicatie. 

Op die manier kunnen we met bestaande data werken.

<br>

###### 'Na de feedback van een expert'.
### 'Na de feedback van een expert'.
Vanuit de feedback die Vasilis gaf op de achtergrondkleur van de header, die wordt bepaald door de kleur van de bloem op de afbeelding, heb ik de functie verfijnd. Nu kan er bepaald worden dat, als de prominente kleur in de afbeelding groen is, er gezocht moet worden naar de meest prominente kleur na groen.

<br>


``` js
useEffect(() => {
        const img = new window.Image();
        img.src = imgRef.current.src;
        img.crossOrigin = 'Anonymous';
        img.onload = function() {
            const colorThief = new ColorThief();
            let colors = colorThief.getPalette(img, 5);  // Extract 5 dominant colors from image.

            const nonGreenColors = colors.filter(rgb => !isGreen(rgb));  // Filter out the green color shades.

            let colorToUse;
            if (nonGreenColors.length > 0) {
                // If there are non- green colors, use the most dominant one.
                colorToUse = nonGreenColors[0];
            } else if (colors.length > 1) {
                // If all dominant colors are green, use the second most dominant color.
                colorToUse = colors[1];
            } else {
                // If there's only one color and it's green, use it.
                colorToUse = colors[0];
            }

            const hex = rgbToHex(colorToUse);
            console.log(`Rgb value: ${colorToUse}`);
            console.log(`Rgb value in hex: ${hex}`);
            onColorExtracted(hex);
        };
    }, []);
```

<br>
<br>