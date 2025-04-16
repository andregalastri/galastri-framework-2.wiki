![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Config`

Localizado em `galastri/core/config/Config.php`.

- A classe **Config** tem como objetivo preparar as configurações do framework com base nas definições contidas em `galastri/core/config/definitions/`.

- Ela gera os objetos que armazenarão as configurações e os implementa com base nos arquivos do site/app em `app/config`

- O usuário do framework pode criar suas próprias configurações para serem implementadas em seu projeto, desde que ele siga as diretrizes de criação de configurações.





<br><hr><br>





## Exemplos de uso

  - ```php
    Config::get(<nome da configuração>, <valor caso não existir>)
    ```
    Retorna o valor atual da configuração.

  - ```php
    Config::set(<nome da configuração>, <valor>)
    ```
    Altera o valor da configuração informada.





<br><hr><br>





## Constantes

```php
private const GALASTRI_DEFINITIONS = PROJECT_DIR.'/galastri/core/config/definitions/*.php';
private const APP_DEFINITIONS = PROJECT_DIR.'/app/config/definitions/*.php';

private const REQUIRED_PROPERTIES = ['defaultValue', 'validTypes', 'invalidTypes', 'validValues', 'invalidValues', 'validRegex', 'invalidRegex', 'context'];
```

<br>

| Nome | Descrição |
| --- | --- |
| **`GALASTRI_DEFINITIONS`** | Localização dos arquivos contendo as definição de configurações padrão do framework. |
| **`APP_DEFINITIONS`** | Localização dos arquivos contendo as definição de configurações criadas pelo usuário. |
| **`REQUIRED_PROPERTIES`** | Propriedades obrigatórias que cada definição de configuração deve ter. |





<br><hr><br>





## Propriedades

```php
private static array $parameters = [];
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$config`** | `array` | Armazena as configurações e seus valores conforme os arquivos de definição de configuração. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **Config** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    foreach(array_merge(glob(self::GALASTRI_DEFINITIONS), glob(self::APP_DEFINITIONS)) as $definitionFile) {
        $definitions = require($definitionFile);
    
        if (Tools::typeOf($definitions) !== 'array') {
            throw new Exception(
                Message::get("CONFIG_FILE_RETURNED_INVALID_DATA"),
                [
                    PROJECT_DIR.'/'.$definitionFile,
                ]
            );
        }
    
        foreach ($definitions as $name => $definitions) {
            if (Tools::typeOf($definitions) !== 'array') {
                throw new Exception(
                    Message::get("DEFINITION_INVALID_PROPERTY_VALUE"),
                    [
                        $name
                    ]
                );
            }

            foreach (self::REQUIRED_PROPERTIES as $requiredProperty) {
                if (!array_key_exists($requiredProperty, $definitions)) {
                    throw new Exception(
                        Message::get("DEFINITION_MISSING_REQUIRED_PROPERTY"),
                        [
                            $name,
                            $requiredProperty,
                        ]
                    );
                }
            }
    
            self::create(
                $name,
                $definitions,
            );
        }
    }
}
```

<br>

Verifica se as definições de configurações do framework estão conforme o esperado. Caso sim, gera as configurações com seus valores padrão e já as deixa disponíveis para serem usadas pelo framework.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Todas as configurações do framework precisam ser definidas antes de serem usadas. Isso ajuda a manter o framework padronizado e evita que o usuário aplique configurações cujo valor é inválido.
  
  - As configurações são definidas nos arquivos de definição localizados em `galastri/core/definitions/`, contendo arquivos `.php` com as definições.

    - As definições seguem o padrão conforme o exemplo abaixo:
    ```php
    <?php

    return [
      'displayErrors' => [
        'defaultValue' => true,
        'validTypes' => ['bool'],
        'invalidTypes' => [],
        'validValues' => [],
        'invalidValues' => [],
        'validRegex' => '',
        'invalidRegex' => '',
        'context' => 'debug',
      ],
    ];
    ```

    - É dado um nome para a configuração (neste exemplo é `displayErrors`) seguido de suas propriedades.

    - Os arquivos de definição podem conter múltiplas definições para diversas configurações.

    - O nome da configuração não pode se repetir.

  - O método pega todos os arquivos de definição e os importa.
  
    1. Cada arquivo deve retornar um array contendo arrays.
    1. Cada array é uma definição de configuração.

  - É verificado se as configurações requeridas foram preenchidas.

  - Estando tudo correto, a configuração é criada e seus valores padrão são definidos.





<br><br>________________





### create()

```php
private static function create(string $name, array $definitions): void
{
    if (array_key_exists($name, self::list())) {
        throw new Exception(
            Message::get("DEFINITION_CONFIG_NAME_ALREADY_IN_USE"),
            [
                $name,
            ]
        );
    }

    self::$config[$name] = new Definition($name, $definitions);
}
```

<br>

Cria um objeto que irá armazenar a configuração com base nas definições.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |
  | **`$definitions`** | `array` | Armazena as definições para cada propriedade da configuração. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - É verificado se o nome da configuração já foi usado. Isso é importante, pois as configurações do framework devem ser únicas, não podendo ser sobrescritas. Desta forma evita-se que novas configurações sobreponham as antigas ou que o usuário crie uma configuração que é fundamental do framework.

  - É criado um objeto dentro da propriedade **`$config`**, formada pelo nome da propriedade e suas definições.

    - As definições são geridas pela classe **Definition**.

    - É a classe **Definition** que contém os métodos que validam e as propriedades que armazenam as configurações. A classe **Config** basicamente armazena um array de objetos **Definition**

  - Já é passado o valor padrão da configuração. Desta forma, ela já fica pronta para uso.





<br><br>________________





### set()

```php
public static function set(string $name, mixed $value): void
{
    self::exists($name, true);
    self::$config[$name]->setValue($value);
}
```

<br>

Define o valor de uma configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |
  | **`$value`** | `mixed` | O valor que será armazenado. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### get()
```php
public static function get(...$parameters): mixed
{
    try {
        $name = $parameters[0];

        self::exists($name, true);
        return self::$config[$name]->getValue();

    } catch (Exception $e) {
        if (isset($parameters[1])) {
            return $parameters[1];
        }

        throw new Exception($e->getMessage());
    }
}
```

<br>

Retorna o valor de uma configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$parameters`** |  `array` | Armazena parâmetros variáveis, podendo ser: **`[0]`**: Nome da configuração. **`[1]`**: Valor a ser retornado caso a configuração não exista. |

<br>

- **RETORNO**:

  Retorna o valor da configuração.

<br>

- **EXPLICAÇÃO**:

  - O método se comporta em *method overloading*, em que o segundo parâmetro, quando informado, é retornado em caso de inexistência da configuração.
    
    - Quando o segundo parâmetro não é informado, então ele lança uma exceção.

  - A chamada do método `checkPropertyExists()` pode parecer redundante (pois tal verificação já foi feita). Porém, para evitar duplicidade de código, o teste acaba sendo efetuado novamente com a chamada do método, mas ao menos reaproveita o código que lança a exceção.





<br><br>________________





### list()

```php 
public static function list(): array
{
    return self::$config;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo todas as definições das configurações e seus respectivos valores.





<br><br>________________





### listValues()

```php 
public static function listValues(): array
{
    $valueList = [];

    foreach (self::$config as $propertyName => $properties) {
        $valueList[$propertyName] = $properties->getValue();
    }

    return $valueList;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os valores atuais de cada configuração.





<br><br>________________





### exists()

```php 
public static function exists(string $name, bool $throwException = false): bool
{
    if (array_key_exists($name, self::list())) {
        return true;
    }

    if ($throwException) {
        throw new Exception(
            Message::get("CONFIG_DOESNT_EXIST"),
            [
                $name,
            ]
        );
    }

    return false;
}
```

<br>

Verifica se uma configuração existe, com a opção de retornar `false` ou lançar uma exceção caso não exista.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração. |
  | **`$throwException`** |  `bool` | Habilita ou desabilita o lançamento de uma exceção caso a configuração não exista. |

<br>

- **RETORNO**:

  Retorna `true` caso a configuração exista, ou `false` caso não.
  
  - Caso `$throwException` seja `true`, então não retorna `false`, apenas lança uma exceção.





<br><br>________________





### notExists()

```php 
public static function notExists(string $name, bool $throwException = false): bool
{
    if (!array_key_exists($name, self::list())) {
        return true;
    }

    if ($throwException) {
        throw new Exception(
            Message::get("CONFIG_EXISTS"),
            [
                $name,
            ]
        );
    }

    return false;
}
```

<br>

Funciona de forma contrária ao método **`exists()`**.

Verifica se uma configuração não existe, com a opção de retornar `false` ou lançar uma exceção caso exista.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração. |
  | **`$throwException`** |  `bool` | Habilita ou desabilita o lançamento de uma exceção caso a configuração exista. |

<br>

- **RETORNO**:

  Retorna `true` caso a configuração não exista, ou `false` caso sim.
  
  - Caso `$throwException` seja `true`, então não retorna `false`, apenas lança uma exceção.





<br><br>________________





### importConfig()

```php 
public static function importConfig(string $path): array
{
    if (!file_exists($path)) {
        throw new Exception(
            Message::get("CONFIG_FILE_NOT_FOUND"),
            [
                $path
            ]
        );
    }

    return require($path);
}
```

<br>

Importa os arquivos de configuração do app para definir as configurações conforme definido pelo usuário.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$path`** |  `string` | O caminho para o arquivo de configuração.  |

<br>

- **RETORNO**:

  Retorna um `array` contendo as configurações.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
