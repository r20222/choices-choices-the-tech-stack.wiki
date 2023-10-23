## ChartJS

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
