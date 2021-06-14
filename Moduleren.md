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

## Exercises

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

Zoals je hierboven kunt zien hebben we drie nieuwe properties toegevoegd. CorrectAnswer, Images en Question. Dit zijn unieke properties die alleen van toepassing zijn op de visuele opdracht. Als deze missen, kunnen we er vanuit gaan dat het een spraak opdracht is.