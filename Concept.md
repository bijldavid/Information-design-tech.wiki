[← Terug naar wekelijkse progressie](Wekelijkse progressie)

## <mark><samp> Gekozen API </samp></mark>

Ik heb gekozen voor de NS API, specifiek de reisinformatie API. Hieruit kun je allerlei data halen zoals:
<ul>
<li>trein­nummer</li>
<li>vertrek­perron</li>
<li>treinstellengte</li>
</ul>

Maar voor mij interessant zijn vooral de geplande tijd <code>plannedDateTime</code> en de werkelijke aankomsttijd <code>actualDateTime</code>.

<br>
<br>

## <mark><samp> Concept uitleg & plan van aanpak </samp></mark>

Het plan is om uit de API de geplande vertrektijden te vergelijken met de daadwerkelijke aankomsttijden. Als de tijden overeenkomen, is er geen vertraging. Als er een verschil is, betekent dat dat er vertraging was.  

Ik focus op de trein die ik elke ochtend neem: Hoorn → Amsterdam Centraal (Enkhuizen → Heerlen). Hiermee beperk ik de scope van het project een beetje.  

Uiteindelijk kan ik dus de vertraging van een trein berekenen. Maar alleen dat stukje data op zich is natuurlijk niet zo interessant. Het wordt pas interessant wanneer ik bijvoorbeeld het percentage vertraagde treinen over een bepaalde periode kan tonen. Helaas kan ik die kant-en-klare data niet zomaar uit de API halen, ik moet die zelf gaan opbouwen.  

Ik moet dus een script schrijven dat elk uur een API-call maakt en de resultaten opslaat in een JSON-bestand. Zo creëer ik mijn eigen dataset waarmee ik de vertraging over de afgelopen periode kan visualiseren met D3.js.

<br>
<br>

## <mark><samp> Onderzoeksvraag </samp></mark>
Hoe betrouwbaar zijn geplande vertrek- en aankomsttijden?

<br>
<br>

## <mark><samp> Onderzoeksvraag </samp></mark>
D3 biedt veel mogelijkheden voor interessante visualisaties. Als ik alvast probeer voor te stellen wat voor resultaat er uit mijn onderzoeksvraag komt, dan zou dat bijvoorbeeld een percentage van het geheel kunnen zijn (bijv. hoeveel treinen waren op tijd). Maar de NS API geeft heel veel data, dus er is ook ruimte voor bijvoorbeeld:
<ul>
<li>Bar chart: om vertraging per dag of vertraging per uur te tonen.</li>
<li>Scatter plot: om verbanden te vinden tussen twee variabelen. Bv: vertrek­perron vs. minuten vertraging (kijken of een bepaald perron vaker vertraging heeft).</li>
<li>Heatmap + kaart: om piekmomenten van vertraging visueel te tonen.</li>
</ul>


