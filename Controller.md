# Controller

La classe controller gére les tâches de logique avant le rendue de la page.

### Set

La méthode ' Set ' permet de passé des information à la page de rendue.
On peut y passé un tableau ou renseigner une valeur avec une clé.

```php
   $this->Set(['d'=> "a"]);
   $this->Set("a", "d");
```
- dans la page de rendue:
```php
   <?= $d ?>  == a
```

### set_Title
Modifie le titre de la page.
```php
   $this->set_Title("");
```

### set_Script
Charge les scripts dans le dossiers JS à la racine du site
```php
   $this->set_Scritp($script,$type,$action);
```
|Element|action|
|-------|------|
|$scritp |nom du script|
|$type   |header (ex: text/javascript)|
|$action |ajout d'action pour le conportement du script (default: defer)|

### Render

la méthode ' render ' permet de rendre le rendue finale de la page.

```php
   $this->Render();
```
