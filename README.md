# Veiling-app demo

Een klikbare demo van een veiling-app, gemaakt door Stufio: `index.html` met de foto's in de map `fotos`.

Een bezoeker kan naam en kleur zelf aanpassen: op een pc links naast de telefoon, op een telefoon onder Account. Het adres past zich dan aan, zodat de link hetzelfde laat zien. Je kunt het ook zelf in het adres zetten:

- `?derksen` is een korte link voor een bedrijf uit de lijst `BEDRIJVEN` in `index.html`; een woord dat daar niet in staat wordt zelf de naam
- `?bedrijf=Naam` zet de naam van het bedrijf in de app
- `&kleur=0d6b58` zet de huiskleur (zes tekens, zonder #)
- `&plaats=Plaatsnaam` zet één ophaalplaats voor alle kavels

De namen en kavels zijn verzonnen. De foto's komen van Wikimedia Commons; de makers en licenties staan onderaan de lijst in de app en bij het fotoblok in `index.html`.

## Een bedrijf toevoegen

Zet één regel in de lijst `BEDRIJVEN` in `index.html`:

```js
nieuwhuis: { naam: 'Veilinghuis Nieuw', soort: 'kunst', kleur: '#1d4ed8' },
```

- het woord vooraan wordt de korte link: `.../veiling-demo/?nieuwhuis`
- `soort` is `kunst` (kunst en antiek) of `machines` (machines en bedrijfsinventaris) en bepaalt welke veilingen en kavels te zien zijn
- `kleur` mag weg
- een eigen icoon zet je onder hetzelfde woord in `LOGO`; gebruik het alleen als voorbeeld in de link voor dat bedrijf zelf

Zonder regel in de lijst werkt het ook: `?bedrijf=Naam&kleur=1d4ed8&kavels=machines`.
