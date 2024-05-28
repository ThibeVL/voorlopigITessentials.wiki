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
Download docker via de officiele website. [Link](https://hub.docker.com/_/drupal/) die hierbij kan helpen.

Eerst en vooral maak je een nieuwe folder aan, hierin steek je een file genaamd docker-compose.yml
In deze file steek je: 

```yml
# Drupal with PostgreSQL
#
# Access via "http://localhost:8080"
#   (or "http://$(docker-machine ip):8080" if using docker-machine)
#
# During initial Drupal setup,
# Database type: PostgreSQL
# Database name: postgres
# Database username: postgres
# Database password: example
# ADVANCED OPTIONS; Database host: postgres

version: "3.1"

services:
  drupal:
    image: drupal:10-apache
    ports:
      - 8080:80
    volumes:
      - /var/www/html/modules
      - /var/www/html/profiles
      - /var/www/html/themes
      # this takes advantage of the feature in Docker that a new anonymous
      # volume (which is what we're creating here) will be initialized with the
      # existing content of the image at the same location
      - /var/www/html/sites
    restart: always

  postgres:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    restart: always

```

Vervolgens doe je in het zelfde bestand docker-compose up -d

Dan moet je browsen naar de localhost:8080, je kan zelf aangeven in welke host je dit wilt in de docker-compose.
Dan krijg je een setup pagina waar je alles goed moet invullen, voor de databank is het die data in de commentaar in de docker-compose.yml


Nu kan je aan de slag als je dit ziet:
![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/9450a905-5f44-4a86-8aff-ded28de3d696)

Bij inhoud kan je een pagina toevoegen, als je kiest voor eenvoudige pagina, en daar je cv uploaden. Bijvoorbeeld:

![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/3b9a2c8f-e086-448d-845f-757330e6cb5e)

![image](https://github.com/ThibeVL/voorlopigITessentials/assets/114235459/d7741374-791f-4b46-b280-b4affb12d23d)

Er zijn natuurlijk veel meer mogelijkheden en je kan bijvoorbeeld de cv laten redirecten via de navigatiebar of een custom path aanmaken voor je CV.


