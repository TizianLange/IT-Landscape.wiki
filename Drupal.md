# Drupal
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
 'docker run -d --name mysqldatabase -e MYSQL_ROOT_PASSWORD=root mysql:latest' 
2. Maak en run een container van deze image, en link het met mysqldatabase met volgend commando:\
 'docker run -d --name drupal-container -p 8080:80 --link mysqldatabase -e MYSQL_USERNAME=root -e MYSQL_PASSWORD=root drupal:latest'
3. Surf naar http://localhost:8080
### Hulpbronnen

# Mijn CV-pagina
### Step-By-Step
### Screenshots verschillende stappen
### Screenshot eindresultaat
