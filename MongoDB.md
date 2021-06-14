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