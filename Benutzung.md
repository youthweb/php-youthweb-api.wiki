Client erstellen.

```php
<?php

require_once 'vendor/autoload.php';

$client = new \Youthweb\Api\Client();
```

Anschließend können Ressourcen und deren Daten geladen werden.

```php
$account = $client->getResource('stats');

var_dump($account->show('account'));
```