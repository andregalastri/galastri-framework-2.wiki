![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Permission`

Localizado em `galastri/modules/Permission.php`.

- O módulo **Permission** é responsável por validar permissões de acesso, comparando **permissões esperadas** com as **permissões disponíveis** do usuário. Pode ser configurado para aceitar qualquer permissão presente ou exigir todas.





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
private array $userPermissions = [];
private array $expectedPermissions = [];
private string $defaultFailMessage;
private string $currentFailMessage;
private bool $requireAll = false;
```

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$userPermissions`** | `array` | Permissões disponíveis do usuário. |
| **`$expectedPermissions`** | `array` | Permissões exigidas para validação. |
| **`$defaultFailMessage`** | `string` | Mensagem padrão de falha em caso de permissão negada. |
| **`$currentFailMessage`** | `string` | Mensagem atual de falha (pode ser sobrescrita). |
| **`$requireAll`** | `bool` | Define se todas as permissões esperadas são obrigatórias (`true`) ou se qualquer uma é suficiente (`false`). |





<br><hr><br>





## Métodos

### __construct()

```php
public function __construct()
{
    $configFailMessage = Config::get('permissionFailMessage');

    $this->defaultFailMessage = $configFailMessage;
    $this->currentFailMessage = $configFailMessage;
}
```

<br>

Inicializa a classe com a mensagem de falha padrão configurada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### checkFor()

```php
public function checkFor(array|string ...$permissions): self
{
    $this->userPermissions = Tools::arrayFlatten($permissions);
    return $this;
}
```

<br>

Define as permissões que o usuário possui.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$permissions` | `array` `string` | Lista (ou múltiplos argumentos) de permissões do usuário. |

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br>________________





### at()

```php
public function at(array|string ...$permissions): self
{
    $this->expectedPermissions = Tools::arrayFlatten($permissions);
    return $this;
}
```

<br>

Define as permissões exigidas para acesso.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$permissions` | `array` `string` | Lista (ou múltiplos argumentos) de permissões necessárias. |

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br>________________





### requireAll()

```php
public function requireAll(): self
{
    $this->requireAll = true;
    return $this;
}
```

<br>

Define que **todas** as permissões esperadas devem estar presentes nas permissões do usuário.

<br>

- **PARÂMETROS**:
  
  Este método não possui parâmetros.

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br>________________





### allowAny()

```php
public function allowAny(): self
{
    $this->requireAll = false;
    return $this;
}
```

<br>

Define que **qualquer** permissão esperada presente nas permissões do usuário é suficiente.

<br>

- **PARÂMETROS**:
  
  Este método não possui parâmetros.

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br>________________





### validate()

```php
public function validate(): void
{
    $valid = false;

    if ($this->requireAll) {
        $missingPermissions = array_diff($this->expectedPermissions, $this->userPermissions);
    
        $valid = count($missingPermissions) === 0;
    } else {
        $matchingPermissions = array_intersect($this->expectedPermissions, $this->userPermissions);
    
        $valid = count($matchingPermissions) > 0;
    }

    if (!$valid) {
        throw new Exception(
            $this->currentFailMessage,
            'PERMISSION_DENIED'
        );
    }
}
```

<br>

Valida as permissões de acesso. Caso falhe, lança uma exceção com a mensagem atual de erro.

<br>

- **PARÂMETROS**:
  
  Este método não possui parâmetros.

<br>

- **RETORNO**:
  
  Este método não retorna dados.





<br><br>________________





### setFailMessage()

```php
public function setFailMessage(string $message, string ...$printf): self
{
    $this->currentFailMessage = vsprintf($message, $printf);

    return $this;
}
```

<br>

Altera a mensagem de falha que será usada em caso de validação negativa. Suporta `printf`.

<br>

- **PARÂMETROS**:

| Parâmetro | Tipo | Descrição |
| --- | --- | --- |
| `$message` | `string` | Mensagem de erro personalizada. |
| `$printf` | `string` | Dados adicionais para interpolação com `vsprintf`. |

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br>________________





### reset()

```php
public function reset(): self
{
    $this->userPermissions = [];
    $this->expectedPermissions = [];
    $this->requireAll = false;
    $this->setFailMessage($this->defaultFailMessage);

    return $this;
}
```

<br>

Reseta os dados da instância para o estado padrão.

<br>

- **PARÂMETROS**:
  
  Este método não possui parâmetros.

<br>

- **RETORNO**:
  
  Retorna o próprio objeto, permitindo o encadeamento de métodos.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
