# Maandag 10 juni
## Bouwen
### GA data aanroepen

Op maandag zijn we begonnen met data aanroepen die op de GA API staat. Momenteel is dit de route (dummy route), later ga ik deze route aanpassen zodat ik de data oproep die ik nodig heb. 

```
app.get('/', async function (request, response) {
  const [apiResponse] = await analyticsDataClient.runReport({
    property: `properties/${propertyId}`,
    dateRanges: [
      {
        startDate: '2024-06-08',
        endDate: 'today',
      },
    ],
    dimensions: [
      {
        name: 'city',
      },
    ],
    metrics: [
      {
        name: 'activeUsers',
      },
    ],
  });
  response.render('index', {apiResponse: apiResponse})
})
```
### Responsive images

Om layout-shifts te verkomen heb ik via sizes toegevoegd, daarnaast heb ik ook 2 andere formats toegevoegd, dit heb ik gedaan omdat het de performance verbeterd.

```
<picture class="orb-1">

<source srcset="https://cdn.prod.website-files.com/618ce432112db910368c7f42/656ef5e00be1d5284aa75b76_fresk_Orb_grain_01?format=avif 500w" type="images/avif" sizes="(max-width: 1439px) 56vw, 40vw">

<source srcset="https://cdn.prod.website-files.com/618ce432112db910368c7f42/656ef5e00be1d5284aa75b76_fresk_Orb_grain_01?format=webp 500w" type="images/webp" sizes="(max-width: 1439px) 56vw, 40vw">

<img src="https://cdn.prod.website-files.com/618ce432112db910368c7f42/656ef5e00be1d5284aa75b76_fresk_Orb_grain_01.png" 
width="250" height="250"  alt="" loading="lazy">

</picture>
```

### Mobile first

Daarna ben ik gestart met het design realiseren. Ik ben gestart met mobile first, op dinsdag was ik verder gegaan met responsive design. Omdat ik nog routes moet maken heb ik op dit moment de grid-layout, later als ik routes ga maken komt wel data in de blokken (LinkedIn, google, hotjar). Dan wordt de data getoond als een soort predashboard en dan kan je door klikken als je naar de dashboard wilt met de officiële data.

<img width="267" alt="Scherm­afbeelding 2024-06-10 om 17 22 58" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/61c2fee4-ec9a-402d-b811-af0e34b3ec33">
<img width="267" alt="Scherm­afbeelding 2024-06-10 om 17 23 16" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/9091f583-4f0c-43a2-8a08-9a852e792d8f">

## Testen
### HTML validator

Daarna had ik een html validator test gedaan, ik had iets van 10 errors, ik heb die errors opgelost en nu heb ik nog 1 warning.

<img width="750" alt="Scherm­afbeelding 2024-06-10 om 16 56 35" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/347a5f63-c956-4fb9-adc9-f2907670eea3">

# Dinsdag 11 juni
## Bouwen
### Responsive design

Op dinsdag ben ik verder gegaan met responsive design op de preface page. Doordat ik gebruik maak van afbeeldingen in de achtergrond heb ik meerdere mediaqueries gebruikt.

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 04 26" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/b356041a-742f-40d4-9f84-7a59a0986931">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 04 53" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/d4dfcced-ed4f-4cb6-92f6-1b62c2161222">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 05 16" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/b08505ea-afad-4d95-bb96-f242cf00f2b1">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 05 37" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/12285c84-6ede-451c-9d13-72d54baf039a">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 05 58" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/9a1829d9-ccbc-4fc7-8a23-ebfc5154ecd4">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 06 15" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/a28bd603-1430-4c06-9e5b-3923a4e06680">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 06 34" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/a6b83c34-2ad3-4cee-b208-2c7bddd8135a">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 12 06 59" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/7645a3dd-e500-4d73-b186-6105dc6e82bc">

### Routes

Ik heb in de server.js file nieuwe routes toegevoegd. In het index file wordt geen data aan mee gegeven, bij de dashboard wel, hier ga ik nader nog aanpassingen aanmaken zodat ik op de dashboardpage dynamische data kan tonen.

```
app.get('/', function (request, response) {
  response.render('index');
});

// Route for the dashboard page
app.get('/dashboard', function (request, response) {
  response.render('dashboard');
});
```

### Login page design

De 2e pagina die ik heb gemaakt is de login pagina, dit is een pagina zonder data dus hiervoor hoefde ik in de server alleen een route aan te maken. Voor deze pagina had ik inspiratie gedaan op verschillende sites, vanuit daar heb ik mijn design gebaseerd. Ik had al als idee om een gradient als background te doen, om het verder te matchen met de preface page heb ik hier ook het glass-effect toegevoegd.

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 14 25 19" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/6c26cf73-d169-447c-a141-faef0b00d3b6">

### Login page responsive design

