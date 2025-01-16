![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

# Classe `Definition`

Localizado em `galastri/core/config/Definition.php`.

- A classe **Definition** é uma dependência direta da classe **Config** e tem como objetivo gerar objetos com base nas definições de configurações.

  - Cada objeto desta classe é uma configuração.

- A classe é usada diretamente pela classe **Config**, junto ao método ***run()***.

- A maioria dos métodos da classe **Config** operam como um *wrapper* dos métodos desta classe, pois é ela que de fato armazena e retorna as definições e valores de cada configuração.




<br><hr><br>

## Exemplos de uso

  - ```php
    $novaConfig = new Definition($name, $defaultValue, $allowedTypes, $allowedValues, $configFile, $configContext, $execute);
    ```
    Cria uma nova configuração com base nas definições informadas.

  - ```php
    $novaConfig->setValue('Novo valor');
    echo $novaConfig->getValue();
    ```
    Respectivamente define o valor de `$novaConfig` como sendo `Novo Valor` e imprime o valor armazenado.



<br><hr><br>



## Constantes

```php
private const ALLOWED_CONFIG_TYPES = ['debug', 'route', 'node', 'endpoint'];
```

<br>

| Nome | Descrição |
| --- | --- |
| **`ALLOWED_CONFIG_TYPES`** | Define os tipos de configuração que são possíveis: `debug`, `route`, `node` e `endpoint`. |



<br><hr><br>



## Propriedades

```php
private string $name;
private mixed $value;
private array $allowedTypes;
private array $allowedValues;
private string $configFile;
private string $configContext;
private ?\Closure $execute;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$name`** |  `string` | O nome da configuração.  |
| **`$value`** | `mixed` | Armazena o valor da configuração. |
| **`$allowedTypes`** | `array` | Array contendo as tipagens permitidas, como `int`, `string`, `bool`, etc. |
| **`$allowedValues`** | `array` | Array contendo quais são os valores que a configuração deve ter. |
| **`$configFile`** | `string` | O arquivo onde a configuração é feita. |
| **`$configContext`** | `string` | O contexto da configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, definindo o contexto em que a configuração é aplicada. |
| **`$execute`** | `Closure` `null` | Uma função que será executada em determinados contextos. |




<br><hr><br>



## Métodos

- Nos seguintes métodos escolheu-se fazer uma checagem própria dos tipos de dados ao invés de *type hints* pra permitir que se gere uma mensagem de erro personalizada e diferente da padrão do PHP:

  - **`setName()`**
  - **`setAllowedTypes()`**
  - **`setAllowedValues()`**
  - **`setConfigFile()`**
  - **`setConfigContext()`**
  - **`setExecute()`**

<br><br>________________


### __construct()

```php
public function __construct(string $name, mixed $defaultValue, array $allowedTypes, array $allowedValues, string $configFile, string $configContext, ?\Closure $execute = null)
{
    $this->setName($name);
    $this->setAllowedTypes($allowedTypes);
    $this->setAllowedValues($allowedValues);
    $this->setConfigFile($configFile);
    $this->setConfigContext($configContext);
    $this->setValue($defaultValue);
    $this->setExecute($execute);
}
```

<br>

Inicializa a classe já informando todos os dados necessários para armazenar as definições. Basicamente é um agrupamento de todos os métodos que processam os dados de definição da configuração que está sendo criada.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |
  | **`$value`** | `mixed` | Armazena o valor da configuração. |
  | **`$allowedTypes`** | `array` | Array contendo as tipagens permitidas, como `int`, `string`, `bool`, etc. |
  | **`$allowedValues`** | `array` | Array contendo quais são os valores que a configuração deve ter. |
  | **`$configFile`** | `string` | O arquivo onde a configuração é feita. |
  | **`$configContext`** | `string` | O contexto da configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, definindo o contexto em que ele é aplicado. |
  | **`$execute`** | `Closure` `null` | Uma função que será executada em determinados contextos. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________


### setName()

```php
private function setName(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'name',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    $this->name = $value;
}
```

<br>

Verifica se o nome da configuração é um nome válido e o armazena.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$value`** |  `string` | O nome da configuração.  |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### getName()

```php
public function getName(): string
{
    return $this->name;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo o nome da configuração.




<br><br>________________


### setAllowedTypes()

```php
private function setAllowedTypes(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'allowedTypes',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    foreach ($values as $value) {
        if (!$this->isOfType('string', $value)) {
            throw new Exception(
                Message::WRONG_TYPE_CONFIG_DEFINITION_VALUE,
                [
                    'allowedTypes',
                    'string',
                    Tools::typeOf($value),
                ]
            );
        }
    }

    $this->allowedTypes = $values;
}
```

<br>

Define a tipagem do valor que a configuração pode armazenar.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$values`** | `array` | Array contendo quais os tipos de valores que a configuração pode armazenar. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### getAllowedTypes()
```php
public function getAllowedTypes(): array
{
    return $this->allowedTypes;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `array` contendo a lista de tipos permitidos.




<br><br>________________

### setAllowedValues()

```php 
private function setAllowedValues(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'allowedValues',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    $this->allowedValues = $values;
}
```

<br>

Especifica os valores que a configuração pode armazenar.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$values`** | `array` | Array contendo os únicos valores permitidos que a configuração pode armazenar. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### getAllowedValues()

```php 
public function getAllowedValues(): array
{
    return $this->allowedValues;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `array` contendo a lista de valores permitidos.




<br><br>________________

### setValue()

```php 
public function setValue(mixed $value): void
{
    if (!$this->isOfType($this->getAllowedTypes(), $value)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG,
            [
                $this->getName(),
                implode(' | ', $this->getAllowedTypes()),
                Tools::typeOf($value),
            ],
            [
                'file' => $this->getConfigFile(),
                'line' => 0,
            ]
        );
    }

    if (!empty($this->getAllowedValues()) and !in_array($value, $this->getAllowedValues(), true)) {
        throw new Exception(
            Message::INVALID_VALUE_CONFIG,
            [
                $this->getName(),
                implode(' | ', $this->getAllowedValues()),
                $value,
            ]
        );
    }

    $this->value = $value;
}
```

<br>

Armazena o valor da configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** |  `mixed` | O valor a ser armazenado.  |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Verifica se o tipo do valor a ser armazenado é compatível com os tipos definidos como permitidos.

  - Verifica se o valor a ser armazenado é compatível com a lista de valores definidos como permitidos.

  - Estando tudo certo, armazena o valor.




<br><br>________________

### getValue()

```php 
public function getValue(): mixed
{
    return $this->value;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna qualquer valor que estiver armazenado.




<br><br>________________

### setConfigFile()

```php 
private function setConfigFile(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'configFile',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    $this->configFile = $value;
}
```

<br>

Armazena o caminho onde a configuração fica localizada.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** |  `string` | O caminho do arquivo.  |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### getConfigFile()

```php 
public function getConfigFile(): string
{
    return $this->configFile;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo o caminho do arquivo.




<br><br>________________

### setConfigContext()

```php 
private function setConfigContext(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'configContext',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    if (empty(self::ALLOWED_CONFIG_TYPES) or !in_array($value, self::ALLOWED_CONFIG_TYPES, true)) {
        throw new Exception(
            Message::INVALID_VALUE_CONFIG,
            [
                'configContext',
                implode(' | ', self::ALLOWED_CONFIG_TYPES),
                $value,
            ]
        );
    }

    $this->configContext = $value;
}
```

<br>

Armazena o tipo da configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** |  `string` | Define o tipo de configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, sendo que cada tipo é aplicado em um contexto específico. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### getConfigContext()

```php 
public function getConfigContext(): string
{
    return $this->configFile;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo a lista de valores permitidos.




<br><br>________________

### setExecute()

```php 
private function setExecute(mixed $value): void
{
    if (!$this->isOfType(['Closure', 'null'], $value)) {
        throw new Exception(
            Message::WRONG_TYPE_CONFIG_DEFINITION,
            [
                'execute',
                'Closure | null',
                Tools::typeOf($value),
            ]
        );
    }

    $this->execute = $value;
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** |  `Closure` `null` | Armazena uma função para ser executada a depender de certos contextos. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### execute()

```php 
public function execute(): void
{
    if (!empty($this->execute)) {
        ($this->execute)($this);
    }
}
```

<br>

Executa a função armazenada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### isOfType()

```php 
private function isOfType(array|string $types, mixed $value): bool
{
    if (Tools::typeOf($types) !== 'array') {
        $types = [$types];
    }

    foreach ($types as $type) {
        if (Tools::typeOf($value) === $type) {
            return true;
            break;
        }
    }

    return false;
}
```

<br>

Verifica se o valor condiz com o tipo esperado.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$types`** |  `array` `string` | Informa um ou mais tipos de dados que o valor pode ter. |
  | **`$value`** |  `mixed` | O valor que será testado. |

<br>

- **RETORNO**:

  Este método retorna `true` caso o valor é de um tipo válido ou `false` caso seja inválido.
