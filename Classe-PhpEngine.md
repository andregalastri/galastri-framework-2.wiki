![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `PhpEngine`

Localizado em `galastri/core/output/engines/PhpEngine.php`.

- A classe **PhpEngine** disponibiliza os dados retornados pela *controller* para serem colocados na *view*. Ela também possui alguns métodos que facilitam o *templating*.





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
private array $controllerData;
```

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$controllerData`** |  `array` | Armazena os dados retornados pela *controller*. |





<br><hr><br>





## Métodos

### __construct()

```php
public function __construct() {
    $this->controllerData = Galastri::getControllerResponse();
}
```

<br>

O objeto é criado contendo os dados retornados pela *controller* na propriedade **`$controllerData`**.





<br><br>________________





### get()

```php
public function get(int|string $key): mixed
{
    return $this->controllerData[$key] ?? null;
}
```

<br>

Retorna o valor da chave informada da array **`$controllerData`** ou *null*.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `int` `string` | A chave da **`$controllerData`** que armazena o valor. |

<br>

- **RETORNO**:

  Retorna um valor misto, podendo ser qualquer valor armazenado na chave informada.





<br><br>________________





### print()

```php
public function print(int|string $key) : void
{
    $data = $this->get($key);

    switch (gettype($data)) {
        case 'array':
        case 'object':
        case 'boolean':
        case 'null':
            throw new Exception(Message::get('VIEW_INVALID_PRINT_DATA'));
    }

    echo htmlspecialchars($data, ENT_QUOTES, 'UTF-8');
}
```

<br>

Imprime o valor da chave informada da array **`$controllerData`**. O valor não pode ser de um tipo não imprimível.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `int` `string` | A chave da **`$controllerData`** que armazena o valor. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### include()

```php
public function include(string $path): ?bool
{
    $g = $this;

    if ($path === 'view' and View::$viewPath != '') {
        if (file_exists(View::$viewPath)) {
            return include(View::$viewPath);
        }
    } else {
        $path = PROJECT_DIR.'/'.ltrim($path, '/');

        if (file_exists($path)) {
            return include($path);
        }
    }

    return null;
}
```

<br>

Inclui o arquivo **`.php`** informado. Caso informado o termo *"view"*, então inclui o arquivo referente à *view*.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho para o arquivo **`.php`** ou o termo *"view"*. |

<br>

- **RETORNO**:

  Retorna **`true`**, quando o arquivo for incluído ou **`null`**, quando não.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
