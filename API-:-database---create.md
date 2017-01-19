# L'API : les bases de données

## Créer une base de données

```PHP
<?php
require("Datas.php");

Datas::new_DB($password, $database);
?>
```

- `$password` est de type `string`, et contient votre mot de passe.
- `$database` est de type `string`, et contient le nom de la database à créer

### exemple : 

```PHP
<?php
require("Datas.php");

Datas::new_DB("PASSWORD", "exemple");
?>
```
```JSON
{"INFO":{"VERSION":"1.0.0","LASTCHANGE":"01/01/2000"},"DATA":[]}
```

Comme vous le voyez, cela à créer un fichier `exemple.json` dans le dossier `data` avec un objet json par défaut : 
- Version : `1.0.0`
- Lastchange : `01/01/2017`
- Data : *vide*

Cet objet par défault est le minimum afin de garantir le bon fonctionnement de Datas. Ne modifier le fichier directement que si vous êtes sûr de vos modification.