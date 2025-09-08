![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Exception`

Localizado em `galastri/extensions/Exception.php`.

- A extensão **Exception** é uma classe que amplia a capacidade da classe Exception base do PHP.

- As melhorias são:
  - Permitir o envio de códigos de erro em formato `string`.
  - Permitir a padronização de mensagens de erro do framework.
  - Permitir enviar dados ao `catch`.

- O PHP não permite criar métodos com sobrecarga, chamado *method overloading*, que nada mais é do que ter vários métodos com o mesmo nome, mas várias possibilidades de parâmetros.
  - Porém, é possível simular *method overload* no PHP usando a função *func_get_args()* e analisando os parâmetros.





<br><hr><br>





## Exemplos de uso

- ```php
  throw new Exception(<mensagem de erro>, <código>, [<dados adicionais>])
  ```
  Lança a exceção informando a mensagem e o código (opcional), sendo que o código pode ser uma `string`. O `array` com dados adicionais também é opcional.

- ```php
  throw new Exception(<mensagem de erro com flags %s>, [<valores substituirão as flags>], <código>, [<dados adicionais>])
  ```
  Lança a exceção informando a mensagem, sendo que as flags %s da mensagem serão substituídas pelos valores informados no parâmetro 2, seguido do código e dos dados adicionais (opcionais).

- ```php
  throw new Exception([<mensagem de erro>, <código>], [<dados adicionais>])
  ```
  Lança a exceção informando a mensagem e o código (obrigatório), sendo que o código pode ser uma `string`. O `array` com dados adicionais é opcional.

- ```php
  throw new Exception([<mensagem de erro com flags %s>, <código>], [<valores substituirão as flags>], [<dados adicionais>])
  ```
  Lança a exceção informando a mensagem e o código (obrigatório), sendo que as flags %s da mensagem serão substituídas pelos valores informados no parâmetro 3, seguido dos dados adicionais (opcionais).





<br><hr><br>





- Os dados adicionais podem ser acessados no `catch` desde que ele seja informado dentro de uma `array`:

  - ```php
    throw new Exception(
      "Mensagem de erro",
      "ERRO 01",
      [
        'meuDado1' => 'Dado adicional 1',
        'meuDado2' => 'Dado adicional 2',
      ]
    );
    ```

    Desta forma, tudo o que estiver dentro da array será armazenado e repassado ao `catch`, sendo que cada índice fica disponível para ser acessado fácilmente:

    ```php
    try {
      ...
    } catch (Exception $e) {
      echo $e->getData('meuDado1');
    }
    ```
    Escreve *"Dado adicional 1"* na tela.

    



<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
protected array $data = [];
private static string $testedMessage = '';
private static bool $testedHasFlags = false;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$data`** | `array` | Armazena dados que podem ser repassados ao *catch* quando uma exceção for lançada. |
| **`$testedMessage`** | `string` | Armazena a mensagem quando ela for testada pelo método `hasFlags()`, para evitar a chamada do método em duplicidade na hora das verificações do `__overload()` quando mensagens com o mesmo conteúdo são repassadas ao `Exception`. |
| **`$testedHasFlags`** | `bool` | Armazena o resultado do teste retornado pelo método `hasFlags()`, para evitar refazer o mesmo teste em duplicidade, economizando processamento. |





<br><hr><br>





## Métodos

### __construct()

```php
public function __construct()
{
    $this->__overload(func_get_args());
    parent::__construct($this->getMessage());
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros definidos, **<u>mas</u>** opera em modo *method overloading* simulado, ou seja, ele pode receber parâmetros conforme as condições definidas no método ***__overload()***·

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Aqui simulamos um *method overloading* ao chamar o método ***__overload()*** repassando os dados retornados pela função *func_get_args()*.

    - A função *func_get_args()* armazena parâmetros repassados ao *__construct()* mesmo que este método não esteja esperando nenhum. É por isso que não foram definidos parâmetros aqui.

    - **Importante:** O método ***__overload*** não faz parte do PHP. Apesar do nome começar com `__`, trata-se de um método comum.





<br><br>________________





### hasFlags()

```php
public static function hasFlags(string $message): bool
{
    self::$testedMessage = $message;
    self::$testedHasFlags = preg_match(Tools::FLAG_REPLACER_REGEX_SEQUENTIAL, $message) || preg_match(Tools::FLAG_REPLACER_REGEX_POSITIONAL, $message);

    return self::$testedHasFlags;
}
```

<br>

Este método estático permite testar se uma mensagem possui flags estilo printf (`%s`, `%1`, etc).

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A mensagem que será testada. |

<br>

- **RETORNO**:

  Retorna `true` caso a mensagem possua flags ou `false`, caso contrário. 

<br>





<br><br>________________





### __overload()

```php
private function __overload(array $parameters): void
{
    if (!empty($parameters)) {
        if (Tools::typeOf($parameters[0]) === 'array') {
            if (count($parameters[0]) < 2) {
                throw new Exception(Message::get("EXCEPTION_INVALID_ARRAY"));
            }

            if (self::$testedMessage == $parameters[0][0] && self::$testedHasFlags || self::hasFlags($parameters[0][0])) {
                $this->processArrayWithFlags($parameters[0], $parameters[1] ?? [], $parameters[2] ?? null);
                $this->processArrayWithFlags($parameters[0], $parameters[1] ?? [], $parameters[2] ?? null);
            } else {
                $this->processSimpleArray($parameters[0], $parameters[1] ?? null);
            }
        } else {
            if (self::$testedMessage == $parameters[0] && self::$testedHasFlags || self::hasFlags($parameters[0])) {
                $this->processStringWithFlags($parameters[0], $parameters[1] ?? [], $parameters[2] ?? null, $parameters[3] ?? null);
            } else {
                $this->processSimpleString($parameters[0], $parameters[1] ?? null, $parameters[2] ?? null);
            }
        }
    }
}
```

<br>

Este método simula o recurso de *method overloading*, que não é disponibilizado pelo PHP.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$parameters`** | `array` | Parâmetros que foram recebidos pelo *__construct()* através da função *func_get_args()* e armazenados aqui. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O PHP não permite o uso de *method overloading*, ou seja, não há como criar vários métodos com nomes iguais mas com quantidades e tipos de parâmetros diferentes.

    - Este método irá simular a técnica de *method overloading* ao receber os dados da função *func_get_args()* e tratá-la como se fossem parâmetros repassados pelo *__construct()*, tratando-os conforme necessário.

    - **Importante:** O método ***__overload*** não faz parte do PHP. Apesar do nome começar com `__`, trata-se de um método comum.

  - Primeiro é checado se há parâmetros recebidos (ou seja, se **`$parameters`** está vazio).

    - Nada será feito caso seja vazio.

  - Havendo dados em **`$parameters`**, então é verificado se o primeiro índice [0] contém um array.

    - Caso sim, então será obrigatório que o array do índice [0] possua duas chaves. O motivo é que neste caso a primeira chave deverá conter a mensagem de erro e a segunda chave terá o código do erro.

      - Por fim, é verificado se a mensagem possui flags `%s` (para substituição sequencial) ou `%1`, `%2`, etc (para substituição por posição), que permitem substituir um trecho na mensagem por valores repassados.

      - Isso definirá se a exceção será processada pelo método **`processArrayWithFlags()`** (quando há flags) ou **`processSimpleArray()`** (quando não há flags).

    - Mas caso não, então é apenas verificado se a mensagem possui flags e direcionado, caso sim, para o método **`processStringWithFlags()`** (quando há flags) ou **`processSimpleString()`** (quando não há flags).





<br><br>________________





### processArrayWithFlags()

```php
private function processArrayWithFlags(array $data, array $printFArgs, ?array $additionalData): void
{
    $this->setMessage(Tools::flagReplace($data[0], $printFArgs));
    $this->setCode($data[1]);
    $this->setAdditionalData($additionalData);
}
```

<br>

Este método armazena a mensagem substituindo as flags contidas na mensagem pelos valores contidos no array **`$printFArgs`**. Também armazena o código e os dados adicionais.

Serve para permitir que arrays contendo a mensagem e o código de erro sejam usados, ao invés de colocar tais dados separadamente.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | Array contendo obrigatoriamente:**`[0]`**: A mensagem de erro. Deve, obrigatóriamente, conter flags de substitução (como **`%s`**). **`[1]`**: Código do erro. |
  | **`$printFArgs`** | `array` | Array contendo os valores que irão substituir as flags, na ordem em que elas aparecem. |
  | **`$additionalData`** | `array` `null` | Array contendo dados adicionais que poderão ser acessados no *catch*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### processSimpleArray()

```php
private function processSimpleArray(array $data, ?array $additionalData): void
{
    $this->setMessage($data[0]);
    $this->setCode($data[1]);
    $this->setAdditionalData($additionalData);
}
```

<br>

Este método armazena a mensagem, o código e os dados adicionais.

Serve para permitir que arrays contendo a mensagem e o código de erro sejam usados, ao invés de colocar tais dados separadamente.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | Array contendo obrigatoriamente: **`[0]`**: A mensagem de erro. **`[1]`**: O código do erro. |
  | **`$additionalData`** | `array` `null` | Array contendo dados adicionais que poderão ser acessados no *catch*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### processStringWithFlags()

```php
private function processStringWithFlags(string $message, array $printFArgs, array|int|null|string $code, ?array $additionalData): void
{
    $this->setMessage(Tools::flagReplace($message, $printFArgs));

    if ($code !== null && Tools::typeOf($code) !== 'array') {
        $this->setCode($code);
    }
    $this->setAdditionalData(Tools::typeOf($code) === 'array' ? $code : $additionalData);
}
```

<br>

Este método armazena a mensagem substituindo as flags contidas na mensagem pelos valores contidos no array **`$printFArgs`**. Também armazena o código e os dados adicionais.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A mensagem de erro. Deve, obrigatóriamente, conter flags de substitução (como **`%s`**). |
  | **`$printFArgs`** | `array` | Array contendo os valores que irão substituir as flags, na ordem em que elas aparecem. |
  | **`$code`** | `array` `int` `null` `string` | Código do erro. |
  | **`$additionalData`** | `array` `null` | Array contendo dados adicionais que poderão ser acessados no *catch*. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O código só é registrado caso seja informado.





<br><br>________________





### processSimpleString()

```php
private function processSimpleString(string $message, array|int|null|string $code, ?array $additionalData): void
{
    $this->setMessage($message);

    if ($code !== null && Tools::typeOf($code) !== 'array') {
        $this->setCode($code);
    }
    $this->setAdditionalData(Tools::typeOf($code) === 'array' ? $code : $additionalData);
}
```

<br>

Este método armazena a mensagem, o código (quando fornecido) e os dados adicionais.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A mensagem de erro. Deve, obrigatóriamente, conter flags de substitução (como **`%s`**). |
  | **`$printFArgs`** | `array` | Array contendo os valores que irão substituir as flags, na ordem em que elas aparecem. |
  | **`$code`** | `array` `int` `null` `string` | Código do erro. |
  | **`$additionalData`** | `array` `null` | Array contendo dados adicionais que poderão ser acessados no *catch*. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O código só é registrado caso seja informado.





<br><br>________________





### setMessage()

```php
private function setMessage(string $message): void
{
    $this->message = $message;
}
```

<br>

Armazena a mensagem de erro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$message`** | `string` | A mensagem de erro que será armazenada. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setCode()

```php
private function setCode(int|string $code): void
{
    if (Tools::typeOf($code) === 'int' || Tools::typeOf($code) === 'string') {
        $this->code = $code;
    } else {
        throw new Exception(Message::get("EXCEPTION_INVALID_CODE"), [Tools::typeOf($code)]);
    }
}
```

<br>

Armazena o código de erro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$code`** | `int` `string` | O código do erro. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setAdditionalData()

```php
private function setAdditionalData(?array $additionalData){
    if (($additionalData['line'] ?? false) !== false) {
        $this->setLine($additionalData['line']);
        unset($additionalData['line']);
    }
    
    if (($additionalData['file'] ?? false) !== false) {
        $this->setFile($additionalData['file']);
        unset($additionalData['file']);
    }

    $this->setData($additionalData ?? []);
}
```

<br>

Armazena dados adicionais que podem ser repassados para o *catch* do block *try/catch*.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$additionalData`** | `array` `null` | Array que pode conter as chaves<br>**`['line']`**: A linha onde o erro.<br>**`['file']`**: O caminho do arquivo onde ocorreu o erro.<br><br>Todas as demais chaves são armazenadas como sendo dados adicionais que serão repassadas ao *catch*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setLine()

```php
private function setLine(int $line): void
{
    $this->line = $line;
}
```

<br>

Armazena o número da linha.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$line`** | `int` | Número da linha. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setFile()

```php
private function setFile(string $file): void
{
    $this->file = $file;
}
```

<br>

Armazena o caminho do arquivo contendo o erro.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$file`** | `string` | O caminho do arquivo. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setData()

```php
private function setData(array $data): void
{
    $this->data = $data;
}
```

<br>

Armazena os dados adicionais repassados ao *catch*.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$data`** | `array` | Array contendo os dados adicionais. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getData()

```php
public function getData(int|null|string $key = null): mixed
{
    return $key === null ? $this->data : $this->data[$key] ?? null;
}
```

<br>

Recupera os dados adicionais repassados ao **`catch`**.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição |
  | --- | --- | --- |
  | **`$key`** | `int` `null` `string` | A chave do `array` que se quer recuperar. |

<br>

- **RETORNO**:

  - Retorna um valor de qualquer tipo, quando a chave for informada.
  - Retorna `null` caso a chave não exista.
  - Retorna um `array` com todos os dados, quando a chave não for informada.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
