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


***


## ChartJS

In het project maak ik in drie componenten gebruik van een grafiek die gemaakt is met ChartJS. In deze grafieken wil ik ook dynamische data zetten uit de totals API van de Ocean Cleanup. Lees hieronder het stappenplan voor het weergeven van een grafiek, en ook hoe je de grafiek dynamische data kan laten weergeven:

### ChartJS grafiek zonder dynamische data

1. Om te beginnen is het belangrijk om de chartJS library te installeren: `npm install chart.js`.
2. Importeer de chart library binnen de `<script setup>` van je component: `import { Chart } from 'chart.js/auto';`
3. Maak binnen de `<template>` een canvas waarin de grafiek weergegeven gaat worden:

```VUE
<template>
    <canvas id="line-chart" width="400" height="200" />
</template>
```
4. Om de grafiek weer te geven heb je de `onMounted` functie nodig. Deze kan je importeren. Ook importeer ik alvast de `ref`, daar kom ik later op terug: `import { ref, onMounted } from 'vue';`
5. OnMounted wordt gebruikt om de code pas uit te voeren nadat je component is gemonteerd, geïnitaliseerd en gerenderd is in de DOM. Dit kan errors voorkomen.
6. Nu kan je in de onMounted functie de chartjs library aanroepen:

```JS
onMounted(async() => {
	const labels = [
			1, 2, 3, 4
		];

		let data = {
			labels: labels,
			datasets: [
				{
					label: 'Trash collected in kilogram',
					data: [ 5, 6, 7, 8
					],
					fill: true,
					borderColor: 'rgb(75, 192, 192)',
					tension: 0.1
				}
			]
		};

			const ctx = document.getElementById('line-chart').getContext('2d');
			new Chart(ctx, {
				type: 'line',
				data: data
			});
});
```

Wat we in de bovenstaande code zien gebeuren is dat we de data definiëren die we de `line` grafiek willen laten weergeven. Ook koppelen we hier het canvas aan de `new Chart`.

7. Als het goed is zie je nu de onderstaande grafiek verschijnen:

![image](https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/10620566-6c22-4128-acb4-7333c6f0bee4)

### ChartJS grafiek met dynamische data

1. Om de grafiek dynamische data mee te geven uit de totals API moeten we eerst de API data fetchen. Bekijk de onderstaande code:

```JS
const totalData = ref(null); // Start met een null-waarde om aan te geven dat er nog geen data is.

async function getData() {
  try {
    const res = await fetch("https://example/total");
    if (res.ok) {
      const tData = await res.json();
      totalData.value = tData;
    } else {
      // Als de API-aanroep niet succesvol is, behandel de fout hier.
      console.error("Fout bij het ophalen van gegevens. Statuscode: " + res.status);
    }
  } catch (error) {
    // Als er een andere fout optreedt, behandel deze hier.
    console.error("Er is een fout opgetreden: " + error.message);
  }
}
```

In de bovenstaande code zie je dat ik `ref()` gebruik. Dit is een reactiviteits referentie. Dit houdt in dat de weergave automatisch wordt bijgewerkt wanneer de gegevens wijzigen. Daarna zie je dat ik de `getData()` functie gebruik om de data van de api te fetchen. Wanneer dit correct gebeurt is geeft deze functie de opgehaalde data aan de variabele genaamd `totalData`. 

2. Als de data correct gefetcht is kunnen de de functie `getData()` aanroepen binnen de `onMounted` met `async` en `await`. Async geeft aan dat de taak enige tijd kan duren om te voltooien en await wacht netjes erop tot async is voltooid voordat die verder gaat. Bekijk de onderstaande code:

```JS
onMounted(async() => {
	await getData();
```
3. Daarna kan je de data weer gaan geven binnen in de grafiek door op een juiste wijze bepaalde info op te halen. Bekijk de onderstaande code en lees de comments om te zien hoe ik de data uit de API heb weten weer te geven in de grafiek:

