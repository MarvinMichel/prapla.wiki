De spraakherkenning wordt gedaan met de Web Speech API van Mozilla. Deze API gebruikt verschillende functions en variabele, die eventueel gebruikt kunnen worden door de hele app. Met het oog op verschillende pagina's met verschillende oefeningen die wel dezelfde modules gebruiken, hebben we ervoor gekozen om een Mixin daarvoor te maken.

Een mixin is een zelfgemaakte plugin die je door de hele Nuxt app heen kan aanroepen. In de mixin kunnen we verwijzen naar het component die de mixin aanroept met het `this` keyword. Hierdoor kunnen de variabele per component verschillen, zonder dat ze met elkaar botsen. Alle mixins staan in de plugins directory in de root.

We beginnen met het aanmaken van de mixin. Daarbij kijken we naar de beschikbare mixins en of er één is die dezelfde naam al in gebruik heeft. Zo weten we zeker dat bestaande mixins niet met elkaar in verwarring raken.
```js
import Vue from 'vue'

if (!Vue.recognition) {
  Vue.recognition = true
  Vue.mixin({
    // Hier komt de inhoud van de mixin
  })
}
```

De SpeechRecognition API gebruikt twee variabele: `recognition` en `isRecording`. De eerstgenoemde is een SpeechRecognition object en de laatste is een Boolean dat aangeeft of de app aan het luisteren is naar spraak-input van de gebruiker. De variabele `recognition` wordt in eerste instantie ingeladen met een waarde van `null`. Dit komt omdat Nuxt server-side gerenderd wordt en dus geen beschikking heeft tot het `window` object (en hierdoor ook niet tot de Web API's zoals SpeechRecognition). We geven later pas een invulling eraan, zodra de app is geladen.
```js
data() {
  return {
    recognition: null,
    isRecording: false
  }
},
```

Alle functies die worden gebruikt door de mixin stoppen we bij de property methods. Door de mixin heen kunnen we deze aanroepen vanuit het `this` keyword. De eerste method die we definiëren is `buildRecognition()`. Dit is de `init` functie en stelt de instellingen van de API in, zodat we deze in een component kunnen gebruiken.

Om te beginnen geven we zoals eerder beschreven een waarde aan `recognition`. Omdat de API nog niet zo goed ondersteund wordt checken we eerst of de normal versie beschikbaar is in de browser, anders gebruiken we de prefixed versie. Daarna geven we een aantal instellingen mee, zoals de taal, of er continu geluisterd moet worden, of interim resultaten er teruggegeven moeten worden en hoeveel alternatieven er gegeven worden. Vervolgens luisteren we naar een `result` event en een `speechend` event die onderdeel zijn van de SpeechRecognition object.
```js
buildRecognition () {
  const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition

  this.recognition = new SpeechRecognition()
  this.recognition.lang = 'nl-NL'
  this.recognition.continuous = false
  this.recognition.interimResults = false
  this.recognition.maxAlternatives = 1
    
  this.recognition.addEventListener('result', this.onResult)
  this.recognition.addEventListener('speechend', this.onUserSpeechEnd)
}
```

In het event `onResult` moet het resultaat van de user input gegeven worden. We zetten hierbij als eerst de API op stop, zodat het niet meer luistert naar nieuwe input. Dit koppelen we ook terug door `isRecording` op `false` te zetten. Vervolgens pakken we de transcriptie van de gesproken tekst uit de API en slaan die op in `speechResult`, zodat we straks een vergelijking kunnen maken.
```js
onResult(event) {
  this.recognition.stop()
  this.isRecording = false
  const speechResult = event.results[0][0].transcript.toLowerCase()
  
  ...
}
```
Als de API de juiste woorden herkent, geven we aan het woord object mee dat deze goed is uitgesproken door de gebruiker. Hierbij spelen we een positief geluid af op de achtergrond en veranderen we de kleur van de app naar groen. Met een seconde delay gebruiken we de SpeechSynthesis API om tekst uit te spreken en positieve feedback terug te geven aan het kind ter motivatie. Hierover lees je meer in [SpeechSynthesis API](). Om het geluid af te spelen maken we een Audio object aan die we straks afspelen.
```js
onResult(event) {
  ...
  
  if (speechResult === this.targetPhrase.word.toLowerCase()) {
    this.targetPhrase.correct = true
    this.audio = new Audio('/sounds/feedback_positive.mp3')
    document.body.classList.add('correct')
    setTimeout(() => this.giveFeedback(), 1000)
  }
}
```
Als de verkeerde woorden worden herkend, zal de app negatieve feedback geven aan de gebruiker. Dit doen we middels een scheet geluid en een oranje kleur voor de app. Het scheet geluid moet het kind meegeven dat het woord niet klopt, maar er niet teveel negatieve lading aan vast hangen. We houden ook het aantal pogingen in het woord object bij, zodat we na twee keer proberen het woord tijdelijk kunnen overslaan. Als het woord daarna nog een keer fout wordt gezegd, wordt het helemaal overgeslagen om het kind niet te demotiveren.
```js
onResult(event) {
  ...
  
  else {
    this.targetPhrase.tries++
    this.audio = new Audio('/sounds/feedback_fart.mp3')
    document.body.classList.add('incorrect')
    setTimeout(() => this.giveFeedback(speechResult), 1000)
          
    if(this.targetPhrase.tries === 2) {
      this.phrases.push(this.targetPhrase)
    } else if (this.targetPhrase.tries > 3) {
      this.targetPhrase.correct = true
    }
  }
}
```

Tot slot hebben we een method nodig om de Web Speech API mee aan te roepen. Dit is de `startSpeech` method. Hier zetten we `isRecording` op `true` en definiëren we het woord dat uitgesproken moet worden door het kind met `targetPhrase`. Vervolgens starten we de API en verwijderen we eventuele aanpassingen aan de feedback status van hiervoor.

Je vind de volledige code [hier](https://github.com/MarvinMichel/prapla/blob/a1b414d002813700d2a218d484d3a4919a0e2c7d/plugins/recognition.js)