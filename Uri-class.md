# Класс-обработчик URI
## Методы
* [Uri::__construct($uri)](https://github.com/KpuTuK/Neiron/wiki/Uri-class#void-uri__construct-string-uri) - Создает новый экземпляр класса с указанным uri 
* [Uri::getScheme()](https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetscheme) - Возвращает схему запроса
* [Uri::getAuthority()](https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetauthority) - Формирует и возвращает данные авторизации
* [Uri::getUserInfo()] (https://github.com/KpuTuK/Neiron/wiki/Uri-class#string-urigetuserinfo) - Возвращает пароль и логин авторизации
* [Uri::getHost()](https://github.com/KpuTuK/Neiron/wiki/Uri-Class#string-urigethost) - Возвращает хост
* [Uri::getPort()](https://github.com/KpuTuK/Neiron/wiki/Uri-Class#string-urigetport) - Возвращает порт
* [Uri::getPath()](https://github.com/KpuTuK/Neiron/wiki/Uri-Class#string-urigetpath) - Возвращает путь
* [Uri::getQuery()](https://github.com/KpuTuK/Neiron/wiki/Uri-Class#string-urigetquery) - Возвращает данные запроса (после "?")
* [Uri::getFragment()](https://github.com/KpuTuK/Neiron/wiki/Uri-Class#string-urigetfragment) - Возвращает фрагмент запроса (после "#")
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

### _(object)_ Uri::withScheme( _(string)_ $scheme)
Записывает схему

**Параметры:**
* **$scheme** 

**Пример:**
```php
$uri->withScheme('http://');
echo $uri->getSheme() . $uri->getHost();
// Вернет: http://hostname.com
```