Daarna heb ik het met een mediaquery responsive gemaakt.

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 14 25 19" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/6c26cf73-d169-447c-a141-faef0b00d3b6">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 14 25 39" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/0f225ea7-dc60-4862-9e20-ceb948f6278a">

<img height="300" alt="Scherm­afbeelding 2024-06-11 om 14 25 57" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/1bf02b25-f583-4794-8e89-9245647fe3ad">

# Woensdag 12 juni
## Ontwerpen
### Schets

Op woensdag was ik begonnen met het maken van een ontwerp voor de officiële data page. Op deze pagina komen grafieken te staan die de data weergeeft, ik laat dit in het ontwerp nog een beetje open zodat ik verschillende mogelijkheden kan uittesten tijdens het bouwen.

<img width="750" alt="Scherm­afbeelding 2024-06-12 om 11 11 13" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/f3b53bc8-85e0-436b-8d1a-fb179309dc2f">

## Bouwen
### Line chart

Omdat de opdrachtgever een data overzicht wilt heb ik besloten om van grafieken gebruik te maken. In de onderstaande grafiek laat ik de 'firstSessionDate' en 'continent' zien, beide hebben als metric de 'ActiveUser', door deze grafieken kunnen ze de toename van sessies zien. Om dit te realiseren maak ik gebruik van Chart.js als plugin.
 
<img height="400" alt="Scherm­afbeelding 2024-06-12 om 16 31 25" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/0b8b4310-2020-41be-8ca1-167332820d50">

<img height="400" alt="Scherm­afbeelding 2024-06-12 om 19 25 52" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/29ca1116-dfb7-4512-b6bc-69a4c2e4b355">

#### Server code

Om deze data aan te roepen in heb ik een route gemaakt in de server. Ik maak gebruik van dimensions en metrics, door het combineren van deze 2 core reporting queries kan je grafieken maken.

```
app.get('/dashboard', async function (request, response) {
  const [apiProgress] = await analyticsDataClient.runReport({
    property: `properties/${propertyId}`,
    dateRanges: [
      {
        startDate: '2023-06-01',
        endDate: 'today',
      },
    ],
    dimensions: [
      {
        name: 'firstSessionDate',
      },
    ],
    metrics: [
      {
        name: 'activeUsers',
      },
    ],
  });
  response.render('dashboard', {data: apiProgress})
})
```

#### JS code

Na het aanroepen van de data in de server heb ik in een ejs file een canvas gebruikt, daaronder staan de scripts. Ik heb een aantal comments in de code nog staan zodat ik later nog aanpassingen kan maken, de comments hebben vooral te maken op het styling gebied van de grafiek.

```
<div>
        <canvas id="progressChart" width="200" height="400" ></canvas>
    </div>
    
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script>
        const ctx = document.getElementById('progressChart').getContext('2d');
    
        // Sort data rows by metric value in ascending order
        const sortedData = <%- JSON.stringify(data.rows.sort((a, b) => a.metricValues[0].value - b.metricValues[0].value)) %>;
    
        new Chart(ctx, {
            type: 'line', 
            data: {
                labels: sortedData.map(row => row.dimensionValues[0].value),
                datasets: [{
                    label: 'dimension firstSessionDate',
                    data: sortedData.map(row => row.metricValues[0].value),
                    borderWidth: 2, // Adjust border width
                    fill: false, // Ensure the line is not filled
                    borderColor: '#B9FFB7', // Customize the line color
                    backgroundColor: 'black', // Customize the fill color
                    tension: 0.5 // Customize the line tension (curviness)
                }]
            },
            options: {
            responsive: true,
            maintainAspectRatio: false, // Allow the chart to resize according to the canvas size
            scales: {
                x: {
                    grid: {
                        display: false // Remove grid lines on the x-axis
                    }
                },
                y: {
                    beginAtZero: true,
                    grid: {
                        display: false // Remove grid lines on the y-axis
                    }
                }
            },
            plugins: {
                legend: {
                    labels: {
                        font: {
                            size: 14 // Change the font size of the legend
                        }
                    }
                }
            },
            elements: {
                point: {
                    radius: 5, // Customize the point size
                    backgroundColor: '#B9FFB7' // Customize the point color
                }
            }
        }
    });
</script>
```

#### Landen en steden data

Daarna heb ik een van de landen en steden data ingeladen, dit wordt geen grafiek, momenteel gebruik ik daar een 'p' voor als element maar aangezien het een lijst is ga ik het nader aanpassen.

```
<article>
    <% country.rows.slice(0, 30).forEach(function(row) { %>
        <p><%= row.dimensionValues[0].value %>: <%= row.metricValues[0].value %></p>
    <% }) %>
    </article>

    <article>
        <% city.rows.slice(0, 30).forEach(function(row) { %>
            <p><%= row.dimensionValues[0].value %>: <%= row.metricValues[0].value %></p>
        <% }) %>
    </article>
```

# Donderdag 13 juni
# Vrijdag 14 juni