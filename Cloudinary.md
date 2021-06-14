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