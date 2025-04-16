![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `HttpData`

Localizado em `galastri/modules/HttpData.php`.

- O módulo **HttpData** tem como objetivo obter dados enviados via requisições HTTP, independentemente do método utilizado (GET, POST, PUT, DELETE, etc). Ele unifica o acesso aos dados da requisição por meio de métodos estáticos, facilitando o desenvolvimento e abstraindo a leitura de `php://input`.





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

Esta classe não possui propriedades.





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **HttpData** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### getValue()

```php
public static function getValue(string $key, ?string $requestMethod = null): mixed
{
    $data = self::getRequestData($requestMethod);
    return $data[$key] ?? null;
}
```

<br>

Obtém o valor de uma chave específica da requisição HTTP, de acordo com o método especificado ou o método da requisição atual.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave do dado da requisição a ser recuperado. |
  | **`$requestMethod`** | `null` `string` | O método da requisição (get, post, put etc). Se não informado, será detectado automaticamente. |

<br>

- **RETORNO**:

  Retorna o valor da chave especificada. Se não existir, retorna `null`.





<br><br>________________





### getAll()

```php
public static function getAll(?string $requestMethod = null): array
{
    return self::getRequestData($requestMethod);
}
```

<br>

Retorna todos os dados recebidos na requisição HTTP, considerando o método especificado ou o método da requisição atual.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$requestMethod`** | `null` `string` | O método da requisição (get, post, put etc). Se não informado, será detectado automaticamente. |

<br>

- **RETORNO**:

  Retorna um `array` com todos os dados da requisição.





<br><br>________________





### has()

```php
public static function has(string $key, ?string $requestMethod = null): bool
{
    return array_key_exists($key, self::getRequestData($requestMethod));
}
```

<br>

Verifica se a chave especificada existe entre os dados da requisição HTTP.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave a ser verificada. |
  | **`$requestMethod`** | `null` `string` | O método da requisição (get, post, put etc). Se não informado, será detectado automaticamente. |

<br>

- **RETORNO**:

  Retorna `true` se a chave existir, `false` caso contrário.





<br><br>________________





### getKeys()

```php
public static function getKeys(?string $requestMethod = null): array
{
    return array_keys(self::getRequestData($requestMethod));
}
```

<br>

Retorna todas as chaves dos dados recebidos na requisição HTTP.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$requestMethod`** | `null` `string` | O método da requisição (get, post, put etc). Se não informado, será detectado automaticamente. |

<br>

- **RETORNO**:

  Retorna um `array` com todas as chaves presentes nos dados da requisição.





<br><br>________________





### getRequestData()

```php
private static function getRequestData(?string $requestMethod = null): array
{
    if (empty($requestMethod)) {
        $requestMethod = $_SERVER['REQUEST_METHOD'];
    }

    $requestMethod = mb_strtolower($requestMethod);

    switch ($requestMethod) {
        case 'post':
            return $_POST;

        case 'get':
            return $_GET;

        default:
            return json_decode(file_get_contents('php://input'), true) ?? [];
    }
}
```

<br>

Método interno que retorna os dados da requisição conforme o método HTTP utilizado (`GET`, `POST`, `PUT`, etc).

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$requestMethod`** | `null` `string` | O método da requisição (get, post, put etc). Se não informado, será detectado automaticamente. |

<br>

- **RETORNO**:

  Retorna um `array` com os dados da requisição.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
