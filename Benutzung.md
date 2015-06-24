```php
<?php

require_once 'vendor/autoload.php';

$client = new \Youthweb\Api\Client();

$account = $client->getResource('stats');

var_dump($account->show('account'));
```