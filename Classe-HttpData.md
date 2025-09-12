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
public static function getValue(string $key): mixed
{
    $data = self::getRequestData();
    return $data[$key] ?? null;
}
```

<br>

Obtém o valor de uma chave específica da requisição HTTP.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave do dado da requisição a ser recuperado. |

<br>

- **RETORNO**:

  Retorna o valor da chave especificada. Se não existir, retorna `null`.





<br><br>________________





### getAll()

```php
public static function getAll(): array
{
    return self::getRequestData();
}
```

<br>

Retorna todos os dados recebidos na requisição HTTP.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` com todos os dados da requisição ou um `array` vazio, quando não há dados recebidos.





<br><br>________________





### has()

```php
public static function has(string $key): bool
{
    return array_key_exists($key, self::getRequestData());
}
```

<br>

Verifica se a chave especificada existe entre os dados da requisição HTTP.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave a ser verificada. |

<br>

- **RETORNO**:

  Retorna `true` se a chave existir, `false` caso contrário.





<br><br>________________





### getKeys()

```php
public static function getKeys(): array
{
    return array_keys(self::getRequestData());
}
```

<br>

Retorna todas as chaves dos dados recebidos na requisição HTTP.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` com todas as chaves presentes nos dados da requisição ou um `array` vazio, quando não há dados recebidos.





<br><br>________________





### getRequestData()

```php
private static function getRequestData(): array
{
    if(!empty($_GET)) {
        return $_GET;
    } elseif (!empty($_POST)) {
        return $_POST;
    } else {
        return json_decode(file_get_contents('php://input'), true) ?? [];
    }
}
```

<br>

Método interno que retorna os dados da requisição conforme o método HTTP utilizado (`GET`, `POST`, `PUT`, etc).

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` com os dados da requisição ou um `array` vazio, quando não há dados recebidos.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
