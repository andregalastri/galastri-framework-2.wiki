![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Tools`

Localizado em `galastri/modules/Tools.php`.

- O módulo **Tools** é uma classe estática que contém métodos prontos para as mais diversas operações, visando facilitar a programação.





<br><hr><br>





## Constantes

```php
const FLAG_REPLACER_REGEX_SEQUENTIAL = '/(?<!%)%s(?!\d)/';
const FLAG_REPLACER_REGEX_POSITIONAL = '/(?<!%)%(\d+)/';
const FLAG_REPLACER_ESCAPE = '%%';
const FLAG_REPLACER_ESCAPE_REPLACE_TAG = '%';
```

<br>

| Nome | Descrição |
| --- | --- |
| `FLAG_REPLACER_REGEX_SEQUENTIAL` | Expressão regular usada pelo método `flagReplace` para substituir flags `%s` em strings de maneira sequencial. |
| `FLAG_REPLACER_REGEX_POSITIONAL` | Expressão regular usada pelo método `flagReplace` para substituir flags `%1`, `%2`, etc. em strings de maneira posicional. |
| `FLAG_REPLACER_ESCAPE` |  *`string`*  para representar a *flag* quando é necessário expressá-la sem haver substituição. |
| `FLAG_REPLACER_ESCAPE_REPLACE_TAG` | O termo que será detectado como *flag*. |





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
        mkdir($path, self::validateChmodCode($chmod), true);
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
public static function typeOf(mixed $value, bool $getClassForObjects = false): string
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

    if ($getClassForObjects && $type === 'object') {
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

Cria uma  *`string`*  a partir dos valores de um array, permitindo que se insira um separador adicional para o último item do array.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$separator`** | `string` | O separador padrão entre os itens do array. |
  | **`$lastSeparator`** | `string` | o último separador que será inserido junto ao último item do array. |
  | **`$array`** | `array` | O array que será convertida em `string`. |

<br>

- **RETORNO**:

  Retorna uma `string` formando um texto com base nos itens do array.

<br>

- **EXPLICAÇÃO**

  - A função `implode()` padrão do PHP gera strings contendo o mesmo separador para todos os itens do array.

  - Isso é ruim quando se utiliza um `implode()` para inserir a lista do array em um texto descritivo.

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
    preg_match_all(self::FLAG_REPLACER_REGEX_SEQUENTIAL, $message, $matchSequential);
    preg_match_all(self::FLAG_REPLACER_REGEX_POSITIONAL, $message, $matchPositional);

    if (count($matchSequential[0]) + count($matchPositional[0]) > count($args)) {
        throw new Exception(
            Message::get("TOOLS_NUM_OF_FLAGS_UNMATCH_STRING_FLAGS"),
            [
                count($matchSequential[0]) + count($matchPositional[0]),
                count($args),
            ],
        );
    }

    foreach($matchPositional[0] as $key => $flag) {
        $index = $matchPositional[1][$key] - 1;
        
        if (isset($args[$index])) {
            $message = str_replace($flag, $args[$index], $message);
            unset($args[$index]);
        }
    }

    foreach($args as $arg) {
        $message = preg_replace(self::FLAG_REPLACER_REGEX_SEQUENTIAL, $arg, $message, 1);
    }

    return str_replace(self::FLAG_REPLACER_ESCAPE, self::FLAG_REPLACER_ESCAPE_REPLACE_TAG, $message);
}
```

<br>

Permite usar strings que contém flags `%s` (substituição sequencial) ou `%1`, `%2`, etc (substituição posicional), informando os valores que substituirão tais flags. Isso permite fazer o reaproveitamento de strings, principalmente mensagens informativas que são as mesmas, mas com valores variáveis.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A  *`string`*  contendo flags `%s` (substituição sequencial) ou `%1`, `%2`, etc (substituição posicional). |
  | **`$args`** | `array` | Os valores que substituirão as flags, na ordem em que elas aparecem. |

<br>

- **RETORNO**:

  Retorna uma `string` com o texto resultante das substituições das flags.

<br>

- **EXEMPLO DE USO**

  ```php
  $mensagemErro = 'O valor %s é inválido para o parâmetro "%s".';

  echo Tools::flagReplace($mensagemErro, ['Valor A', 'teste'])
  echo Tools::flagReplace($mensagemErro, [150, 'idade'])
  ```

  Resultado:
  - *O valor Valor A é inválido para o parâmetro 'teste'.*.
  - *O valor 150 é inválido para o parâmetro 'idade'.*.

  <br>

  Perceba que a  *`string`*  foi reaproveitada para ambas mensagens pois as flags `%s` foram substituídas pelos valores informados.





<br><br>________________





### chmod()

```php 
public static function chmod(string $path, int|string $chmod): void
{
    chmod($path, self::validateChmodCode($chmod));
}
```

<br>

Um *wrapper* da função `chmod()` para garantir que o código de permissão seja sempre informado corretamente.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho do arquivo ou pasta. |
  | **`$chmod`** | `int` `string` | O código da permissão em número octal. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXEMPLO DE USO**

  ```php
  Tools::chmod('/caminho/do/arquivo', 0777);
  Tools::chmod('/caminho/do/arquivo', '0755');
  ```





<br><br>________________





### toCamelCase()

```php 
public static function toCamelCase(string $string): string
{
    $string = preg_replace('/[^a-zA-Z0-9À-ÿ]+/', ' ', $string);

    $string = mb_convert_case($string, MB_CASE_TITLE, "UTF-8");
    
    $string = lcfirst(str_replace(' ', '', $string));

    return $string;
}
```

<br>

Converte uma  *`string`*  para camelCase.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$string`** | `string` | A  *`string`*  que será convertida. |

