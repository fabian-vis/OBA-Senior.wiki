# Dag 1 en 2 

Deze dagen stonden vooral in het tekenen van designen en Setup. Aan het begin waren er vooral proberen met de wifi en de api connectie. Mijn doel was om oudere mensen gemakkelijk naar een cursus of lezing te laten zoeken zodat zij een duidelijk overzicht hebben van: Waar de cursus is, hoelang die duur, wat die kost etc.

zo ziet het er nu uit als ik op oba.nl een cursus op zoek:

<img width="735" alt="Schermafbeelding 2022-03-16 om 12 11 33" src="https://user-images.githubusercontent.com/70572501/158577269-072300c8-a77e-4a8d-9733-fc30be661ed3.png">

ik moet dan op meer informatie klikken en dan krijg ik het onderin ergens te zien:

<img width="779" alt="Schermafbeelding 2022-03-16 om 12 12 29" src="https://user-images.githubusercontent.com/70572501/158577401-f4ecb1d7-ffa7-401a-9371-efa0d00494d8.png">

Uiteindelijk ben ik op deze schets gekomen:

<img width="1177" alt="Schermafbeelding 2022-03-16 om 12 14 45" src="https://user-images.githubusercontent.com/70572501/158577875-a79f4edc-38b6-4180-bf38-d4379eed5b75.png">




# Dag 3

Ik heb heel lang geprobeerd om alleen cursussen te laten zien in de resultaten bij mijn applicatie. Ik heb ook gewerkt met array.filter om alleen de cursussen eruit te halen. Dit deed ik op de volgende manier: 
```javascript 
 let newData = data.results.filter(element => {
                if (element.formats[0].text === "Cursus") {
                    return true
                } else {
                    return false
                }
            })
```

Toen kwam ik erachter dat als ik wilde zoeken dat ik op het volgende probleem kwam. elk format wat de tag "Cursus" had had al hun belangrijke informatie in een array die custom.text heette. Hieruit wilde ik de locatie tijd datum en prijs halen. Dit zat allemaal in 1 string dus die moest ik er uit halen met string.split(" ") om alles wat gedivided met een spatie was in een apart gedeelte van een array zetten. Vervolgens waren er ook nog gedeeltes van de string die alleen met . divided waren (ik snap echt niet waren dit zo slecht gedaan was). Dus moest ik nog een keer string splitten maar dan met punt.
```javascript 
const myArray = string.split(" ")
    // string splitten want alles stond in 1 string
    const string2 = myArray[17]
    // sommige dingen stonden met punten, retarded dus moest dat ook weer splitten
    const myArray2 = string2.split(".")
```

Zo zag de string eruit:

<img width="630" alt="Schermafbeelding 2022-03-16 om 12 06 53" src="https://user-images.githubusercontent.com/70572501/158576500-71996464-f039-497b-8e0e-35f5ebb57063.png">
<img width="640" alt="Schermafbeelding 2022-03-16 om 12 06 19" src="https://user-images.githubusercontent.com/70572501/158576410-4acfdc5e-cbff-4cad-8524-0edb3ed32bcf.png">



En uiteindelijk is het mij gelukt om die string dus op te splitten en zo duidelijk weer te geven op de pagina

<img width="478" alt="Schermafbeelding 2022-03-16 om 12 16 14" src="https://user-images.githubusercontent.com/70572501/158578111-8733009a-47ad-4a5d-a5bd-fa3ea30c4f94.png">

Het volgende probleem was dat mijn zoekfunctie niet goed werkte omdat custom.text niet op elke gezochte functie werkte zelfs als ik als gefilterd had op cursus. Mijn array.filter() functie werkte alleen kwam ik er achter dat cursus niet classification is. Ik heb er dus voor gekozen om nu alle resultaten te veranderen naar informatieboeken zodat de gebruiker alleen informatie boeken krijgt. Hierdoor leert de gebruiker wat.



