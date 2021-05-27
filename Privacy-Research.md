## Web Speech API

Op dit moment wordt alle audio van de web speech API naar Google's Cloud Speech-to-Text gestuurd. Google leidt namelijk de voice industry met spraakherkenning in 120 talen.

Firefox kan wel specificeren op welke server de audio komt die de gebruiker verstuurt.

Voordat de data naar Google wordt gestuurd stript Mozilla de data van gebruikersgegevens. Hierdoor wordt het onpraktisch gemaakt voor Google om associaties te maken op basis van alleen de transcriptie.

Mozilla laat het Google niet toe om de voice requests op te slaan. 

Er kan er gekozen worden of gebruikersdata behouden wordt om de spraakherkenning te trainen. Het staat nu automatisch uit, maar kan worden aangezet.

Alleen met expliciete toestemming van de gebruiker mag je een recording opnemen. Bijvoorbeeld:

- Klikken op een audio knop om een recording te starten
- Een toestemming prompt

Er moet goed aangegeven worden dat er op het moment een recording bezig is. Dit kun je bijvoorbeeld doen door een flitsend microfoon icoontje te plaatsen in je adresbalk.

De gegevens die worden verstuurd naar Google blijven volledig eigendom van de gene die ze verstuurd. Doordat Mozilla de gegevens niet opslaat, tenzij anders wordt aangegeven blijft OBA altijd eigenaar van de recordings. De transcripties die daarvan gemaakt zijn worden echter wel opgeslagen door Google.

## **Mozilla Common Voice & Deep Speech**

Het is niet nodig om een account te hebben voor Common Voice. Wanneer je wel een account hebt krijgt Mozilla je gebruikersnaam en een eventuele avatar. Je e-mailadres wordt niet gedeeld. Er is een leaderboard waarin wordt aangegeven hoeveel recordings elke gebruiker heeft gemaakt, je kunt aangeven of je hierop wilt komen of niet. Ook kun je je account te allen tijde verwijderen en zal je data worden verwijdert.

De Voice Recordings en geschreven zinnen kunnen openbaar gesteld worden in de Common Voice Database onder het [Creative Commons Zero License.](https://creativecommons.org/publicdomain/zero/1.0/deed.nl) 

Ook wordt er gebruik gemaakt van cookies om geïdentificeerde informatie zoals hoe vaak er naar een voice recording is geluisterd, de interactie tussen knoppen, menu's en browser/device informatie. Het is mogelijk om deze data niet op te laten slaan door middel van een [browser add-on](https://tools.google.com/dlpage/gaoptout)

Deep Speech is Mozilla's versie van Google's Cloud Speech-to-Text API. Het verschil tussen deze twee API's is dat Deep Speech lokaal of op de server draait en daarom ook helemaal geen data opslaat op een cloudservice.

## **Sources**

[https://wiki.mozilla.org/Web_Speech_API_-_Speech_Recognition](https://wiki.mozilla.org/Web_Speech_API_-_Speech_Recognition)

[https://commonvoice.mozilla.org/en/privacy](https://commonvoice.mozilla.org/en/privacy)

[https://creativecommons.org/publicdomain/zero/1.0/deed.nl](https://creativecommons.org/publicdomain/zero/1.0/deed.nl)

[https://tools.google.com/dlpage/gaoptout](https://tools.google.com/dlpage/gaoptout)

[https://discourse.mozilla.org/t/data-privacy/69134](https://discourse.mozilla.org/t/data-privacy/69134)

[https://cloud.google.com/speech-to-text/docs/data-logging](https://cloud.google.com/speech-to-text/docs/data-logging)

[https://cloud.google.com/speech-to-text/docs/data-logging-terms](https://cloud.google.com/speech-to-text/docs/data-logging-terms)