```JS
	// de slice -4 pakt de laatste vier months
	const laatsteVierMaanden = totalData.value.totals.months.slice(-4);

	const labels = [
			laatsteVierMaanden[0].month,
			laatsteVierMaanden[1].month,
			laatsteVierMaanden[2].month,
			laatsteVierMaanden[3].month
		];

		let data = {
			labels: labels,
			datasets: [
				{
					label: 'Trash collected in kilogram',
					data: [ laatsteVierMaanden[0].debris_extracted,
						laatsteVierMaanden[1].debris_extracted,
						laatsteVierMaanden[2].debris_extracted,
						laatsteVierMaanden[3].debris_extracted
					],
					fill: true,
					borderColor: 'rgb(75, 192, 192)',
					tension: 0.1
				}
			]
		};

			const ctx = document.getElementById('line-chart').getContext('2d');
			new Chart(ctx, {
				type: 'line',
				data: data
			});
```

4. Mijn grafiek ziet er met de dynamische data als volgt uit:

![image](https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/56b24e70-5b0d-44a3-87d1-55c476129209)



***


## CosmicJS

Als CMS heb ik CosmicJS gekozen omdat ik had gelezen dat deze CMS goed samen gaat met Vue. Het is in Cosmic vrij makkelijk om data in te voegen en het daarna in je project op te halen. Je hebt namelijk meerdere manieren van hoe je data kan ophalen. Je kan kiezen uit `REST`, `Node.js` en `://curl`. Zelf vind ik het handig om de data op te halen met de REST URL.

Na het aanmaken van een nieuw project in cosmic kan je makkelijk velden toevoegen en er data inzetten. 

### Developer tools

Wat ik heel handig vind is de sidebar met developer tools, hierin kan je snel vinden hoe je data kan ophalen, en ook kan je kiezen hoe je het wilt ophalen. Bekijk hieronder waar je de developer tools kan vinden en hoe het eruit ziet:

<img src="https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/d1542de2-1ea9-49a6-95fd-f0a6012cf334" width="600" alt="CosmicJS">


<img src="https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/be0a9475-6561-4287-bc15-702434c3c052" width="600" alt="CosmicJS">


### Voordelen & Nadelen Cosmic

**Voordelen**
* De data is makkelijk op te halen in je project. Je kan dit zelfs op verschillende manieren doen.
* Het is makkelijk om data toe te voegen.

**Nadelen**
* Je kan geen geo coördinaties toevoegen zoals in bijvoorbeeld Hygraph wel kan.

***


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


***


## Dynamisch laden van data naar een pagina

In mijn map component staan verschillende punten waar je op kunt klikken:
![image](https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/ac34a051-d804-480e-ba32-6cf86995bebd)



Als je op een van de punten klikt, ga je naar de interceptor pagina, bekijk het volgende stuk code:

```JS
map.on('click', 'interceptor-circles', (e) => {
				const interceptorId = e.features[0].properties.id;
				const coordinates = e.features[0].geometry.coordinates;

				const slug = `/interceptor/${interceptorId}`;
				window.location.href = slug;
			});
```

In de bovenstaande code word er een functie uitgevoerd wanneer je op de interceptor-circles klikt. Elke cirkel heeft een eigen id en coördinatie. Door `window.location.href = slug` ga je naar de `/interceptor` pagina, en door de `/${interceptorId}` ga je specifiek naar de pagina met die specifieke interceptor. Het is hierbij belangrijk om de slug ook in de router map aan te geven:

```JS
 {
      path: '/interceptor/:id',
      name: 'interceptor',
      component: () => import('../views/Interceptor.vue')
    }
```

Hierboven zie je dat je het path verwacht dat daarachter een id nummer komt te staan: ` path: '/interceptor/:id',`.

***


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


***


### Bronnen:

* Vue Mastery beginner course:
[Vue Mastery](https://www.vuemastery.com/learning-path/beginner)
<img src="https://github.com/r20222/choices-choices-the-tech-stack/assets/101579892/ff083a8b-781d-4ef4-a4eb-ac7921a4f129" width="600" alt="Vue course completion">

* Environmental variables in VITE
[ViteJS guide](https://vitejs.dev/guide/env-and-mode.html)
