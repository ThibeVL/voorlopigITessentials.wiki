# Inleiding tot Drupal
## Korte uitleg over Drupal:

Drupal is een krachtig en flexibel Content Management Systeem (CMS) dat wordt gebruikt om allerlei soorten websites te bouwen en beheren, van eenvoudige blogs tot complexe zakelijke sites en alles daartussenin. Het staat bekend om zijn modulariteit, wat betekent dat je functionaliteiten kunt toevoegen of verwijderen door modules te installeren of uit te schakelen.

## Waarom Drupal?

Ik heb gekozen voor Drupal omdat ik er al eerder mee heb gewerkt in een vorig semester voor content management systemen. Deze eerdere ervaring heeft me een goed inzicht gegeven in hoe krachtig en veelzijdig Drupal is. Bovendien biedt het de mogelijkheid om zowel eenvoudige als zeer complexe websites te maken, wat het een interessante keuze maakt om verder te verkennen en mee te werken.

# Belangrijkste concepten van Drupal:

## Modulariteit:

Drupal is gebouwd op een modulair systeem. Dit betekent dat de kern van Drupal relatief licht is, maar je kunt de functionaliteit uitbreiden door verschillende modules te installeren die specifieke functies bieden.
Content Types en Fields:

In Drupal kun je verschillende soorten inhoud (content types) definiëren, zoals artikelen, pagina's, blogs, etc. Elk content type kan verschillende velden (fields) hebben, zoals tekstvelden, afbeeldingsvelden, en datumvelden.
## Taxonomie:

Drupal biedt een krachtig systeem voor het organiseren en categoriseren van inhoud via taxonomieën. Dit kan helpen bij het creëren van gestructureerde en georganiseerde inhoud.
## Views:

Views is een module in Drupal waarmee je complexe queries kunt maken en de resultaten kunt weergeven in verschillende formaten, zoals lijsten, tabellen of grafieken. Dit maakt het mogelijk om op maat gemaakte inhoudslijsten te creëren zonder te hoeven programmeren.
## Themes:

Drupal maakt gebruik van theming om de look en feel van een website aan te passen. Je kunt bestaande thema's gebruiken of je eigen thema's ontwikkelen om de site aan te passen aan je specifieke wensen.

## Roles and Permissions:

Beheer van gebruikersrollen en permissies is zeer gedetailleerd in Drupal. Je kunt precies definiëren wat elke gebruiker of gebruikersrol wel of niet mag doen op de site.

## Multilingual:

Drupal ondersteunt meertalige sites zeer goed, wat het een uitstekende keuze maakt voor websites die inhoud in meerdere talen moeten aanbieden.
Achterliggende programmeertaal:

Drupal is voornamelijk geschreven in PHP. Voor de front-end gebruikt het HTML, CSS en JavaScript, terwijl de database vaak wordt beheerd met MySQL of MariaDB, hoewel andere databases zoals PostgreSQL ook worden ondersteund.

## Populaire websites die Drupal gebruiken:

* The Economist: Een internationale nieuwssite.
* NASA: De Amerikaanse ruimtevaartorganisatie gebruikt Drupal voor een aantal van haar websites.
* Tesla: De officiële website van Tesla Motors is gebouwd op Drupal.


# De opstart van het drupal project
### Setup
Eerst en vooral maak je een nieuwe folder aan, hierin steek je een file genaamd docker-compose.yml
In deze file steek je: 

```yml
version: '3'

services:
  drupal:
    image: drupal
    ports:
      - 8080:80
    volumes:
      - ./drupal:/var/www/html
    environment:
      - MYSQL_HOST=database
      - MYSQL_DATABASE=drupal
      - MYSQL_USER=drupal
      - MYSQL_PASSWORD=drupal

  database:
    image: mysql:5.7
    environment:
      - MYSQL_DATABASE=drupal
      - MYSQL_USER=drupal
      - MYSQL_PASSWORD=drupal
      - MYSQL_ROOT_PASSWORD=root
```

Vervolgens doe je in het zelfde bestand docker-compose up -d


