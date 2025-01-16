![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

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

  - ```php
    Config::execute(<nome da configuração>)
    ```
    Executa a função atrelada à configuração, quando definida.


<br><hr><br>



## Constantes

```php
private const GALASTRI_DEFINITIONS = PROJECT_DIR.'/galastri/core/config/definitions/*.php';
private const APP_DEFINITIONS = PROJECT_DIR.'/app/config/definitions/*.php';

private const REQUIRED_PROPERTIES = ['defaultValue', 'allowedTypes', 'allowedValues', 'configFile', 'configContext', 'execute'];

private const APP_CONFIG_FILES = [
    PROJECT_DIR.'/app/config/debug.php',
];

```

<br>

| Nome | Descrição |
| --- | --- |
| **`GALASTRI_DEFINITIONS`** | Localização dos arquivos contendo as definição de configurações padrão do framework. |
| **`APP_DEFINITIONS`** | Localização dos arquivos contendo as definição de configurações criadas pelo usuário. |
| **`REQUIRED_PROPERTIES`** | Propriedades obrigatórias que cada definição de configuração deve ter. |
| **`APP_CONFIG_FILES`** | Localização dos arquivos contendo as configurações do framework. |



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
                Message::INVALID_CONFIG_FILE,
                [
                    PROJECT_DIR.'/'.$definitionFile,
                    Tools::typeOf($definitions)
                ]
            );
        }
    
        foreach ($definitions as $name => $config) {
            if (Tools::typeOf($config) !== 'array') {
                throw new Exception(
                    Message::CONFIG_DEFINITION_NEEDS_TO_BE_ARRAY,
                    [
                        $name
                    ]
                );
            }

            foreach (self::REQUIRED_PROPERTIES as $requiredProperty) {
                if (!array_key_exists($requiredProperty, $config)) {
                    throw new Exception(
                        Message::CONFIG_DEFINITION_MISSING_REQUIRED_PROPERTY,
                        [
                            $requiredProperty,
                            $name,
                            PROJECT_DIR.'/'.$definitionFile
                        ]
                    );
                }
            }
    
            self::create(
                $name,
                $config['defaultValue'],
                $config['allowedTypes'],
                $config['allowedValues'],
                $config['configFile'],
                $config['configContext'],
                $config['execute']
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
          'allowedTypes' => ['bool'],
          'allowedValues' => [],
          'configFile' => '/app/config/debug.php',
          'configContext' => 'debug',
          'execute' => null
      ],
    ];
    ```

    - É dado um nome para a configuração (neste exemplo é `displayErrors`) seguido de suas definições.

      - **Veja a descrição das possíveis definições na descrição dos parâmetros do método `create()`, logo abaixo.**

    - Os arquivos de definição podem conter múltiplas definições para diversas configurações.

    - O nome da configuração não pode se repetir.

  - O método pega todos os arquivos de definição e os importa
  
    1. Cada arquivo deve retornar uma array contendo arrays.
    1. Cada array é uma definição.

  - É verificado se as configurações requeridas foram preenchidas.

  - Estando tudo correto, a configuração é criada e seus valores padrão são definidos.

<br><br>________________


### create()

```php
private static function create(string $name, mixed $defaultValue, array $allowedTypes, array $allowedValues, string $configFile, string $configContext, ?\Closure $execute = null): void
{
    if (array_key_exists($name, self::list())) {
        throw new Exception(
            Message::CONFIG_DEFINITION_PROPERTY_ALREADY_EXISTS,
            [
                $name,
            ]
        );
    }

    self::$config[$name] = new Definition($name, $defaultValue, $allowedTypes, $allowedValues, $configFile, $configContext, $execute);
}
```

<br>

Cria um objeto que irá armazenar a configuração com base nas definições.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |
  | **`$defaultValue`** | `mixed` | O valor padrão/inicial da configuração. |
  | **`$allowedTypes`** | `array` | Array contendo as tipagens permitidas, como `int`, `string`, `bool`, etc. |
  | **`$allowedValues`** | `array` | Array contendo quais são os valores que a configuração deve ter. |
  | **`$configFile`** | `string` | O arquivo onde a configuração é feita. |
  | **`$configContext`** | `string` | O contexto da configuração, podendo ser `debug`, `route`, `node` ou `endpoint`, definindo o contexto em que a configuração é aplicada. |
  | **`$execute`** | `Closure` `null` | Uma função que será executada em determinados contextos. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - É verificado se o nome da configuração já foi usado. Isso é importante, pois as configurações do framework devem ser únicas, não podendo ser sobrescritas. Desta forma evita-se que novas configurações sobreponham as antigas ou que o usuário crie uma configuração que é fundamental do framework.

  - É criado um objeto dentro da propriedade **`$config`**, formada pelo nome da propriedade e suas definições.

    - As definições são geridas pela classe **Definition**.

    - É a classe **Definition** que contém os métodos que validam e as propriedades que armazenam as configurações. A classe **Config** basicamente armazena uma array de objetos **Definition**

  - Já é passado o valor padrão da configuração. Desta forma, ela já fica pronta para uso.



<br><br>________________


### set()

```php
public static function set(string $name, mixed $value): void
{
    self::checkPropertyExists($name);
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

        self::checkPropertyExists($name);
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
  | **`$parameters`** |  `array` | Armazena parâmetros variáveis, podendo ser:<table><tr><td>**`[0]`**<td width="250">Nome da configuração.<tr><td>**`[1]`**<td>Valor a ser retornado caso a configuração não exista</table>. |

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

Retorna todas as configurações.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### execute()

```php 
public static function execute(string $name): void
{
    self::$config[$name]->execute();
}
```

<br>

Executa a função na definição da configuração. Permite executar um processamento adicional.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### checkPropertyExists()

```php 
private static function checkPropertyExists(string $name): void
{
    if (!array_key_exists($name, self::list())) {
        throw new Exception(
            Message::CONFIG_DEFINITION_PROPERTY_UNDEFINED,
            [
                $name,
            ]
        );
    }
}
```

<br>

Verifica se uma configuração existe. Caso não, lança uma exceção.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$name`** |  `string` | O nome da configuração.  |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### importConfig()

```php 
private static function importConfig(string $path): array
{
    if (!file_exists($path)) {
        throw new Exception(
            Message::NOT_FOUND_CONFIG_FILE,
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

  Retorna uma `array` contendo as configurações.