<br>

- **RETORNO**:

  Retorna uma `string` com o texto em camelCase.

<br>

- **EXPLICAÇÃO**

  - O método usa qualquer caractere especial como delimitador para que o próximo seja uma letra maiúscula.

<br>

- **EXEMPLO DE USO**

  ```php
  echo Tools::toCamelCase('snake-string');
  echo Tools::toCamelCase('Um texto comum');
  echo Tools::toCamelCase('String.com-vários!delimitadores');
  ```

  Resultado:
  - *snakeString*.
  - *umTextoComum*
  - *stringComVáriosDelimitadores*





<br><br>________________





### toPascalCase()

```php 
public static function toPascalCase(string $string): string
{
    return ucfirst(self::toCamelCase($string));
}
```

<br>

Converte uma  *`string`*  para PascalCase.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$string`** | `string` | A  *`string`*  que será convertida. |

<br>

- **RETORNO**:

  Retorna uma `string` com o texto em PascalCase.

<br>

- **EXPLICAÇÃO**

  - O método usa qualquer caractere especial como delimitador para que o próximo seja uma letra maiúscula.

<br>

- **EXEMPLO DE USO**

  ```php
  echo Tools::toPascalCase('snake-string');
  echo Tools::toPascalCase('Um texto comum');
  echo Tools::toPascalCase('String.com-vários!delimitadores');
  ```

  Resultado:
  - *SnakeString*.
  - *UmTextoComum*
  - *StringComVáriosDelimitadores*





<br><br>________________





### validateChmodCode()

```php 
private static function validateChmodCode(int|string $chmod): int
{
    if (!preg_match('/^0[0-7]{3}$/', '0'.decoct($chmod))) {
        throw new Exception(
            Message::get("TOOLS_INVALID_CHMOD_CODE"),
            [$chmod]
        );
    }

    return $chmod;
}
```

<br>

Valida se o código para ser usado no `chmod()` é válido, disparando uma exceção em caso de número inválido.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$path`** | `string` | O caminho do arquivo ou pasta. |
  | **`$chmod`** | `int` `string` | O código da permissão em número octal. |

<br>

- **RETORNO**:

  Retorna um `int` com o código de permissão em octal.





<br><br>________________





### deleteLastKey()

```php 
public static function deleteLastKey(array $array, int $quantity = 1): array
{
    if ($quantity >= count($array)) {
        return [];
    }

    return array_slice($array, 0, -$quantity);
}
```

<br>

Remove o(s) último(s) elemento(s) do `array`. Se um valor para `$quantity` for informado, remove essa quantidade de elementos do final para o início.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$array`** | `array` | O array que será modificado. |
  | **`$quantity`** | `int` | A quantidade de elementos a serem removidos do final para o início. |

<br>

- **RETORNO**:

  Retorna um novo `array` sem os elementos removidos.





<br><br>________________





### deleteFirstKey()

```php 
public static function deleteFirstKey(array $array, int $quantity = 1): array
{
    if ($quantity >= count($array)) {
        return [];
    }

    return array_slice($array, $quantity);
}
```

<br>

Remove o(s) primeiro(s) elemento(s) do `array`. Se um valor para `$quantity` for informado, remove essa quantidade de elementos do início para o final.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$array`** | `array` | O array que será modificado. |
  | **`$quantity`** | `int` | A quantidade de elementos a serem removidos do início para o final. |

