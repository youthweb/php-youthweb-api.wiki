Resources werden mithilfe des Clients geladen.

**Beispiel**

```php
<?php

$account = $client->getResource('stats');

var_dump($account->show('account'));
```

Diese Resourcen stehen zur Verfügung:

* account