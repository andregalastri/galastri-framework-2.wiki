![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Authentication`

Localizado em `galastri/modules/Authentication.php`.

- O módulo **Authentication** implementa um sistema de autenticação por sessão e cookie com base em tags. Ideal para múltiplos contextos de autenticação em paralelo (ex: login de usuário comum, painel admin, etc).





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
private static ?string $currentAuthTag = null;
private static array $tagList = [];
```

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$currentAuthTag`** | `null` `string` | Tag de autenticação atualmente em uso. |
| **`$tagList`** | `array` | Armazena os dados de autenticação de cada tag registrada. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>


A classe **View** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### setAuthTag()

```php
public static function setAuthTag(string $authTag): void
{
    self::$currentAuthTag = $authTag;

    if (!self::validate($authTag)) {
        self::$tagList[$authTag] = [
            'token' => base64_encode(random_bytes(48)),
            'ip' => $_SERVER['REMOTE_ADDR'],
            'cookieExpiration' => 86400,
            'fields' => [],
        ];
    }
}
```

<br>

Define a tag de autenticação a ser usada. Caso os dados da tag ainda não existam, são criados automaticamente.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$authTag` | `string` | Identificador único da autenticação. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### create()

```php
public static function create(?string $authTag = null, bool $regenerateIdSession = true): void
{
    $authTag = $authTag ?? self::$currentAuthTag;

    self::startSession();

    $_SESSION[$authTag]['token'] = self::$tagList[$authTag]['token'];
    $_SESSION[$authTag]['ip'] = self::$tagList[$authTag]['ip'];
    $_SESSION[$authTag]['cookieExpiration'] = self::$tagList[$authTag]['cookieExpiration'];
    $_SESSION[$authTag]['fields'] = self::$tagList[$authTag]['fields'];

    setcookie(
        $authTag,
        json_encode(self::$tagList[$authTag]),
        [
            'expires' => time() + self::$tagList[$authTag]['cookieExpiration'],
            'path' => '/',
            'secure' => true,
            'httponly' => true,
            'samesite' => 'Strict',
            'domain' => $_SERVER['HTTP_HOST'],
        ]
    );

    if ($regenerateIdSession) {
        session_regenerate_id();
    }

    session_write_close();
}
```

<br>

Cria ou atualiza a sessão e o cookie da tag de autenticação. Utiliza os dados armazenados previamente em `tagList`.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$authTag` | `null` `string` | Tag de autenticação (padrão: `currentAuthTag`). |
  | `$regenerateIdSession` | `bool` | Indica se o ID da sessão deve ser regenerado. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### validate()

```php
public static function validate(string $authTag, bool $ipCheck = false): bool
{
    self::startSession();

    if (!isset($_SESSION[$authTag]) && !self::createSessionFromCookie($authTag)) {
        session_write_close();
        return false;
    }

    $cookie = json_decode($_COOKIE[$authTag], true);

    if (!is_array($cookie) || !isset($cookie['token'], $_SESSION[$authTag]['token'])) {
        session_write_close();
        return false;
    }

    if ($_SESSION[$authTag]['token'] !== $cookie['token']) {
        session_write_close();
        return false;
    }

    if ($ipCheck && $_SESSION[$authTag]['ip'] !== $_SERVER['REMOTE_ADDR']) {
        session_write_close();
        return false;
    }

    session_write_close();
    return true;
}
```

<br>

Valida a autenticidade da sessão e do cookie. Compara os tokens e, opcionalmente, o IP do usuário.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$authTag` | `string` | Tag de autenticação a ser validada. |
  | `$ipCheck` | `bool` | Se `true`, compara também o IP atual com o IP da sessão. |

<br>

- **RETORNO**:

  Retorna `true` ou `false`, indicando se a autenticação é válida ou não.





<br><br>________________





### setField()

```php
public static function setField(string $fieldName, bool|int|null|string $fieldValue, ?string $authTag = null): void
{
    $authTag = $authTag ?? self::$currentAuthTag;

    self::$tagList[$authTag]['fields'][$fieldName] = $fieldValue;
}
```

<br>

Define um campo adicional nos dados da tag de autenticação.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$fieldName` | `string` | Nome do campo. |
  | `$fieldValue` | `bool|int|null|string` | Valor a ser armazenado. |
  | `$authTag` | `null` `string` | Tag de autenticação (padrão: `currentAuthTag`). |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getField()

```php
public static function getField(string $field, ?string $authTag = null): bool|int|null|string
{
    self::startSession();

    $authTag = $authTag ?? self::$currentAuthTag;

    $value = $_SESSION[$authTag]['fields'][$field] ?? null;

    session_write_close();

    return $value;
}
```

<br>

Retorna o valor de um campo salvo na sessão da tag de autenticação.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$field` | `string` | O nome do campo. |
  | `$authTag` | `null` `string` | A tag de autenticação. |

<br>

- **RETORNO**:

  Retorna o valor armazenado, ou `null` se não existir.





<br><br>________________





### setCookieExpiration()

```php
public static function setCookieExpiration(int $seconds, ?string $authTag = null): void
{
    $authTag = $authTag ?? self::$currentAuthTag;

    self::$tagList[$authTag]['cookieExpiration'] = $seconds;
}
```

<br>

Define a duração (em segundos) do cookie para a tag de autenticação.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$seconds` | `int` | O tempo de expiração em segundos. |
  | `$authTag` | `null` `string` | A tag de autenticação. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### remove()

```php
public static function remove(string $authTag): void
{
    self::startSession();

    unset($_SESSION[$authTag]);

    setcookie(
        $authTag,
        '',
        [
            'expires' => time() - 86400,
            'path' => '/',
            'secure' => true,
            'httponly' => true,
            'samesite' => 'Strict',
            'domain' => $_SERVER['HTTP_HOST'],
        ]
    );

    unset($_COOKIE[$authTag]);

    session_write_close();
}
```

<br>

Remove os dados da tag de autenticação, incluindo cookie e sessão.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$authTag` | `string` | A tag de autenticação a ser removida. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### destroy()

```php
public static function destroy(): void
{
    self::startSession();

    foreach(array_keys($_COOKIE) as $authTag){
        setcookie(
            $authTag,
            '',
            [
                'expires' => time() - 86400,
                'path' => '/',
                'secure' => true,
                'httponly' => true,
                'samesite' => 'Strict',
                'domain' => $_SERVER['HTTP_HOST'],
            ]
        );

        unset($_COOKIE[$authTag]);
    }

    session_unset();
    session_destroy();
}
```

<br>

Remove todos os cookies e destrói a sessão atual por completo.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### startSession()

```php
private static function startSession(): void
{
    if (session_status() === PHP_SESSION_NONE) {
        session_start();
    }
}
```

<br>

Método interno para iniciar uma sessão, caso não haja nenhuma ativa.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### createSessionFromCookie()

```php
private static function createSessionFromCookie(string $authTag): bool
{
    if (isset($_COOKIE[$authTag])) {
        $cookie = json_decode($_COOKIE[$authTag], true);

        if (is_array($cookie) && isset($cookie['token'])) {
            self::$tagList[$authTag]['token'] = $cookie['token'];
            self::$tagList[$authTag]['ip'] = $_SERVER['REMOTE_ADDR'];
            self::$tagList[$authTag]['cookieExpiration'] = $cookie['cookieExpiration'];
            self::$tagList[$authTag]['fields'] = $cookie['fields'];

            self::create($authTag);
            return true;
        }
    }

    return false;
}
```

<br>

Caso a sessão não tenha dados mas o cookie ainda seja válido, recria a sessão com os dados do cookie.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$authTag` | `string` | A tag de autenticação a ser validada. |

<br>

- **RETORNO**:

  Retorna `true`, caso o cookie seja válido, ou `false`, caso não.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
