![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

# Classe `ErrorHandler`

Localizado em `galastri/core/ErrorHandler.php`.

- A classe **ErrorHandler** tem como objetivo ser uma sobreposição do gerenciador de erros padrão do PHP, formatando as mensagens de erro e de alerta. 

- Além disso, ela permite emitir mensagens de erro do framework mais facilmente.



<br><hr><br>



## Constantes

```php
const PATH_LOG = PROJECT_DIR.'/logs/ErrorHandler-%s.log';
```

<br>

| Nome | Descrição |
| --- | --- |
| `PATH_LOG` | Local onde o arquivo de relatório de erros será armazenado. |



<br><hr><br>



## Propriedades

```php
private static string $outputType = 'view';
```

<br>

| Nome | Descrição |
| --- | --- |
| `outputType` | Define qual o formato de saída em que a mensagem de erro será retornada . <br><br> Seus valores podem ser: <ul><li> *view*: mensagem no formato HTML (padrão) <li> *json*: mensagem em formato JSON <li> *file*: mensagem em formato de arquivo (mais especificamente uma imagem)</ul> |



<br><hr><br>



## Métodos

### __construct()

```php
private function __construct() {}
```

<br>


A classe **ErrorHandler** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.




<br><br>________________


### run()

```php
public static function run(): void
{
    self::setErrorHandler();
    self::setExceptionHandler();
    self::registerShutdownFunction();
}
```

<br>

Executa os métodos que irão preparar o gerenciador de erros do PHP para funcionarem de forma personalizada com o funcionamento do framework.

Esta função só pode ser chamada uma vez, devendo ocorrer antes da inicialização do framework.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________


### setErrorHandler()

```php
private static function setErrorHandler(): void
{
    set_error_handler(
        function (int $level, string $message, string $file, int $line): void
        {
            self::printError(self::getErrorCode($level, 'E_WARNING'), $message, $file, $line, debug_backtrace(DEBUG_BACKTRACE_PROVIDE_OBJECT | DEBUG_BACKTRACE_IGNORE_ARGS));
        }
    );
}
```

<br>

Define um comportamento personalizado para lidar com erros de runtime do PHP.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

    - Quando um erro de runtime ocorrer, a função definida no ***set_error_handler()*** será executada.

    - Os parâmetros recebidos são, então enviados para o método ***printError()*** da própria classe **ErrorHandler**, que retornará a mensagem formatada de maneira apropriada.

    <br>

    - **Parâmetros da função callback recebida pelo set_error_handler()**:

        | Nome | Tipo | Descrição |
        | --- | --- | --- |
        | **`$level`** | `int` | Código que identifica o erro. |
        | **`$message`** | `string` | Mensagem retornada pelo PHP. |
        | **`$file`** | `string` | Caminho do arquivo que disparou o erro. |
        | **`$line`** | `int` | Linha que contém o erro. |

        ***[Documentação PHP: set_error_handler](https://www.php.net/manual/pt_BR/function.set-error-handler.php)***

    <br>



<br><br>________________


### setExceptionHandler()

```php
private static function setExceptionHandler(): void
{
    set_exception_handler(
        function (object $e): void
        {
            $trace = [];
            
            foreach ($e->getTrace() as $key => $value) {
                if ($key === 'args') {
                    continue;
                }
                
                $trace[] = array_filter($value, function ($key){
                    return $key !== 'args';
                }, ARRAY_FILTER_USE_KEY);
            }

            self::printError($e->getCode(), $e->getMessage(), $e->getFile(), $e->getLine(), $trace);
        }
    );
}
```

<br>

Define um comportamento personalizado para lidar com exceções que não forem capturadas por um bloco `try/catch`.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - Quando um erro ocorrer e um `throw` for lançado (incluindo os do próprio PHP), a função definida no *set_exception_handler()* será executada.

  - O parâmetro recebido possui um array de traço (ou seja, a ordem em que o problema ocorreu, da origem até o local onde a exceção foi lançada). Ele possui chaves chamadas `args`, que não serão usados na exibição da mensagem de erro. Por isso, eles são removidos através do loop `foreach`.

  - Os dados recebidos são, então, enviados para o método ***printError()*** da própria classe **ErrorHandler**, que retornará a mensagem formatada de maneira apropriada.

  <br>

  - **Parâmetros da função callback recebida pelo set_exception_handler()**:
    | Nome | Tipo | Descrição |
    | --- | --- | --- |
    | **`$e`** | `object` | Instância de uma exceção do PHP. |

    ***[Documentação PHP: set_exception_handler](https://www.php.net/manual/pt_BR/function.set-exception-handler.php)***

  <br>



<br><br>________________

### registerShutdownFunction()
```php
private static function registerShutdownFunction(): void
{
    register_shutdown_function(
        function (): void
        {
            $error = error_get_last();
        
            try {
                $code = self::getErrorCode($error['type'] ?? false);

                if ($code) {
                    throw new \Exception();
                }

            } catch (\Exception $e) {
                self::printError($code, $error['message'], $error['file'], $error['line'], debug_backtrace(DEBUG_BACKTRACE_PROVIDE_OBJECT | DEBUG_BACKTRACE_IGNORE_ARGS));
            }
        }
    );
}
```

<br>

Registra uma função que será chamada ao final da execução. Se houver um erro que não for detectado pelo que foi definido nos métodos ***setErrorHandler()*** e ***setExceptionHandler()***, esta função deverá detectar.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - Trata-se de uma função para mitigar a possibilidade de não detecção.

  - Ele irá armazenar o último erro detectado em ***error_get_last()*** e testará se o tipo do coincide com um dos tipos possíveis, listados pelo método ***getErrorCode()***.

  - Caso sim, então uma exceção é lançada e os dados são enviados para o método ***printError()*** da própria classe **ErrorHandler**, que retornará a mensagem formatada de maneira apropriada.



<br><br>________________

### getErrorCode()

```php
private static function getErrorCode(bool|int $errorLevel, mixed $default = false): mixed
{
    $errorMap = [
        E_ERROR => 'E_ERROR',
        E_CORE_ERROR => 'E_CORE_ERROR',
        E_COMPILE_ERROR => 'E_COMPILE_ERROR',
        E_USER_ERROR => 'E_USER_ERROR',
        E_RECOVERABLE_ERROR => 'E_RECOVERABLE_ERROR',
        E_CORE_WARNING => 'E_CORE_WARNING',
        E_COMPILE_WARNING => 'E_COMPILE_WARNING',
        E_PARSE => 'E_PARSE',
        E_WARNING => 'E_WARNING',
        E_USER_WARNING => 'E_USER_WARNING',
        E_NOTICE => 'E_NOTICE',
        E_USER_NOTICE => 'E_USER_NOTICE',
        E_STRICT => 'E_STRICT',
    ];

    return $errorMap[$errorLevel] ?? $default;
}
```

<br>

Retorna o erro em formato de string ao invés de número, fazendo-o ser melhor compreendido ao ser exibido. Por padrão, ele retornará `false` caso não coincida com nenhum dos códigos de erros esperados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$errorLevel`** | `bool` `int` | O código do erro retornado. |
  | **`$default`** | `bool` `string` | O valor padrão caso não haja um código de erro coincidente. |

<br>

- **RETORNO**:

  Retorna um valor misto, podendo ser:
  - Uma `string`, contendo o nome da constante do erro
  - O valor definido no parâmetro **`$default`**, que pode se de qualquer tipo.




<br><br>________________

### getMessage()

```php 
private static function getMessage(string $message): string
{
    return Config::get('displayErrors', true) ? $message : Message::get("ERROR_MESSAGE");
}
```

<br>

Processa a mensagem de erro, tomando o cuidado de verificar, antes, se a configuração `displayErrors` foi definida para permitir ver a mensagem completa.

Isso é importante pois mensagens completas podem apresentar dados sensíveis que não poderiam aparecer ao usuário final do site/app.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A mensagem a ser exibida |

<br>

- **RETORNO**:

  Retorna uma  `string` contendo a mensagem de erro.




<br><br>________________

### getLine()

```php 
private static function getLine(int $line): int
{
    return Config::get('displayErrors', true) ? $line : 0;
}
```

<br>

Faz o mesmo que o método ***getMessage()***, mas para o número da linha onde o erro ocorreu.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$line`** | `int` | O número da linha. |

<br>

- **RETORNO**:

  Retorna uma  `int` contendo o número da linha.



<br><br>________________

### getFile()

```php 
private static function getFile(string $file): ?string
{
    $directory = str_replace(PROJECT_DIR, '', pathinfo($file)['dirname']);
    $path = '.'.$directory.'/'.pathinfo($file)['basename'];

    return Config::get('displayErrors', true) ? $path : null;
}
```

<br>

Faz o mesmo que o método ***getMessage()***, mas para o nome do arquivo (incluindo o caminho) onde o erro ocorreu.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$file`** | `string` | O caminho do arquivo. |

<br>

- **RETORNO**:

  Retorna uma  `string` contendo o caminho para o arquivo, ou `null` caso a configuração `displayErrors` for `false`.



<br><br>________________

### getTrace()

```php 
private static function getTrace(array $trace): array
{
    if (Config::get('displayErrors', true) and Config::get('showTrace', false)) {
        return $trace;
    }

    return [];
}
```

<br>

Faz o mesmo que o método ***getMessage()***, mas para o traço contendo a origem até o local onde o erro ocorreu.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$trace`** | `array` | O traço contendo a origem até o momento do erro. |

<br>

- **RETORNO**:

  Retorna uma  `array` contendo o traço da origem até o erro.



<br><br>________________

### printError()

```php 
private static function printError(int|string $code, string $message, string $file, int $line, array $trace): void
{
    $currentDate = date('Y-m-d');
    $currentTime = date('H:i:s');

    $data = [
        'date' => $currentDate,
        'time' => $currentTime,
        'code' => $code,
        'origin' => self::getFile($file),
        'line' => self::getLine($line),
        'message' => self::getMessage($message),
        'trace' => self::getTrace($trace),
        'warning' => true,
        'error' => true,
    ];

    switch (Config::get('output', 'view')) {
        case 'json':
            self::printErrorJson($data);
            break;

        case 'file':
            self::printErrorFile($data);
            break;

        default:
            self::printErrorView($data);
    }

    if (Config::get('createLogsOnError', true)) {
        self::createLogFile($code, $message, $file, $line, $trace, $currentDate, $currentTime);
    }

    if (Config::get('stopOnWarnings', true) or (Config::get('stopOnWarnings', true) and !in_array($code, ['E_WARNING', 'E_CORE_WARNING', 'E_COMPILE_WARNING', 'E_USER_WARNING']))) {
        exit;
    }
}
```

<br>

Organiza e chama o método que irá imprimir a mensagem de erro de acordo com o tipo de saída.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$code`** | `int` `string` | O código do erro. |
  | **`$message`** | `string` | A mensagem de erro. |
  | **`$file`** | `string` `null` | O arquivo onde o erro ocorreu. |
  | **`$line`** | `int` | A linha do arquivo onde o erro ocorreu. |
  | **`$trace`** | `array` | O traço contendo a origem do erro. |

<br>

- **RETORNO**:

  Retorna uma  `array` contendo o traço da origem até o erro.

- **EXPLICAÇÃO**

  - Caso a configuração `createLogsOnError` estiver ativa, ele gera um log de erro.

  - Caso a configuraçõa `stopOnWarnings` estiver ativa, então o script irá parar mesmo que o tipo de erro seja um *warning* (o PHP por padrão não para o script em caso de *warnigs*).




<br><br>________________

### printErrorJson()

```php 
private static function printErrorJson(array $data): void
{
    header('Content-Type: application/json');
    echo json_encode($data, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
}
```

<br>

Imprime o erro em formato JSON.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | O array contendo as informações do erro, conforme definido no método ***printError()***. |

<br>

- **RETORNO**:

  Este método não retorna dados.




<br><br>________________

### printErrorView()

```php 
private static function printErrorView(array $data): void
{
    echo '<pre style="white-space: pre-wrap;">';
    foreach ($data as $key => $value) {
        if (Tools::typeOf($value) === 'array') {
            $value = var_export($value, true);
        }

        echo str_pad($key, 10).': '.$value."\n";
    }
    echo '</pre>';
}
```

<br>

Imprime o erro em formato HTML.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | O array contendo as informações do erro, conforme definido no método ***printError()***. |

<br>

- **RETORNO**:

  Este método não retorna dados.



<br><br>________________

### printErrorFile()

```php 
private static function printErrorFile(array $data): void
{
    $width = 600;
    $lineHeight = 18;
    $margin = 15;
    $logoWidth = 40;
    $logoHeight = 40;
    
    $fontPath = PROJECT_DIR.'/galastri/misc/error-handler-font.ttf'; // Caminho da fonte TTF
    $logoPath = PROJECT_DIR.'/galastri/misc/error-handler-logo.png'; // Caminho do logotipo
    $fontSize = 11; // Ajuste o tamanho conforme necessário

    $lines = []; // Primeira linha do cabeçalho

    // Quebrando o texto em múltiplas linhas
    foreach ($data as $key => $value) {
        $text = str_pad($key, 10) . ': ' . var_export($value, true);
        $lines = array_merge($lines, explode("\n", wordwrap($text, 64))); // Ajusta quebras de linha

        if (in_array($key, ['line', 'message'])) {
            $lines[] = '';
        }
    }

    // Calculando a altura dinâmica
    $height = $margin * 2 + count($lines) * $lineHeight;

    // Criando a imagem principal
    $canvas = imagecreatetruecolor($width, $height);
    $bgColor = imagecolorallocate($canvas, 60, 61, 66); // Cor de fundo
    $textColor = imagecolorallocate($canvas, 255, 255, 255); // Cor do texto
    imagefilledrectangle($canvas, 0, 0, $width, $height, $bgColor);

    // Desenhando o texto na imagem
    $y = $margin + $fontSize;
    foreach ($lines as $line) {
        imagettftext($canvas, $fontSize, 0, $margin, $y, $textColor, $fontPath, $line);
        $y += $lineHeight;
    }

    // Inserindo o logotipo na parte inferior direita, se o arquivo existir
    $logoImage = imagecreatefrompng($logoPath);
    $xPos = $width - $logoWidth - $margin;
    $yPos = $height - $logoHeight - $margin;
    imagecopyresampled($canvas, $logoImage, $xPos, $yPos, 0, 0, $logoWidth, $logoHeight, imagesx($logoImage), imagesy($logoImage));
    imagedestroy($logoImage); // Liberar memória

    // Enviando a imagem como resposta
    header('Content-type: image/png');
    imagepng($canvas);
    imagedestroy($canvas); // Liberando memória
}
```

<br>

Imprime o erro em formato de arquivo, mais especificamente uma imagem contendo as informações do erro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | O array contendo as informações do erro, conforme definido no método ***printError()***. |

<br>

- **RETORNO**:

  Este método não retorna dados.


<br><br>________________

### createLogFile()

```php 
private static function createLogFile(int|string $code, string $message, string $file, int $line, array $trace, string $currentDate, string $currentTime): void
{
    Tools::writeFile(
        Tools::flagReplace(self::PATH_LOG, [$currentDate]),
        implode("\n", [
            'date     : '.$currentDate,
            'time     : '.$currentTime,
            'code     : '.var_export($code, true),
            'origin   : '.var_export($file, true),
            'line     : '.var_export($line, true),
            'message  : '.var_export($message, true),
            '',
            'trace    : '.var_export($trace, true),
            "\n\n----------------------------------------\n\n\n",
        ]),
        INSERT_CONTENT_AT_START
    );
}
```

<br>

Cria um arquivo `.log` contendo as informações do erro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$code`** | `int` `string` | O código do erro. |
  | **`$message`** | `string` | A mensagem de erro. |
  | **`$file`** | `string` `null` | O arquivo onde o erro ocorreu. |
  | **`$line`** | `int` | A linha do arquivo onde o erro ocorreu. |
  | **`$trace`** | `array` | O traço contendo a origem do erro. |
  | **`$currentDate`** | `array` | A data de quando o erro ocorreu. |
  | **`$currentTime`** | `array` | O horário de quando o erro ocorreu. |

<br>

- **RETORNO**:

  Este método não retorna dados.
