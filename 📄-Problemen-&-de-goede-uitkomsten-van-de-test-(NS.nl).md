## Lighthouse Audit
### Problemen
![Score-NS](https://user-images.githubusercontent.com/112861033/197477493-570a9f3c-0cc5-4a36-883e-0e23ae5c7c2c.jpg)

Na een test te hebben gedaan met Lighthouse op de website van de NS, kwam er een matige score uit van 85%. Volgens Lighthouse zijn er een aantal dingen waar de NS zich goed op kan gaan verbeteren. Het gaat als volgt:
1. **Attributes do not have valid values.**<br>
Dit zijn mogelijkheden om het gebruik van ARIA te verbeteren, wat de ervaring voor gebruikers van ondersteunende technologie, zoals een schermlezer, kan verbeteren. Een manier om dit probleem op te lossen met code:<br>
![code-button](https://user-images.githubusercontent.com/112861033/197489999-ef7f9da1-0a75-4c4c-af9b-f2ef2e0fecbb.jpg)


2. **Buttons do not have an accessible name.**<br>
Wanneer een knop geen toegankelijke naam heeft, kondigen schermlezers deze aan als "knop", waardoor deze onbruikbaar wordt voor gebruikers die afhankelijk zijn van schermlezers. Een manier om dit probleem op te lossen met code:<br>
![code-button](https://user-images.githubusercontent.com/112861033/197489999-ef7f9da1-0a75-4c4c-af9b-f2ef2e0fecbb.jpg)


3. **Heading elements are not in a sequentially-descending order.**<br>
Correct geordende koppen die geen niveaus overslaan, geven de semantische structuur van de pagina weer, waardoor het gemakkelijker is om te navigeren en te begrijpen, bij het gebruik van ondersteunende technologieën. Een manier om dit probleem op te lossen met code:<br>
![code-semantiek](https://user-images.githubusercontent.com/112861033/197490873-297f8174-534b-44c9-ad8b-fd3737c845ed.jpg)

### Goede uitkomsten
Bij de test kwamen ook een aantal goede uitkomsten, wat het wel gebruiksvriendelijk maakt voor mensen met een beperking. Hieronder staat de volledige lijst, maar ik zal er drie bespreken:

1. **Attributes match their roles.**<br>
Elke ARIA 'rol' ondersteunt een specifieke subset van 'aria-*' attributen. Als deze niet overeenkomen, worden de kenmerken 'aria-*' ongeldig.

2. **[aria-hidden="true"] is not present on the document.**<br>
Hulptechnologieën, zoals schermlezers, werken minder goed wanneer 'aria-hidden="true"' is ingesteld op het document in de body.

3. **[role]s have all required [aria-*] attributes.**<br>
Voor sommige ARIA-rollen zijn attributen vereist die de status van het element beschrijven voor schermlezers.

![goede-uitkomsten-test](https://user-images.githubusercontent.com/112861033/197491465-eebfd764-1c2d-4959-a8c1-7a1bbf051163.jpg)
