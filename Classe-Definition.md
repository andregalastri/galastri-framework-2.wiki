![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Definition`

Localizado em `galastri/core/config/Definition.php`.

- A classe **Definition** é uma dependência direta da classe **Config** e tem como objetivo gerar objetos com base nas definições de configurações.

  - Cada objeto desta classe é uma configuração.

- A classe é usada diretamente pela classe **Config**, junto ao método ***run()***.

- A maioria dos métodos da classe **Config** operam como um *wrapper* dos métodos desta classe, pois é ela que de fato armazena e retorna as definições e valores de cada configuração.





<br><hr><br>





## Exemplos de uso

  - ```php
    $novaConfig = new Definition($name, $definitions);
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
private const ALLOWED_CONFIG_CONTEXT = ['debug', 'route', 'node', 'endpoint'];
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
private array $validTypes;
private array $invalidTypes;
private array $validValues;
private array $invalidValues;
private string $validRegex;
private string $invalidRegex;
private string $context;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$name`** |  `string` | O nome da configuração.  |
| **`$value`** | `mixed` | Armazena o valor da configuração. |
| **`$validTypes`** | `array` | Array contendo as tipagens permitidas, como `int`, `string`, `bool`, etc. |
| **`$invalidTypes`** | `array` | Array contendo as tipagens não permitidas, como `int`, `string`, `bool`, etc. |
| **`$validValues`** | `array` | Array contendo quais são os valores que a configuração pode ter. |
| **`$invalidValues`** | `array` | Array contendo quais são os valores que a configuração não pode ter. |
| **`$validRegex`** | `string` | Expressão regular que define o valor como válido. |
| **`$invalidRegex`** | `string` | Expressão regular que define o valor como inválido. |
| **`$context`** | `string` | O contexto da configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, definindo o contexto em que a configuração é aplicada. |





<br><hr><br>





## Métodos

- Nos seguintes métodos escolheu-se fazer uma checagem própria dos tipos de dados ao invés de *type hints* pra permitir que se gere uma mensagem de erro personalizada e diferente da padrão do PHP:

  - **`setName()`**
  - **`setValidTypes()`**
  - **`setInvalidTypes()`**
  - **`setValidValues()`**
  - **`setInvalidValues()`**
  - **`setValidRegex()`**
  - **`setInvalidRegex()`**
  - **`setContext()`**





<br><br>________________





### __construct()

```php
public function __construct(string $name, array $definitions)
{
    $this->setName($name);
    $this->setValidTypes($definitions['validTypes']);
    $this->setInvalidTypes($definitions['invalidTypes']);
    $this->setValidValues($definitions['validValues']);
    $this->setInvalidValues($definitions['invalidValues']);
    $this->setValidRegex($definitions['validRegex']);
    $this->setInvalidRegex($definitions['invalidRegex']);
    $this->setContext($definitions['context']);
    $this->setValue($definitions['defaultValue']);
}
```

<br>

Inicializa a classe já informando todos os dados necessários para armazenar as definições. Basicamente é um agrupamento de todos os métodos que processam os dados de definição da configuração que está sendo criada.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |
  | **`$definitions`** | `array` | Armazena as definições para cada propriedade da configuração. |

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
            Message::get("DEFINITION_INVALID_NAME"),
            [
                'string',
                $value,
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





### setValidTypes()

```php
private function setValidTypes(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'validTypes',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    foreach ($values as $value) {
        if (!$this->isOfType('string', $value)) {
            throw new Exception(
                Message::get("DEFINITION_INVALID_TYPE_IN_ARRAY"),
                [
                    $this->getName(),
                    'validTypes',
                    'string',
                    Tools::typeOf($value),
                ]
            );
        }
    }

    $this->validTypes = $values;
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





### getValidTypes()
```php
public function getValidTypes(): array
{
    return $this->validTypes;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna um `array` contendo a lista de tipos permitidos.





<br><br>________________





### setInvalidTypes()

```php
private function setInvalidTypes(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'invalidTypes',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    foreach ($values as $value) {
        if (!$this->isOfType('string', $value)) {
            throw new Exception(
                Message::get("DEFINITION_INVALID_TYPE_IN_ARRAY"),
                [
                    $this->getName(),
                    'invalidTypes',
                    'string',
                    Tools::typeOf($value),
                ]
            );
        }
    }

    $this->invalidTypes = $values;
}
```

<br>

Define a tipagem do valor que a configuração não pode armazenar.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$values`** | `array` | Array contendo quais os tipos de valores que a configuração não pode armazenar. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getInvalidTypes()

```php
public function getInvalidTypes(): array
{
    return $this->invalidTypes;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna um `array` contendo a lista de tipos não permitidos.





<br><br>________________





### setValidValues()

```php 
private function setValidValues(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'validValues',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    $this->validValues = $values;
}
```

<br>

Especifica os valores que a configuração pode armazenar.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$values`** | `array` | Array contendo os únicos valores permitidos, ou seja, que a configuração pode armazenar. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getValidValues()

```php 
public function getValidValues(): array
{
    return $this->validValues;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna um `array` contendo a lista de valores permitidos.





<br><br>________________





### setInvalidValues()

```php 
private function setInvalidValues(mixed $values): void
{
    if (!$this->isOfType('array', $values)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'invalidValues',
                'array',
                Tools::typeOf($values),
            ]
        );
    }

    $this->invalidValues = $values;
}
```

<br>

Especifica os valores que a configuração não pode armazenar.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$values`** | `array` | Array contendo os únicos valores não permitidos, ou seja, que a configuração não pode armazenar. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getInvalidValues()

