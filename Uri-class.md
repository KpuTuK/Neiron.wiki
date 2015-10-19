# Класс-обработчик URI
## Методы
* [Uri::__construct($uri)](https://github.com/KpuTuK/Neiron/wiki/Uri-class#void-uri__construct-string-uri)
* [Uri::getScheme()](https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetscheme)
* [Uri::getAuthority()](https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetauthority)
* [Uri::getUserInfo()] (https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetuserinfo)
* Uri::getHost()
* Uri::getPort()
* Uri::getPath()
* Uri::getQuery()
* Uri::getFragment()
* Uri::withScheme($scheme)
* Uri::withUserInfo($user, $password = null)
* Uri::withHost($host)
* Uri::withPort($port)
* Uri::withPath($path)
* Uri::withQuery($query)
* Uri::withFragment($fragment)
* Uri::__toString()

### _(void)_ Uri::__construct( _(string)_ $uri)
Создает новый экземпляр класса с указанным uri 

**Параметры:**
* **$uri** Строка uri

**Пример:**
```php
$uri = new Uri('https://username:password@hostname.com:80/path?arg=value#anchor');
```

### _(string)_ Uri::getScheme()
Возвращает схему запроса

**Пример:**
```php
$uri->getScheme();
// Вернет: https://
```

### _(string)_ Uri::getAuthority()
Формирует и возвращает данные авторизации

**Пример:**
```php
$uri->getAuthority();
// Вернет: username:password@hostname.com
```

### _(string)_ Uri::getUserInfo()
Возвращает пароль и логин авторизации

**Пример:**
```php
$uri->getUserInfo();
// Вернет: username:password
```

### _(string)_ Uri::getHost()
Возвращает хост

**Пример:**
```php
$uri->getHost();
// Вернет: hostname.com
```

### _(string)_ Uri::getPort()
Возвращает порт

**Пример:**
```php
$uri->getPort();
// Вернет: 80
```

### _(string)_ Uri::getQuery()
Возвращает данные запроса (после "?")

**Пример:**
```php
$uri->getQuery();
// Вернет: arg=value
```

### _(string)_ Uri::getFragment()
Возвращает фрагмент запроса (после "#")

**Пример:**
```php
$uri->getFragment();
// Вернет: anchor
```