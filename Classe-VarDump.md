![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `VarDump`

Localizado em `galastri/modules/VarDump.php`.

- O módulo **VarDump** é uma classe estática que contém métodos que reformatam as informações impressas pela função *var_dump()* padrão do PHP, tornando a análise das informações mais clara e compressível.





<br><hr><br>





## Constantes

```php
    const ARRAY_KEY_HTML = '<span class="array-key">$1</span> => ';
    const ARRAY_KEY_REGEX = '/(\[(?:"|&quot;).*?(?:"|&quot;)]|\[\d+\])(?:=>|=&gt;)\n\s+/m';

    const ARRAY_TYPE_HTML = '<span class="array-type">$1</span>';
    const ARRAY_TYPE_REGEX = '/(array\(\d+\))/m';

    const FALSE_HTML = '<span class="false-value">$2</span> <span class="false-type">$1</span>';
    const FALSE_REGEX = '/(bool)(\(false\))/m';

    const NULL_HTML = '<span class="null">$1</span>';
    const NULL_REGEX = '/(NULL)/m';

    const NUMERIC_HTML = '<span class="numeric-value">$2</span> <span class="numeric-type">$1</span>';
    const NUMERIC_REGEX = '/(int|float)\((.*?)\)/m';

    const OBJECT_HTML = '<span class="object-header">$1</span> {';
    const OBJECT_REGEX = '/(object.*?)\s{/m';

    const STRING_HTML = '<span class="string-value">"$2"</span> <span class="string-type">$1</span>\n';
    const STRING_REGEX_1 = '/^(string\(\d+\)).*?\s(?:"|&quot;)(.*)(?:"|&quot;)$/m';
    const STRING_REGEX_2 = '/\s(?:=>|=&gt;)\s(string\(\d+\)).*?\s(?:"|&quot;)(.*?)(?:"|&quot;)\\\\n/m';

    const TRUE_HTML = '<span class="true-value">$2</span> <span class="true-type">$1</span>';
    const TRUE_REGEX = '/(bool)(\(true\))/m';

    const VISIBILITY_HTML = '<span class="object-key">[$1:<small>$2</small>]</span> => ';
    const VISIBILITY_REGEX = '/\[((?:"|&quot;).*?(?:"|&quot;)):.*?(private|protected)\](?:=>|=&gt;)\n\s+/m';

    const STYLESHEET_FILE = PROJECT_DIR.'/galastri/misc/vardump.css';
```

<br>

| Nome | Descrição |
| --- | --- |
| `ARRAY_KEY_HTML` | Formatação HTML das chaves de arrays |
| `ARRAY_KEY_REGEX` | Expressão regular que identifica as chaves de arrays, ou seja, informações que comecem a linha com colchetes, como [0] e ["string"]. |
| `ARRAY_TYPE_HTML` | Formatação HTML do tipo de dado array. |
| `ARRAY_TYPE_REGEX` | Expressão regular que identifica os tipos de dados array. |
| `FALSE_HTML` | Formatação HTML do dado booleano false. |
| `FALSE_REGEX` | Expressão regular que identifica os dados booleanos false. |
| `NULL_HTML` | Formatação HTML do dado nulo null. |
| `NULL_REGEX` | Expressão regular que identifica os dados nulos null. |
| `NUMERIC_HTML` | Formatação HTML dos dados numéricos int e float. |
| `NUMERIC_REGEX` | Expressão regular que identifica os dados numéricos int e float. |
| `OBJECT_HTML` | Formatação HTML dos dados do tipo object. |
| `OBJECT_REGEX` | Expressão regular que identifica os dados do tipo object. |
| `STRING_HTML` | Formatação HTML dos dados do tipo string. |
| `STRING_REGEX_1` | Expressão regular que identifica os dados do tipo  *`string`*  que estejam fora de arrays ou objetos. |
| `STRING_REGEX_2` | Expressão regular que identifica os dados do tipo  *`string`*  que estejam dentro de arrays ou objetos. |
| `TRUE_HTML` | Formatação HTML do dado booleano true. |
| `TRUE_REGEX` | Expressão regular que identifica os dados booleanos true. |
| `VISIBILITY_HTML` | Formatação HTML do trecho que contém as informações sobre a visibilidade das propriedades de um objeto, ou seja, se ele é private, protected ou public. |
| `VISIBILITY_REGEX` | Expressão regular que identifica oo trecho que contém as informações sobre a visibilidade das propriedades de um objeto, ou seja, se ele é private, protected ou public. |
| `STYLESHEET_FILE` | Caminho para o arquivo .css contendo os estilos da formatação que será aplicada. |





<br><hr><br>





## Propriedades

```php
private static int $backTraceLevel = 0;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$backTraceLevel`** | `int` | Define o índice do `array` do `debug_backtrace()` que será puxado. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **VarDump** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### print()

```php
public static function print(mixed ...$values): void
{
    $debug = debug_backtrace()[self::getBacktraceLevel(RESET_BACKTRACE_LEVEL)];

    foreach (self::getValues(...$values) as $varDumpValue) {
        $varDumpValue = preg_replace(self::OBJECT_REGEX, self::OBJECT_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::VISIBILITY_REGEX, self::VISIBILITY_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::ARRAY_KEY_REGEX, self::ARRAY_KEY_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::TRUE_REGEX, self::TRUE_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::FALSE_REGEX, self::FALSE_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::NULL_REGEX, self::NULL_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::ARRAY_TYPE_REGEX, self::ARRAY_TYPE_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::NUMERIC_REGEX, self::NUMERIC_HTML, $varDumpValue);

        $varDumpValue = str_replace("\n", "\\n", $varDumpValue);
        $varDumpValue = preg_replace(self::STRING_REGEX_1, self::STRING_HTML, $varDumpValue);
        $varDumpValue = preg_replace(self::STRING_REGEX_2, ' => '.self::STRING_HTML, $varDumpValue);
        $varDumpValue = str_replace("\\n", "\n", $varDumpValue);

        $varDump[] = $varDumpValue;
    }

    echo '<style>'.file_get_contents(self::STYLESHEET_FILE).'</style>';
    echo '<div class="dump">';
    echo '<h2><b>DUMP</b></h2>';
    echo '<div><b>ORIGIN: </b>'.str_replace('/', '<wbr>/', $debug['file']).'</div>';
    echo '<div><b>LINE:   </b>'.$debug['line'].'</div>';
    echo '<br>';
    echo '<div><b>VALUES: </b></div>';
    foreach ($varDump as $key => $varDumpResult) {
        echo '<div class="division">RESULT '.($key + 1).'</div>';
        echo '<pre>'.$varDumpResult.'</pre>';
    }
    echo '</div>';
}
```

<br>

Imprime os dados retornados pela função *var_dump()*, aplicando cores e melhorando sua estrutura, tornando a analise dos dados mais compreensível.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$values`** | `mixed` | Recebe um ou mais valores de quaisquer tipos para serem analisados pelo *var_dump()*. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - O método `getValues()` executa um *var_dump()* para cada valor informado no parâmetro **`$values`**, retornando cada resultado em um array.

  - O array é analisado através de um *foreach*, aplicando a retormatação substituindo os valores coincidentes com cada expressão regular pelos seus respectivos HTMLs.

  - O resultado final da reformatação é armazenada no array **`$varDump`**.

  - Com todos os dados reformatados, o método prossegue em imprimir estes dados na tela.





<br><br>________________





### raw()

```php
public static function raw(mixed ...$values): void
{
    echo '<pre>';
    echo implode("\n\n", self::getValues(...$values));
    echo '</pre>';
}
```

<br>

Imprime o *var_dump()* precedido por uma tag HTML `<pre>`, apenas para estruturar as informações, mas sem aplicar nenhuma formatação adicional.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$values`** | `mixed` | Recebe um ou mais valores de quaisquer tipos para serem analisados pelo *var_dump()*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getValues()

```php 
private static function getValues(mixed ...$values): array
{
    ob_start();
    foreach ($values as $key => $value) {
        var_dump($value);
        $contents[] = htmlspecialchars(trim(ob_get_contents()));
        ob_clean();
    };

    return $contents;
}
```

<br>

Captura os dados impressos pelo *var_dump()* e os armazena em um array.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$values`** | `mixed` | Recebe um ou mais valores de quaisquer tipos para serem analisados pelo *var_dump()*. |

<br>

- **RETORNO**:

  Retorna um array contendo os resultados dos *var_dump()*. Cada chave do array armazena as informações de um dado analisado pelo *var_dump()*.

<br>

- **EXPLICAÇÃO**

  - A função *var_dump()* do PHP não retorna dados, ela imprime o resultado diretamente em HTML. Isso dificulta a recuperação e armazenamento das informações que serão formatadas.

  - Para capturarmos tais informações, portanto, utilizamos as ***[Funções de Controle de Output](https://www.php.net/manual/pt_BR/ref.outcontrol.php)***, conforme sugerido pela própria documentação do PHP, mais especificamente as seguintes funções:

    | Nome | Descrição |
    | --- | --- |
    | `ob_start()` | Ativa o buffer de captura da saída do *var_dump()* |
    | `ob_get_clean()` | Faz a captura da saída para armazená-la no array `$content` e em seguida limpa o buffer para impedir que a saída do *var_dump()* apareça na tela |

  - A função *var_dump()* aceita múltiplas variáveis para serem analisadas. Este método deve manter esta característica, portanto, `$values` se utiliza do token `...` (chamado de ***[Número variável de argumentos](https://www.php.net/manual/pt_BR/functions.arguments.php#functions.variable-arg-list))***.

    - Por conta disso, é necessário armazenar os resultados do *var_dump()* para cada uma das variáveis testadas. Para se obter um melhor controle dos dados armazenados, optou-se por executar um *var_dump()* para cada variável, separadamente. O *foreach* irá executar um *var_dump()* para cada variável e irá armazenar saída obtida em uma chave do array `$content`, para que cada uma fique armazenada isoladamente, o que permite maior controle da formatação.

    - O valor armazenado é filtrado através da função *htmlspecialchars()* para evitar que o navegador interprete possíveis tags HTML, que estejam em strings, durante a exibição dos resultados.

    - A saída também é filtrada pela função *trim()* para remoção de possíveis espaços vazios.





<br><br>________________





### addBacktraceLevel()

```php 
public static function addBacktraceLevel(): void
{
    self::$backTraceLevel++;
}
```

<br>

Adiciona +1 ao índice que será retornado do `debug_backtrace()` quando necessário.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getBacktraceLevel()

```php 
public static function getBacktraceLevel(bool $reset = KEEP_BACKTRACE_LEVEL): int
{
    $level = self::$backTraceLevel;

    if ($reset) {
        self::$backTraceLevel = 0;
    }

    return $level;
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$reset`** | `bool` | Define se o valor será resetado ou não. |

<br>

- **RETORNO**:

  Retorna um `int` que é o índice que será retornado do `debug_backtrace()`.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
