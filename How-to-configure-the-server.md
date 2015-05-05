There is nothing special to configure to get Xeta working on a server.

But, to get the Session working properly, you will need to configure 2 keys in your `php.ini`.
Thoses keys are used to define when the server must deleted the expired sessions in the database.
To see where your `php.ini` is located, just create a PHP file and put this code :
```php
<?php
phpinfo();
?>
```
It will tell you where the `php.ini` is located.
Now, the keys to configure and their values are :
```php
session.gc_probability = 1
session.gc_divisor = 1 //Or 10/100 if your site have a big trafic.
session.gc_maxlifetime = 1337
```
That's all what you need to do.