## Componenten in Vue

Het aanmaken van componenten in Vue is vrij makkelijk. Lees hieronder de stappen:

1. Maak in de `src` map een nieuwe map aan genaamd `components`.
2. Maak in deze `components` map een bestand aan hoe je het component wilt noemen, bijv. `Grafiek.vue`.
3. Let op dat je de HTML die je schrijft altijd binnen de `<template></template>` tags schrijft.
4. Om vervolgens het component op te halen in bijvoorbeeld de homepagina in de views map gebruik je import. Bekijk de code hieronder:

```VUE
<script>
import TrashGraph from '../components/TrashGraph.vue'
import ChartContinents from '../components/ChartContinents.vue'
import ChartRiverOcean from '../components/ChartRiverOcean.vue'
import HeaderDashboard from '../components/HeaderDashboard.vue'
import TrashRemovedTotal from '../components/TrashRemovedTotal.vue'
import TrashRemoved30Days from '../components/TrashRemoved30Days.vue'
import InfoText from '../components//InfoText.vue'

// Je moet de componenten die je wilt gebruiken hieronder in de export default zetten:
export default {
  components: {
    TrashGraph,
    ChartContinents,
    ChartRiverOcean,
    HeaderDashboard,
    TrashRemovedTotal,
    TrashRemoved30Days,
    InfoText
  },
}
</script>
```

5. Let op dat je de componenten die je wilt gebruiken in de export default zet.
6. Vervolgens kan je de componenten weergeven op de volgende manier:

```VUE
<template>
  <TrashRemovedTotal />
  <TrashRemoved30Days />
  <InfoText />
</template>
```

## ChartJS

In het project maak ik in drie componenten gebruik van een grafiek die gemaakt is met ChartJS. In deze grafieken wil ik ook dynamische data zetten uit de totals API van de Ocean Cleanup.

## CosmicJS

## Environmental variables met VITEJS

Vite is een bouwtool voor het ontwikkelen van webtoepassingen. Het kan worden gebruikt als ontwikkelingsserver en biedt een native ondersteuning voor Vue 3. 

Ik was een beetje in de war over hoe ik nu dotenv variabelen kon ophalen in mijn project. Ik dacht dat dit gedaan werd met Vue, maar hier wordt dus VITE voor gebruikt. Nadat ik deze bron van VITE had gevonden over hoe ik dat moest aanpakken was het gelukt om een dotenv bestand op te halen: [ViteJS guide](https://vitejs.dev/guide/env-and-mode.html).

Ik zal het hieronder kort uitleggen:

1. Maak in de root van het project een `.env` bestand aan.
2. Maak in je `.env` bestand een nieuw variabel aan die begint met `VITE_`. Dus bijvoorbeeld zoals hieronder:

```
VITE_COSMIC_KEY="example_key"
```
3. Ga nu naar het component waarin je deze key wil ophalen.
4. Haal het op met `import.meta.env.VITE_COSMIC_KEY`. Zet dit eventueel in een variabel:

```JS
const key = import.meta.env.VITE_COSMIC_KEY
```


## <style scoped>

## <script setup>

`<script setup>` kan in vue makkelijk gebruikt worden in componenten omdat het de code makkelijk te begrijpen maakt. Chatgpt ga mij een heel duidelijk voorbeeld van het verschil tussen `<script>` en `<script setup>`. In script moet je de bijvoorbeeld de functies data en methods definieren zoals hieronder te zien is:

```VUE
<script>
export default {
  data() {
    return {
      message: 'Hello, Vue!'
    };
  },
  methods: {
    showMessage() {
      alert(this.message);
    }
  }
};
</script>
```

Dit is met `<script setup>` niet nodig. Hierin kun je variabelen direct definieren zonder `data` en `methods` te vermelden. Ook is het schrijven van `this` niet nodig. Ook props worden automatisch herkend. Bekijk het voorbeeld hieronder:

```VUE
<script setup>
  let message = 'Hello, Vue!';

  function showMessage() {
    alert(message);
  }
</script>
```

Hierdoor is het gebruik van `<script setup>` makkelijker te begrijpen en leesbaarder.


### Bronnen:

* Vue Mastery beginner course:
[Vue Mastery](https://www.vuemastery.com/learning-path/beginner)
<img src="https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/ff083a8b-781d-4ef4-a4eb-ac7921a4f129" width="600" alt="Vue course completion">

* Environmental variables in VITE
[ViteJS guide](https://vitejs.dev/guide/env-and-mode.html)
