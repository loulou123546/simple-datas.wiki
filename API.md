# L'API

### utilisation

Créer une DataBase : `Datas::new_DB($password, $database)`  
Supprimer une DB : `Datas::delete_DB($password, $database)`  

Modifier toute la DB : `Datas::set_ALL($password, $database, $value, $isJSON = false)`  
Récupérer toute la DB : `Datas::get_ALL($password, $database)`  