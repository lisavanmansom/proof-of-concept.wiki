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

### Mobile first

Daarna ben ik gestart met het design realiseren. Ik ben gestart met mobile first, op dinsdag was ik verder gegaan met responsive design

<img width="267" alt="Scherm­afbeelding 2024-06-10 om 17 22 58" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/61c2fee4-ec9a-402d-b811-af0e34b3ec33">
<img width="267" alt="Scherm­afbeelding 2024-06-10 om 17 23 16" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/9091f583-4f0c-43a2-8a08-9a852e792d8f">

## Testen
### HTML validator

Daarna had ik een html validator test gedaan, ik had iets van 10 errors, ik heb die errors opgelost en nu heb ik nog 1 warning.

<img width="750" alt="Scherm­afbeelding 2024-06-10 om 16 56 35" src="https://github.com/lisavanmansom/proof-of-concept/assets/144007419/347a5f63-c956-4fb9-adc9-f2907670eea3">

# Dinsdag 11 juni
# Woensdag 12 juni
# Donderdag 13 juni
# Vrijdag 14 juni