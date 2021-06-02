Voor het prototype hebben we een database nodig waar we onder andere de naam, de scores en oefeningen van het kind opslaan. Hierdoor moeten we niet alleen kijken naar de performance en mogelijkheden van de database die we gebruiken. Het is ook van groot belang dat het betrouwbaar is. Het moet een veilige manier van storage bieden. Bovendien moeten we wederom kritisch kijken naar het privacybeleid en weten waar de data terecht komt achter de schermen. Omdat we met Javascript te maken hebben, hebben we ervoor gekozen om de data in een NoSQL manier op te slaan (document-based). Deze vorm van data opslaan is vaak goedkoper en sneller. Hierdoor komen we direct op twee grote namen uit: MongoDB en Firebase.

## Firebase
<img width="432" align="right" alt="ISO-table of Google's Firebase" src="https://user-images.githubusercontent.com/25977763/120456101-97d82380-c395-11eb-841d-a92e99f26a11.png">

De beveiliging van Firebase is onbetwist voldoende. Zoals te zien is in het schema rechts, voldoen alle storage items van Google aan de meeste ISO vereisten. De toepassing die in het geval van PraPla het beste zou werken is Google Firestore. Dit is een cloud-based realtime database met een gebruiksvriendelijke interface om documenten te bekijken en eventueel aan te passen. Firestore voldoet zelfs aan alle ISO's die van belang zijn op dit gebied.

De privacy blijft echter wel een dingetje bij Google. Veel van Firebase's opties houden de IP-adressen van gebruikers bij. Dit is vaak nodig voor authenticatie of het verhandelen van events die getriggerd worden door interactie van de gebruiker. Het is vrij onduidelijk wat er precies met deze informatie gedaan wordt. In de privacywetgeving wordt aangegeven dat Google deze data voor commerciële doeleinden mag gebruiken. Dit zou dus inhouden dat Google de gebruikersdata mag doorverkopen aan derde partijen of mag inzetten voor personalisatie. 

Dit biedt voor ons dus geen oplossing, aangezien we niet willen dat de namen van de kinderen, inclusief de IP-adressen van hen in handen komen van bedrijven. En de privacy van het kind gaat voor alles.

## MongoDB
Ons hoofd draait hierdoor direct naar MongoDB Atlas. Dit biedt dezelfde mogelijkheid om documenten te bekijken en te bewerken via een User Interface. De interface is wat minder makkelijk te gebruiken als die van Firebase. Het grootste probleem is de taalgebruik. Door veel jargon en gebruik van algemene termen is soms onduidelijk wat je onder een tab, button of menu gaat vinden. Dit kan dus wat moeilijk zijn voor docenten om oefeningen toe te voegen.

De privacy van de data uit de database wordt echter een stuk beter gewaarborgd in vergelijking met Firebase. Door het gebruik van de database worden ook gegevens van de gebruiker opgeslagen, zoals IP-adressen bijvoorbeeld. Het blijft echter bij Mongodb liggen en wordt niet verkocht aan derde partijen. Deze data wordt enkel ingezet om de features aan te bieden.

Ook op gebied van performance heeft MongoDB ook een streepje voor. Beide databases zijn geschikt om projecten te kunnen handelen op grote schaal. De performances liggen dicht bij elkaar en vanwege de vele factoren die invloed hebben op de performance van de app is het moeilijk om te zeggen dat de ene nu echt beter is dan de ander. Maar als we kijken naar onafhankelijke partijen die beide getest hebben, heeft MongoDB Atlas een iets betere performance.

De datarepresentatie is ook in JSON, waardoor het vrij makkelijk is om de structuur van de database te visualiseren. SQL injecties zijn niet mogelijk, wat extra beveiliging van de data bied. En boven alles: als MongoDB geïnstalleerd is op je eigen server is het gebruik gratis, waarbij Firebase je altijd de servers van Google gebruikt en moet betalen naar gebruik.

## Sources
[Google Cloud Platform Terms of Service](https://cloud.google.com/terms/)

[Privacy Policy for Firebase](https://www.privacypolicies.com/blog/privacy-policy-firebase/)

[Privacy Policy MongoDB](https://www.mongodb.com/legal/privacy-policy)

[Firebase vs. MongDB](https://www.excellentwebworld.com/mongodb-vs-firebase/)