```php 
public function getInvalidValues(): array
{
    return $this->invalidValues;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna um `array` contendo a lista de valores não permitidos.





<br><br>________________





### setValidRegex()

```php 
private function setValidRegex(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'validRegex',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    $this->validRegex = $value;
}
```

<br>

Especifica uma expressão regular para validar a configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | A expressão regular que valida a configuração. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getValidRegex()

```php 
public function getValidRegex(): string
{
    return $this->validRegex;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo a expressão regular que valida a configuração.





<br><br>________________





### setInvalidRegex()

```php 
private function setInvalidRegex(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'invalidRegex',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    $this->invalidRegex = $value;
}
```

<br>

Especifica uma expressão regular que invalida a configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | A expressão regular que invalida a configuração. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getInvalidRegex()

```php 
public function getInvalidRegex(): string
{
    return $this->invalidRegex;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo a expressão regular que invalida a configuração.





<br><br>________________





### setContext()

```php 
private function setContext(mixed $value): void
{
    if (!$this->isOfType('string', $value)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_TYPE"),
            [
                $this->getName(),
                'context',
                'string',
                Tools::typeOf($value),
            ]
        );
    }

    if (empty(self::ALLOWED_CONFIG_CONTEXT) or !in_array($value, self::ALLOWED_CONFIG_CONTEXT, true)) {
        throw new Exception(
            Message::get("DEFINITION_INVALID_VALUE_IN_ARRAY"),
            [
                $this->getName(),
                'context',
                Tools::readableImplode(', ', ' ou ', self::ALLOWED_CONFIG_CONTEXT),
                $value,
            ]
        );
    }

    $this->context = $value;
}
```

<br>

Armazena o contexto da configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** |  `string` | Define o contexto de configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, sendo que cada contexto é aplicado em uma parte específica do framework. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________






### getContext()

```php 
public function getContext(): string
{
    return $this->context;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método retorna uma `string` contendo o contexto da configuração.





<br><br>________________





### setValue()

```php 
public function setValue(mixed $value): void
{
    if (!empty($this->getValidTypes()) and !$this->isOfType($this->getValidTypes(), $value)) {
        throw new Exception(
            Message::get("CONFIG_INVALID_TYPE"),
            [
                $this->getName(),
                Tools::readableImplode(', ', ' ou ', $this->getValidTypes()),
                Tools::typeOf($value),
            ],
            [
                'data' => [
                    'testedValue' => $value,
                ]
            ]
        );
    }

    if (!empty($this->getInvalidTypes()) and $this->isOfType($this->getInvalidTypes(), $value)) {
        throw new Exception(
            Message::get("CONFIG_INVALID_TYPE_NOT"),
            [
                $this->getName(),
                Tools::readableImplode(', ', ' ou ', $this->getInvalidTypes()),
            ],
            [
                'data' => [
                    'testedValue' => $value,
                ]
            ]
        );
    }

    if (!empty($this->getValidValues()) and !in_array($value, $this->getValidValues(), true)) {
        throw new Exception(
            Message::get("CONFIG_INVALID_VALUE"),
            [
                $this->getName(),
                Tools::readableImplode(', ', ' ou ', $this->getValidValues()),
                $value,
            ],
            [
                'data' => [
                    'testedValue' => $value,
                ]
            ]
        );
    }

    if (!empty($this->getInvalidValues()) and in_array($value, $this->getInvalidValues(), true)) {
        throw new Exception(
            Message::get("CONFIG_INVALID_VALUE_NOT"),
            [
                $this->getName(),
                Tools::readableImplode(', ', ' ou ', $this->getValidValues()),
            ],
            [
                'data' => [
                    'testedValue' => $value,
                ]
            ]
        );
    }


    if ($value !== '') {
        if (!empty($this->getInvalidRegex()) and preg_match($this->getInvalidRegex(), $value)) {
            throw new Exception(
                Message::get("CONFIG_VALUE_MATCHED_REGEX"),
                [
                    $this->getName(),
                    $value,
                ],
                [
                    'data' => [
                        'testedValue' => $value,
                    ]
                ]
            );
        }

        if (!empty($this->getValidRegex()) and !preg_match($this->getValidRegex(), $value)) {
            throw new Exception(
                Message::get("CONFIG_VALUE_MATCHED_REGEX_NOT"),
                [
                    $this->getName(),
                    $value,
                    $this->getValidRegex(),
                ],
                [
                    'data' => [
                        'testedValue' => $value,
                    ]
                ]
            );
        }
    }

    $this->value = $value;
}
```

<br>

Armazena o valor da configuração garantindo que ela tenha sido validada.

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

  - Verifica se o tipo do valor a ser armazenado é compatível com os tipos definidos como permitidos e não permitidos.

  - Verifica se o valor a ser armazenado é compatível com a lista de valores definidos como permitidos e não permitidos.

  - Verifica se o valor a ser armazenado é compatível com a expressão regular permitida e não permitida.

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

  Este método retorna qualquer valor que estiver armazenado na configuração.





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





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
