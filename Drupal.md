# CMS
### Wat is een CMS?
Een CMS, of Content Management Systeem, is software die er voor zorgt dat gebruikers een website eenvoudig kunnen maken en beheren zonder dat de gebruiker technische kennis hoeft te hebben. Enkele voorbeelden van bekende Content Management Systemen zijn: Drupal, WordPress en Joomla. Ik koos voor Drupal voor deze opdracht.
### Wat is Drupal?
Drupal is een gratis, open-source CMS om websites eenvoudig te maken en beheren. Het is erg flexibel en schaalbaar waardoor gebruikers er websites kunnen mee maken van persoonlijke blogs tot grootschalige/professionele websites.
### Uitleg keuze
Ik koos voornamelijk voor Drupal omdat het door een Belg is gecreëerd.
### Belangrijkste concepten
* PHP: Drupal is geschreven in de PHP programmeertaal
* Editors: Drupal ondersteund verschillende editors: CKeditor, EpicEditor, FCKeditor, jWYSIWYG, markItUp, NicEdit, TinyMCE, Whizzywig, WYMeditor
* Website-builder: Drupal is een gratis , open-source platform om websites te bouwen zonder programmeer skills.
* Bekende websites die gebruik maken van Drupal: The City of London, Australian Government, Tesla, Pinterest 
# Opstart-instructies
### Step-By-Step 
1. Maak een mysqldatabase image aan met het commando:\
 `docker run -d --name mysqldatabase -e MYSQL_ROOT_PASSWORD=root mysql:latest`
2. Maak en run een container van deze image, en link het met mysqldatabase met volgend commando:\
 `docker run -d --name drupal-container -p 8080:80 --link mysqldatabase -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=root drupal:latest`
3. Surf naar http://localhost:8080 en vul de forms in
4. Onder 'Set up database' -> 'Advanced options' moet je de hostnaam aanpassen naar de naam van je DB container

### Hulpbronnen

# Mijn CV-pagina
### Step-By-Step
1. Surf naar http://localhost:8080/
2. Click op 'Edit' knop rechtsboven in de pagina
3. Ga naar 'Content' en duw op 'Add Content'
4. Kies voor 'Basic page' 
5. Vul de form in naar je voorkeur
6. Duw op 'Save Changes'
### Screenshots verschillende stappen
![drupalguide1](https://github.com/TizianLange/IT-Landscape/assets/161643724/8a80bb25-7be3-4468-93ee-3af1299864e6)
![drupalguide2](https://github.com/TizianLange/IT-Landscape/assets/161643724/71c8e2d1-019d-4b32-b8ce-88dfcf627360)
![drupalguide3](https://github.com/TizianLange/IT-Landscape/assets/161643724/f7a2f7a2-db6b-466e-9540-ddd2a2d39f77)


### Screenshot eindresultaat
![drupalguide4](https://github.com/TizianLange/IT-Landscape/assets/161643724/67f1e29d-526d-41f4-9766-8bf4bffcea92)
