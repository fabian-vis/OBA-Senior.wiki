Dag 3

Ik heb heel lang geprobeerd om Alleen cursussen te laten zien in de resultaten bij mijn applicatie. Ik heb ook gewerkt met array.filter om alleen de cursussen eruit te halen. Dit deed ik op de volgende manier: 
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
