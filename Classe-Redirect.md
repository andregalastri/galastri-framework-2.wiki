![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Redirect`

Localizado em `galastri/modules/Redirect.php`.

- O módulo **Redirect** tem como objetivo o redirecionamento da rota para outra URL, interna ou externa, relativa ou absoluta.





<br><hr><br>





## Constantes

```php
const PROTOCOLS_REGEX = '/^(https?|ftp|ftps|sftp|ssh|rdp|irc|ircs|file|urn|mailto|tel|data|ws|wss|ldap|ldaps|magnet):/i';
const VALID_HTTP_REDIRECT_CODES = [300, 301, 302, 303, 307, 308];
```

<br>

| Nome | Descrição |
| --- | --- |
| **`PROTOCOLS_REGEX`** | Define uma expressão regular com os tipos de protocolo mais comuns usados em URLs. |
| **`VALID_HTTP_REDIRECT_CODES`** | Define os códigos de status HTTP permitidos. |





<br><hr><br>





## Propriedades

```php
private static bool $ignoreRootDir = false;
private static int $statusCode = 302;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$ignoreRootDir`** |  `bool` | Permite ignorar o diretório raiz ao fazer um redirecionamento relativo.  |
| **`$statusCode`** |  `int` | Armazena o código de status do redirecionamento.  |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **Redirect** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### to()

```php
public static function to(string $location, string ...$printfData): void
{
    $location = self::cleanPath($location);

    if ($location == '') {
        $location = '/';
    }
    
    preg_match(self::PROTOCOLS_REGEX, $location, $match);

    if (empty($match)) {
        $location = '/'.$location;

        if (!self::$ignoreRootDir) {
            $location = '/'.self::cleanPath(Router::getRootDir().$location);
        }
    }

    header('Location: '.vsprintf($location, $printfData), true, self::$statusCode);
    exit();
}
```

<br>

Executa o redirecionamento para a localização especificada. Permite o uso de tags `printf` para reaproveitamento de determinadas URLs.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$location`** | `string` | A URL para onde a requisição será redirecionada. |
  | **`$printfData`** | `array: string` | Termos que substituem flags `printf` da **`$location`**, como flags `%s`, por exemplo. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O parâmetro $location pode ter URLs completas, como **`https://google.com`**, ou internas, como **`/produtos/listar?grupo=2`**.

  - É possível informar URLs contendo flags printf, como `%s`, para reaproveitamento de URLs.

    **Exemplo**

    ```php
    $url = '/produtos/listar?%s';

    if ($agrupar == true) {
      Redirect::to($url, 'agrupar=1');
    } else {
      Redirect::to($url, ' ');
    }

    ```

    - A URL informada possui uma flag `%s`, que permite que ela seja substituída conforme a necessidade.

    - No exemplo acima, se `$agrupar$` for `true` então o redirecionamento será para a URL **`/produtos/listar?agrupar=1`**, do contrário, será apenas **`/produtos/listar?`**.



<br><br>________________





### statusCode()

```php
public static function statusCode(int $statusCode): string
{
    if (!in_array($statusCode, self::VALID_HTTP_REDIRECT_CODES, true)) {
        throw new Exception(
            Message::get('REDIRECT_INVALID_STATUS_CODE'),
            [
                $statusCode,
                Tools::readableImplode(', ', ' e ', self::VALID_HTTP_REDIRECT_CODES),
            ]
        );
    }

    self::$statusCode = $statusCode;

    return __CLASS__;
}
```

<br>

Define um código de status para o redirecionamento. Os códigos válidos são apenas os que estão definidos na constante `VALID_HTTP_REDIRECT_CODES`. Caso seja informado um valor que não esteja definido na constante, uma exceção será lançada.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$statusCode`** | `int` | O código de status de redirecionamento. |

<br>

- **RETORNO**:

  Este método retorna a própria classe, permitindo que ele seja encadeado.

<br>

- **EXPLICAÇÃO**:

  - O método pode ser encadeado com os demais, usando um sistema *fluent* de chamada.

    **Exemplo**

    ```php
    Redirect::statusCode(307)::to('/produtos/listar');
    ```

  - Desta forma, evita-se a repetição de chamadas de classe **Redirect**. O código acima é o mesmo que:

    ```php
    Redirect::statusCode(307);
    Redirect::to('/produtos/listar');
    ```



<br><br>________________





### ignoreRootDir()

```php
public static function ignoreRootDir(): string
{
    self::$ignoreRootDir = true;
    return __CLASS__;
}
```

<br>

Define que o redirecionamento deve ignorar a raiz de diretório definida na rota, ou seja, o redirecionamento, quando não for absoluto, levará em conta que a raiz é `/`.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna a própria classe, permitindo que ele seja encadeado.

<br>

- **EXPLICAÇÃO**:

  - O método pode ser encadeado com os demais, usando um sistema *fluent* de chamada.

    **Exemplo**

    ```php
    Redirect::ignoreRootDir()::to('/produtos/listar');
    ```

  - Desta forma, evita-se a repetição de chamadas de classe **Redirect**. O código acima é o mesmo que:

    ```php
    Redirect::ignoreRootDir();
    Redirect::to('/produtos/listar');
    ```

  - No exemplo acima, supondo que `rootDir` seja `/app`, por exemplo, ao invés do redirecionamento ser `/app/produtos/listar` ele ignorará a raiz de diretório, redirecionando para `/produtos/listar`.





<br><br>________________





### cleanLocation()

```php
private static function cleanLocation(string $string): string
{
    return trim($string, '/?:;<>,.[]{}!@#$%&*()_+-=\\|');
}
```

<br>

Limpa as extremidades da  *`string`*  que armazena a URL para onde a requisição será redirecionada, removendo espaços e caracteres especiais que podem atrapalhar o processo de redirecionamento.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$string`** | `string` | A URL que será limpa. |

<br>

- **RETORNO**:

  Retorna uma `string` sem caracteres especiais e espaços nas extremidades.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
