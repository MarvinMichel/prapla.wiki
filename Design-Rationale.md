# Table of Contents

- [Debriefing](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#debriefing)
  - [Opdracht](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#opdracht)
  - [Plan van Aanapak](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#plan-van-aanpak)
    - [Hoofdvraag](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#hoofdvraag)
    - [Requirements List](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#requirements-list-moscow)
    - [Job Stories](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#job-stories)
  - [Planning](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#planning)
- [Design](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#design)
  - [Feedback](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#feedback-in-applicatie)
    - [Positief](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#positieve-feedback)
    - [Negatief](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#feedback-op-onjuiste-antwoorden)
    - [Iconen](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#feedback-door-gebruik-icoon)
  - [Focal points](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#focal-points)
- [Code](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#code)
  - [Nuxt](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#waarom-nuxt)
  - [Database](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#database)
  - [Cloudinary](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#cloudinary)
  - [Moduleren](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#moduleren)
  - [Auth](https://github.com/MarvinMichel/prapla/wiki/Design-Rationale#auth)

# Debriefing
**Applicatie:** Praatje-Plaatje(PraPla) <br />
**Tijdsduur:** 5 weken  <br />
**Onderzoeksdoel:** Een validatie van het product Prapla door eindgebruikers en stakeholders, en een inventarisatie van benodigde technologie en content voor een MVP.  <br />
**Design Challenge:** Onderzoek met werkende prototypes de mogelijkheden van een combinatie front-end en een voice platform, met name de Mozilla Web Speech API.  <br />
**Stakeholders:** Yuri (Product Owner), de OBA Nieuw West, onderzoeksgroep HvA Applied AI en een NT2 voorschool. (Wellicht ook Mozilla).  <br />
**Doelgroep:** Kinderen tussen van 4 tot 6 jaar oud, die niet goed Nederlands praten.

## Opdracht
Als team gaan we aan de slag om een prototype te maken van de interactie van het kind met Praatje-Plaatje. Praatje-Plaatje is een web-applicatie voor jonge kinderen die geen goed Nederlands spreken, om spelenderwijs de taal te leren. Hiermee willen we voorkomen dat zij een taalachterstand ontwikkelen en achterlopen met de lesstof op de basisschool.

Het is de bedoeling dat we eerst onderzoek gaan doen naar de bruikbaarheid en privacy omgang van de Mozilla Web Speech API in het Nederlands. Vanuit daar kunnen we een interface bouwen en ontwerpen voor kinderen om de oefeningen op te doen. Er moet ook een CMS systeem zijn om de oefeningen bij te houden. Voor nu mag dit ook een Excel sheet zijn (er is eerder al een CMS systeem ontwikkelt). De focus ligt nu vooral op het combineren van de front-end en de speech-interface.

## Plan van aanpak

### Hoofdvraag

- **Is Mozilla Web Speech API een geschikt platform voor Prapla?**

De Mozilla Web Speech API werkt (nog) niet goed in het Nederlands. De Nederlandse dataset levert niet altijd betrouwbare en valide resultaten De vraag is in hoeverre dit het geval is. Ook zijn de privacy issues niet duidelijk. Mocht deze onderzoeksvraag met **nee** beantwoord worden, zoeken we een alternatief.

### Requirements-list (MoSCoW)

- **Must Haves:**
- [x] Onderzoeksrapport over de resultaten en privacy van Mozilla Web Speech API
- [x] Een Nederlandstalige versie van de huidige Phase Matcher
- [x] Een connectie met een externe dataset van woorden
- [x] Feedback wanneer de gebruiker moet praten/luisteren

---

- **Should Haves:**
- [x] Afbeeldingen bij de woordjes
- [ ] Een CMS om woorden en afbeeldingen te beheren

---

- **Could Haves:**
- [ ] Vier verschillende categorieën van oefeningen

---

- **Would Haves:**
- [x] Nieuwe vormgeving voor de interface van het kind
- [ ] Een alternatief voor de knop voor spraakherkenning
- [ ] Spraak animatie op basis van een speech equalizer

### Job Stories
- Wanneer ik op de app kom wil ik mijn naam zien zodat ik weet dat ik op het goede account zit **(M)**
- Wanneer ik op de app kom wil ik de juiste oefening kunnen starten zodat ik kan beginnen met oefenen. **(M)**
- Wanneer ik op de app kom wil ik dat de juiste soort oefening wordt getoont zodat ik op mijn niveau verder kan gaan **(M)**
- Wanneer ik een woord verkeerd uitspreek, wil ik weten dat ik deze verkeerd heb uitgesproken, zodat ik het opnieuw kan proberen. **(M)**
- Wanneer ik een woord goed heb uitgesproken, wil ik dat weten, zodat ik door kan gaan met een nieuw woord. **(M)**
- Wanneer ik een woord zie wil ik een afbeelding zien zodat het duidelijk is waar het woord om draait. **(M)**
- Wanneer ik bezig ben met een oefening op PraPla, wil ik horen hoe het woord uitgesproken moet worden, zodat ik het woord zelf goed kan uitspreken. **(M)**

- Wanneer ik een woord goed heb uitgesproken wil ik weten hoeveel woorden ik nog moet zodat ik gemotiveerd word om door te gaan. **(S)**
- Wanneer ik een woord goed heb uitgesproken, wil ik positieve feedback krijgen, zodat ik gemotiveerd blijf. **(S)**
- Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een score zien van hoeveel woorden ik goed heb uitgesproken zodat mijn docenten en ik mijn progressie kunnen zien. **(S)**
- Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een beloning (bijv. een sticker) uitkiezen voor het goed uitspreken van elk woord, zodat ik gemotiveerd word om door te gaan. **(S)**

- Wanneer ik PraPla gebruik wil ik mijn app kunnen personaliseren zodat ik het leuk kan houden voor mezelf **(C)**
- Wanneer ik met een oefening bezig ben wil ik later terug kunnen komen zodat ik weer verder kan gaan waar ik was gebleven. **(C)**

## Planning

***Elke maandag, 10:00***
Voortgangsgesprek met coach (Koop)

***Elke vrijdag, 10:00***
Sprint pitch met opdrachtgever (Yuri)

***Elke vrijdag, 13:30***
Code review en code merging

# Design
Voor de gebruikers van PraPla is feedback een zeer belangrijk aspect in de applicatie. Door middel van feedback proberen wij de gebruiker gemotiveerd te houden en maken wij het duidelijk wat de bedoeling is. De feedback is niet alleen visueel, maar ook auditief. Dit is belangrijk aangezien onze gebruiker nog niet goed kan lezen. 
Verder hebben wij ook veel aandacht besteed aan de focal points en visuele hiërarchie. Hiermee maken wij het voor de gebruiker duidelijk waar zij zich op moeten focussen.

## Feedback in applicatie
![Screenshot 2021-06-14 at 13 14 31](https://user-images.githubusercontent.com/59770136/121883817-7de1fd80-cd12-11eb-9c66-e5f5227bb428.png)

### Positieve feedback
Positieve feedback is erg belangrijk voor de gebruiker om gemotiveerd te blijven. Uit [ons onderzoek](https://github.com/MarvinMichel/prapla/wiki/Design-for-Kids) is gebleken dat kinderen op alles feedback willen, en als ze iets goed doen willen ze graag een beloning krijgen. Wij hebben daarom als positieve feedback:
- `Positief geluid`: Juist antwoord positieve lading geven
- `Groene achtergrond`: Juist antwoord positieve lading geven
- `Aanmoedigende stem`: Kind aanmoedigen zo door te gaan
- `Positief uitgebreid geluid`: Na elke afgeronde oefening is er een uitgebreid blij geluid met o.a. geklap op de achtergrond

### Feedback op onjuiste antwoorden
Bij onjuiste antwoorden moeten de kinderen niet te gedemotiveerd raken. Tijdens ons testen is gebleken dat het geluid na een fout te negatief is. Wij hebben dit daardoor vervangen met een scheet geluid om aan te duiden dat een fout niet te serieus genomen moet worden. Verder proberen wij het duidelijk te maken wat er fout gegaan is door de stem te laten vertellen wat hij verstond als antwoord, en hoe de correcte uitspraak van het woord klinkt. Vervolgens krijgt het kind dan nog een kans. De feedback op onjuiste antwoorden is:  
- `Scheet geluid`: Onjuist antwoord niet te serieus laten overkomen
- `Oranje achtergrond`: Aanduiden dat het antwoord niet goed was
- `Stem legt uit`: De stem legt uit wat hij verstond, en herhaald hoe het woord uitgesproken moet worden

### Feedback door gebruik icoon
![Screenshot 2021-06-14 at 13 53 13](https://user-images.githubusercontent.com/59770136/121888117-e2ec2200-cd17-11eb-912f-4ad641fab87f.png)

Door middel van het icoon op de knop proberen wij de interactie aan de kinderen  duidelijk te maken. Het is voornamelijk belangrijk om aan te duiden wanneer de app naar het kind luistert. Wij gebruiken de call-to-action knop als aanduiding wat het kind kan verwachten als ze er op klikken. 

- `Pijltje`: Naar volgende vraag
- `Microfoon`: Activeer microfoon om te luisteren
- `Oor + animatie`: App is aan het luisteren naar je stem

## Focal points
![Screenshot 2021-06-14 at 14 13 43](https://user-images.githubusercontent.com/59770136/121890541-c1d90080-cd1a-11eb-8fb4-e71735f10d39.png)

Een eenvoudige interface met een duidelijke visuele hiërarchie is belangrijk voor onze doelgroep. Wij hebben de interface daardoor op elk scherm beperkt tot 1 knop (call-to-action), en een klein kruisje. Met deze interface hoeven de kinderen constant maar op 1 knop te klikken, wat de interactie simpel houdt. Verder is er een focus gelegd op het lidwoord bij elk woord. Dit was belangrijk voor onze client. Het blijkt dat kinderen die Nederlands leren veel moeite hebben met het leren van de correcte lidwoorden.

Kort gezegd zijn dus de belangrijke punten in het design:
- Focus op knop
- Simpele interactie
- Lidwoord duidelijk
- Kruisje klein

# Code

## Waarom Nuxt?
Vue runt eigenlijk altijd op de clientside. Het grootste verschil met Nuxt is dat Nuxt ook server-side rendering kan uitvoeren. Met server-side rendering kun je sneller alle data vanaf de server aan de client laten zien. Meestal hebben servers een beter internet dan je gebruiker. Hierdoor laad de pagina over het algemeen sneller.

Nuxt bied ook een overzichtelijk structuur aan. Dit houdt in dat je de applicatie makkelijk zou kunnen uitbreiden naar een groter project.

Met Nuxt kun je ook sneller een prototype in elkaar zetten. Het bied automatische routing aan, en opties om dit uit te breiden via eventuele server-middlewares. Je hoeft bijvoorbeeld ook niet je componenten te importeren, dat doet Nuxt automatisch voor je op basis van de bestandsnamen.

In het kort, Nuxt heeft al veel voorgeschreven functies die het de codeurs gemakkelijk maakt om een prototype in elkaar te zetten, die ook nog eens schaalbaar en overzichtelijk is. Als je niet het wiel opnieuw wilt uitvinden, kun je beter Nuxt gebruiken. Anders maak je het jezelf erg lastig.

## Database
De database wordt gebruikt om oefeningen en gebruiker in op te slaan. Omdat NoSQL over het algemeen betere prestaties levert en goedkoper is in gebruik dan SQL databases maken we hier gebruik van. De twee beste opties hiervoor zijn Firebase en MongoDB, maar wij hebben gekozen voor de laatstgenoemde vanwege privacy redenenen.

Omdat Nuxt een front-end framework is, kunnen we geen node schrijven en hierdoor ook niet direct een verbinding maken met MongoDB. Hiervoor heeft Nuxt een oplossing in de vorm van server-middleware. Dit zijn kleine modules die kunnen functioneren als API endpoints. Hier kun je wel node schrijven en data sturen naar de front-end kant. In de directory `server-middleware` in de root van het project kun je alle server-side code vinden, opgesplitst in routes, mongoose models, een database connectie en een main bestand.

Omdat we op voorhand al models van onze objecten wilde gebruiken hebben we gekozen voor het gebruik van Mongoose. Hiermee creëren we ook een connectie met onze database.

```js
import mongoose from 'mongoose'
import dotenv from 'dotenv'
dotenv.config()

// Setup the database connection
mongoose.connect(process.env.DB_URL, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
})
const db = mongoose.connection

db.on('error', console.error.bind(console, 'Can\' connect to database:'))
db.once('open', () => {
  console.log('MongoDB is connected!')
})

export default db
```

De URL van de database bevat een username en password voor de connectie. Hierdoor gebruiken we `dotenv` om deze voor het publiek te verbergen. Vervolgens maken we een connectie met de database en loggen we een message naar de console om te communiceren of de connectie is gelukt. Vervolgens exporteren we de database, zodat we deze kunnen gebruiken door de rest van de server en de connectie wordt gemaakt op het moment dat de server begint te draaien.

De models die je in de gelijknamige directory kunt vinden dienen als een voorbeeld van objecten. We kunnen ze echter ook gebruiken als collectie om in te zoeken. Dit maakt het in de API endpoints makkelijker om onderscheid te maken tussen oefeningen en gebruikers. In de auth route gebruiken we bijvoorbeeld de `User` model om te zoeken naar het wachtwoord wat de gebruiker heeft ingesproken om hier vervolgens de authenticatie mee te regelen.
```js
import { Router } from 'express'
import User from '../models/User'

const router = Router()

router.post('/', async (req, res) => {
  // Controleer of de gebruiker bestaat
  const user = await User.findById(req.body.secret)
  if (!user) {
    // Stuur een authenticatie error als user niet bestaat in database
    res.status(401).send({ 'error': 'User not found!' })
  } else {
    // Gebruik cookie-sessions om authenticatie te regelen na page-refresh
    req.session.user = user
    res.json(user)
  }
})

export default router
```

## Cloudinary
We hadden de keuze om de afbeeldingen van de woorden in het object in de database op te slaan. Maar dit zou de werking van de app complexer maken dan nodig. Over het algemeen is het lastig om afbeeldingen op te slaan met NoSQL, omdat JSON en BSON geen afbeeldingen kunnen vasthouden. Een oplossing zou een url zijn die we opslaan in het object en die gebruiken als `src` van de image. Maar we hebben gekozen om de afbeeldingen op te slaan op Cloudinary. Dit beperkt de ruimte die de app zou innemen bij de hosting ruimte en zorgt ervoor dat de bundle van de app klein blijft.

De URL naar de cloudinary API endpoint hebben we opgeslagen in het `dotenv` bestand en gebruiken we als baseURL van de images. De naam van de afbeelding is precies hetzelfde als het woord (inclusief lidwoord en spatie), waardoor we simpelweg het woord kunnen gebruiken om de juist URL te vormen voor de image. Alle afbeeldingen zijn SVG's, om het bestand zo klein mogelijk te houden en scherp op iedere grootte.
```vue
<template>
  <section>
    <img
      :src="`${baseUrl}${word}.svg`"
      @click="speak(word, .7)"
    />
    ...
  </section>
</template>

<script>
  data() {
    return {
      baseUrl: process.env.CLOUDINARY_BASE_URL,
      ...
    },
    ...
  }
</script>
```

## Moduleren

### Mixins

Snel merkten we dat het een beetje onoverzichtelijk werd in de index.js.
We vonden een concept van Vue genaamd Mixins. Een Mixin is een module waarin je props en methods kan plaatsen die je vervolgens door heel je applicatie heen kan gebruiken.
We vonden het handig om een Speech Mixin, een Recognition Mixin en een Login Mixin te maken, zodat we een goed overzicht hadden van alle gelinkte functies.

```jsx
if (!Vue.recognition) {
  Vue.recognition = true
  Vue.mixin({
    data() {
      return {
        recognition: null,
        isRecording: false
      }
    },
    methods: {
      buildRecognition () {
        ...
      },
      onUserSpeechEnd() {
        ...
      },
      startSpeech() {
        ...
      },
      onResult(event) {
        ...
      }
    }
  })
}
```

Functies zoals buildRecogniton en startSpeech kunnen we nu gebruiken op elke pagina in de applicatie.

### Buttons

Eerst hadden we een RecordingButton Component. Met dit component kon je alleen een record-button toevoegen op je pagina.
Omdat het hierdoor niet veel gebruikt kon worden in de applicatie besloten we hiervan een globale button van te maken.

```jsx
<RecordButton 
      :isRecording="isRecording"
      :startSpeech="startSpeech" 
/>
```

In de record button geven wij twee functies mee, isRecording en startSpeech. Om hier een globale knop van te maken moeten er een aantal nieuwe properties bij komen. De eerste nieuwe property moet aangeven wat voor icoon de knop bevat. De tweede property moet aangeven wat voor click-event er op de knop moet gelinkt worden. De derde property moet aangeven of de knop ingedrukt kan worden of niet (disabled state) en als laatste moeten we nog een class doorgeven om een animatie te starten.

```jsx
<GlobalButton
        :clickEvent="setClickEvent"
        :buttonIcon="setButtonIcon()"
        :class="isRecording ? 'listen' : ''"
        :disabled="isRecording"
/>
```

Om het icoon neer te zetten van de button hebben we een functie geschreven. Het probleem met deze functie is dat de if else statement steeds langer en onoverzichtelijker werd. Het leek ons daarom verstandig om dit wat duidelijker neer te zetten.

```jsx
if (!this.word.correct && !this.isRecording) {
    this.buttonIcon = '/icons/Microphone.svg'
} else if (!this.word.correct && this.isRecording) {
    this.buttonIcon = '/icons/Listen.svg'
} else {
    this.buttonIcon = '/icons/Next.svg'
}
```

Het leek ons handig om een array aan te maken met alle iconen. Achter elk icoon zetten we een functie die true of false kan zijn. De value die niet false is, returnen we naar de button.

```jsx
setButtonIcon() {
      const icons = {
        '/icons/Ear.svg': this.isRecording,
        '/icons/Next.svg': this.targetPhrase.tries === 1 && this.targetPhrase.correctAnswer || this.targetPhrase.correct || this.targetPhrase.tries === 2,
        '/icons/Microphone.svg': this.targetPhrase.word && !this.targetPhrase.correct,
        '/icons/Check.svg': this.targetPhrase.correctAnswer
      }
      
      for(const [key, value] of Object.entries(icons)) {
        if (value !== false && value && value !== undefined) return key;
      }
    },
```

### Exercises

Eerst hadden we bedacht om twee modellen te creëren, één voor de spraakopdrachten en één voor de visuele opdracht. Na deze modellen te hebben vergeleken kwamen we tot de conclusie dat dit makkelijk één model kan worden. We zorgden ervoor dat er in het parent-level een level property kwam, waarmee we kunnen aangeven welk niveau de oefening is.

```jsx
import mongoose from 'mongoose'

const exerciseSchema = new mongoose.Schema({
  phrases: [{
    correct: Boolean,
    tries: Number,
    correctAnswer: String, // NEW
    word: String,
    images: Array, // NEW
    question: String // NEW
  }],
}, { collection: 'exercises' })

const Exercise = mongoose.model('exerciseModel', exerciseSchema)

export default Exercise
```

Zoals je hierboven kunt zien hebben we drie nieuwe properties toegevoegd. CorrectAnswer, Images en Question. Dit zijn unieke properties die alleen van toepassing zijn op de visuele opdracht. Als deze missen, kunnen we er vanuit gaan dat het een spraakopdracht is.

## Auth
De applicatie werkt met authenticatie. Kinderen krijgen een geheim woord van de lerares waarmee ze kunnen inloggen. Als de gebruiker is ingelogd worden ze doorgestuurd naar de indexpagina waar ze de oefeningen kunnen doen. Eenmaal ingelogd moeten ze ook niet meer op de inlogpagina terecht kunnen komen. Andersom mogen ze de app dus ook niet in als ze niet zijn ingelogd.

Deze functionaliteit hebben we toegevoegd door middel van Nuxt-auth, een plugin van Nuxt die redirection en authenticatie mogelijk maakt. De plugin heeft een method genaamd `loginWith()`. Deze method gebruikt een strategie die je zelf kunt configureren met Nuxt. In ons geval gebruiken we een local strategie. Dit houd in dat we met een 'lokale' node-server de authenticatie afhandelen. Eerder kon je al zien hoe dit afgehandelt werd door een zelfgemaakte API endpoint. De data die we ophalen is het gesproken woord van de gebruiker. In de login Mixin halen we deze op en sturen die mee naar de API eindpoint '/auth'. Die kijkt vervolgens in de database en krijgt een 401 error als de gebruiker niet bekend is, of het gebruikers object als die wel bekend is.
```js
try {
  // Use local login strategy for auth
  const { data: user } = await this.$auth.loginWith('local', {
    data: {
      secret: speechResult
    }
  })
  this.$auth.setUser(user)
  this.speak(`Welkom, ${user.name.firstname}`)
} catch (err) {
    this.speak(`Helaas herken ik: ${speechResult}, niet`)
    document.body.style.background = 'var(--cl-orange-100)'
}
```

Met NuxtServerInit en de nuxt store kunnen we bijhouden of er is ingelogd en door wie. Op deze manier kunnen we de state van de gebruiker door de hele app gebruiken.
```js
export const getters = {
  isAuthenticated(state) {
    return state.auth.loggedIn
  },
  
  loggedInUser(state) {
    return state.auth.user
  }
}

export const actions = {
  async nuxtServerInit({ commit }, { req }) {
    if (req.session.user) {
      this.$auth.setUser(req.session.user)
    }
  }
}
```

Nuxt-auth registreert de authenticatie afhandeling als een middleware via de configuratie. Bij de inlogpagina willen we echter een andere middleware gebruiken. Deze pagina registreren we daarom als een 'guest'. Via deze custom middleware halen we de state van het auth object op. Als de gebruiker daar is ingelogd mogen we de gebruiken doorsturen naar de homepagina met oefeningen.
```js
export default function ({ store, redirect }) {
  if (store.state.auth.loggedIn) {
    return redirect('/')
  }
}
```