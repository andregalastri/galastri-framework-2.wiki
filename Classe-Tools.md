![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

# Classe `Tools`

Localizado em `galastri/modules/Tools.php`.

- O módulo **Tools** é uma classe estática que contém métodos prontos para as mais diversas operações, visando facilitar a programação.


<br><hr><br>



## Constantes

```php
  const FLAG_REPLACER_REGEX = '/(?<!%)%s/m';
  const FLAG_REPLACER_ESCAPE = '%%s';
  const FLAG_REPLACER_REPLACE_TAG = '%s';
```

<br>

| Nome | Descrição |
| --- | --- |
| `FLAG_REPLACER_REGEX` | Expressão regular usada pelo método flagReplace para substituir *flags* em strings. |
| `FLAG_REPLACER_ESCAPE` | String para representar a *flag* quando é necessário expressá-la sem haver substituição. |
| `FLAG_REPLACER_REPLACE_TAG` | O termo que será detectado como *flag*. |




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

A classe **Tools** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.




<br><br>________________


### createDir()

```php
public static function createDir(string $path, int $chmod = 0777): string
{
    if (!is_dir($path)){
        mkdir($path, self::normalizeChmodCode($chmod), true);
    }

    return $path;
}
```

<br>

Cria uma ou mais pastas no decorrer do caminho informado.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho em que serão criadas pastas e subpastas. |
  | **`$chmod`** | `int` | As permissões das pastas. |

<br>

- **RETORNO**:

  Este método uma `string` com o caminho informado.

<br>

- **EXPLICAÇÃO**

  - As pastas só são criadas caso o caminho não seja igual ao de um caminho já existente.

<br>

- **EXEMPLO DE USO**

  - Suponha o caminho à seguir:
    */home/user/pasta_1/subpasta/*

  - Chama-se o método
    ```php
    Tools::createDir('/home/user/pasta_1/subpasta/');
    ```

  - O comportamento do método será o seguinte:
    1. Verificar se a pasta *home* existe. Caso sim, prossegue, caso não, cria a pasta *home*.

    1. Verificar se a pasta *user* existe dentro da pasta *home*. Caso sim, prossegue, caso não, cria a subpasta *user* dentro da pasta *home*

    1. E assim por diante até chegar na última pasta do caminho.






<br><br>________________


### writeFile()

```php
public static function writeFile(string $path, string $content, int $mode = INSERT_CONTENT_AT_END, int $chmod = 0777): void
{
    if (!file_exists($path)) {
        self::createDir(pathinfo($path)['dirname'], $chmod);

        file_put_contents($path, '');
        self::chmod($path, $chmod);
    }

    switch ($mode) {
        case INSERT_CONTENT_AT_END:
            $content = file_get_contents($path).$content;
            break;
            
        case INSERT_CONTENT_AT_START:
            $content = $content.file_get_contents($path);
            break;

        case OVERWRITE_CONTENT:
            break;
    }

    file_put_contents($path, $content);
}
```

<br>

Abre um arquivo e insere dados nele. Caso o arquivo não exista, então ele é criado.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | Caminho do arquivo. |
  | **`$content`** | `string` | Conteúdo que será inserido. |
  | **`$mode`** | `INSERT_CONTENT_AT_START` `INSERT_CONTENT_AT_END` `OVERWRITE_CONTENT` | O modo de escrita, definindo se o conteúdo original do arquivo será sobrescrito, inserido no começo ou no final do conteúdo original. |
  | **`$chmod`** | `int` | As permissões de acesso ao arquivo. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### typeOf()

```php 
public static function typeOf(mixed $value): string
{
    $types = [
        'boolean' => 'bool',
        'integer' => 'int',
        'double' => 'float',
        'string' => 'string',
        'array' => 'array',
        'object' => 'object',
        'resource' => 'resource',
        'NULL' => 'null',
        'unknown type' => 'unknown',
    ];

    $type = gettype($value);

    if ($type === 'object') {
        return get_class($value);
    }

    return $types[$type];
}
```

<br>

Testa qual a tipagem de um valor.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$value`** | `mixed` | O valor que será testado. |

<br>

- **RETORNO**:

  Retorna uma `string`, informando o tipo do valor.

<br>

- **EXPLICAÇÃO**

  - Este método serve para padronizar o retorno de tipos, já que o PHP acaba, muitas vezes, retornando termos diferentes, dependendo da função ou classe usada.

    Por exemplo:
    
    Há funções em que ao informar um número decimal, espera-se que ele retorne `float`, mas ele retorna `double`, ou seja, enquanto outras funções podem retornar `float` para o mesmo número. Desta forma, o método tenta resolver ao máximo essa falta de padrão no retorno de tipos.

  - Quando um valor for um objeto de uma classe, então ao invés de retornar `object`, retorna-se o nome da classe do objeto.





<br><br>________________

### readableImplode()

```php 
public static function readableImplode(string $separator, string $lastSeparator, array $array): string
{
    $array = array_map(function($value) {
        if (in_array(self::typeOf($value), ['null', 'bool'])) {
            return '['.var_export($value, true).']';
        }
        return $value;
    }, $array);

    $lastKey = array_pop($array);

    if (empty($array)) {
        return $lastKey;
    }

    return implode($separator, $array).$lastSeparator.$lastKey;
}
```

<br>

Cria uma string a partir dos valores de uma array, permitindo que se insira um separador adicional para o último item da array.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$separator`** | `string` | O separador padrão entre os itens da array. |
  | **`$lastSeparator`** | `string` | o último separador que será inserido junto ao último item da array. |
  | **`$array`** | `array` | A array que será convertida em `string`. |

<br>

- **RETORNO**:

  Retorna uma `string` formando um texto com base nos itens da array.

<br>

- **EXPLICAÇÃO**

  - A função `implode()` padrão do PHP gera strings contendo o mesmo separador para todos os itens da array.

  - Isso é ruim quando se utiliza um `implode()` para inserir a lista da array em um texto descritivo.

    Por exemplo:

    ```php
    $frutas = ['abacaxi', 'maçã', 'limão'];

    echo 'João prefere de comer '.implode(', ', $frutas);
    ```

    Resultado:
    - *João prefere de comer abacaxi, maçã, limão*.

    <br>

  - Perceba que o resultado gera um texto com final incomum, já que o último item "*limão*" geralmente se utiliza "***e** limão*", ou "***ou** limão*".

  - Desta forma, o método `readableImplode()` permite informar qual o melhor termo para o último item.

    Por exemplo:

    ```php
    $frutas = ['abacaxi', 'maçã', 'limão'];

    echo 'João prefere comer '.Tools::readableImplode(', ', 'e ', $frutas);
    echo 'João prefere comer '.Tools::readableImplode(', ', 'ou ', $frutas);
    ```
    
    Resultados:
    - *João prefere comer abacaxi, maçã e limão.*
    - *João prefere comer abacaxi, maçã ou limão.*





<br><br>________________

### flagReplace()

```php 
public static function flagReplace(string $message, array $args): string
{
    preg_match_all(self::FLAG_REPLACER_REGEX, $message, $match);

    if (count($match[0]) > count($args)) {
        throw new Exception(
            Message::UNMATCHED_ARGUMENT_COUNT,
            [
                (string)substr_count($message, self::FLAG_REPLACER_REPLACE_TAG),
                (string)count($args),
            ],
        );
    }

    foreach( $args as $arg ) {
        $message = preg_replace(self::FLAG_REPLACER_REGEX, $arg, $message, 1);
    }

    return str_replace(self::FLAG_REPLACER_ESCAPE, self::FLAG_REPLACER_REPLACE_TAG, $message);
}
```

<br>

Permite usar strings que contém flags `%s`, informando os valores que substituirão tais flags. Isso permite fazer o reaproveitamento de strings, principalmente mensagens informativas que são as mesmas, mas com valores variáveis.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A string contendo flags `%s`. |
  | **`$args`** | `array` | Os valores que substituirão as flags, na ordem em que elas aparecem. |

<br>

- **RETORNO**:

  Retorna uma `string` com o texto resultante das substituições das flags.

<br>

- **EXEMPLO DE USO**

  ```php
  $mensagemErro = 'O valor %s é inválido para o parâmetro '%s'.';

  echo Tools::flagReplace($mensagemErro, ['Valor A', 'teste'])
  echo Tools::flagReplace($mensagemErro, [150, 'idade'])
  ```

  Resultado:
  - *O valor Valor A é inválido para o parâmetro 'teste'.*.
  - *O valor 150 é inválido para o parâmetro 'idade'.*.

  <br>

  Perceba que a string foi reaproveitada para ambas mensagens pois as flags `%s` foram substituídas pelos valores informados.





<br><br>________________

### chmod()

```php 
public static function chmod(?string $path, int|string $permission): void
{
    chmod($path, self::nomalizeChmodCode($permission));
}
```

<br>

Um *wrapper* da função `chmod()` para garantir que o código de permissão seja sempre informado corretamente.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho do arquivo ou pasta. |
  | **`$permission`** | `int` `string` | O código da permissão, podendo ser informado em inteiro octal, string, ou até mesmo em decimal. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXEMPLO DE USO**

  ```php
  Tools::chmod('/caminho/do/arquivo', 0775);
  Tools::chmod('/caminho/do/arquivo', 775);
  Tools::chmod('/caminho/do/arquivo', '0775');
  Tools::chmod('/caminho/do/arquivo', '775');
  ```

  Resultado:

  - Em todos os exemplos acima, o código que será repassado ao `chmod()` será o octal `0775`.





<br><br>________________

### nomalizeChmodCode()

```php 
private static function nomalizeChmodCode(?string $path, int|string $permission): int
{
    if (preg_match('/^[0-7]{3}$/', (string)$permission)) {
        $permission = octdec($permission);
    }

    return $permission;
}
```

<br>

Padroniza o código usado nos métodos `chmod()` para garantir que o código de permissão seja sempre repassado corretamente.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho do arquivo ou pasta. |
  | **`$permission`** | `int` `string` | O código da permissão, podendo ser informado em inteiro octal, string, ou até mesmo em decimal. |

<br>

- **RETORNO**:

  Retorna um `int` com o código de permissão em octal, válido para ser usado no `chmod()`.