<br>

- **RETORNO**:

  Retorna um novo `array` sem os elementos removidos.





<br><br>________________





### arrayAt()

```php 
public static function arrayAt(array &$array, int $index, bool $remove = false): mixed
{
    if ($index < 0) {
        $index = count($array) + $index;
    }

    $keys = array_keys($array);

    if (isset($keys[$index])) {
        $key = $keys[$index];
        $value = $array[$key];

        if ($remove) {
            unset($array[$key]);
        }

        return $value;
    }

    return null;
}
```

<br>

Retorna o valor contido em um índice de uma array, podendo, inclusive, receber índices negativos para retornar valores do último índice em direção ao primeiro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`&$array`** | `array` | O array que contém o valor que será retornado. <br><br> **Note que este é parâmetro de referência**, ou seja, precisa vir de uma variável, não podendo ser uma array inline. Isso permite que a variável possa ser alterada pelo método. |
  | **`$index`** | `int` | O índice que será buscado, podendo ser índices negativos. neste caso, a chave será buscada de trás pra frente. |
  | **`$remove`** | `bool` | Define se o índice deverá ser removido após ter seu valor recuperado. |

<br>

- **RETORNO**:

  Retorna valores mistos, podendo ser:

  - `null`, caso o índice não exista
  - De qualquer tipo, contendo o valor encontrado.





<br><br>________________





### arrayFlatten()

```php 
public static function arrayFlatten(array $list): array
{
    $result = [];

    array_walk_recursive($list, function ($item) use (&$result) {
        $result[] = $item;
    });

    return $result;
}
```

<br>

Transforma um `array` multidimensional em um `array` simples. Chaves de `arrays` associativos são perdidos neste processo. 

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
    | --- | --- | --- |
      | **`$list`** | `array` | A array que será processada. |

<br>

- **RETORNO**:

  Retorna uma `array` simples, com apenas uma dimensão.





<br><br>________________





### import()

```php 
public static function import(string $location, mixed $defaultValue): mixed
{
    return file_exists(PROJECT_DIR.'/'.$location) ? require $location : $defaultValue;
}
```

<br>

Importa um arquivo **`.php`** através de **`require`** apenas se o existir. Do contrário, retorna o valor padrão informado.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
    | --- | --- | --- |
      | **`$location`** | `string` | O local onde o arquivo está partindo do **`PROJECT_DIR`**. |
      | **`$defaultValue`** | `mixed` | O dado a ser retornado quando o arquivo não existir. |

<br>

- **RETORNO**:

  Importa o arquivo especificado ou um valor de qualquer tipo que for informado em **`$defaultValue`**.





<br><br>________________





### trimLeft()

```php 
public static function trimLeft(string $string, ...$replacementList): string
{
    $replacementList = array_map('preg_quote', $replacementList);

    return preg_replace('/^('.implode('|', $replacementList).')\b\s*/i', '', $string);
}
```

<br>

Limpa o começo da `string`, removendo todos os caracteres informados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
    | --- | --- | --- |
      | **`$string`** | `string` | A string a ser filtrada. |
      | **`$replacementList`** | `array` | Os caracteres a serem removidos. |

<br>

- **RETORNO**:

  Retorna a `string` filtrada.





<br><br>________________





### trimRight()

```php 
public static function trimRight(string $string, ...$replacementList): string
{
    $replacementList = array_map('preg_quote', $replacementList);

    return preg_replace('/('.implode('|', $replacementList).')\b\s*$/i', '', $string);
}
```

<br>

Limpa o final da `string`, removendo todos os caracteres informados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
    | --- | --- | --- |
      | **`$string`** | `string` | A string a ser filtrada. |
      | **`$replacementList`** | `array` | Os caracteres a serem removidos. |

<br>

- **RETORNO**:

  Retorna a `string` filtrada.





<br><br>________________





### trimBoth()

```php 
public static function trimBoth(string $string, ...$replacementList): string
{
    $replacementList = array_map('preg_quote', $replacementList);

    $string = preg_replace('/^('.implode('|', $replacementList).')\b\s*/i', '', $string);
    $string = preg_replace('/('.implode('|', $replacementList).')\b\s*$/i', '', $string);

    return $string;
}
```

<br>

Limpa o começo e o final da `string`, removendo todos os caracteres informados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
    | --- | --- | --- |
      | **`$string`** | `string` | A string a ser filtrada. |
      | **`$replacementList`** | `array` | Os caracteres a serem removidos. |

<br>

- **RETORNO**:

  Retorna a `string` filtrada.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
