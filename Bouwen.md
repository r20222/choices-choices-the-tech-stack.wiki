## ChartJS

## CosmicJS

## Environmental variables in VITEJS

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





### Bronnen:

* Vue Mastery beginner course:
[Vue Mastery](https://www.vuemastery.com/learning-path/beginner)
<img src="https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/ff083a8b-781d-4ef4-a4eb-ac7921a4f129" width="600" alt="Vue course completion">

* Environmental variables in VITE
[ViteJS guide](https://vitejs.dev/guide/env-and-mode.html)
