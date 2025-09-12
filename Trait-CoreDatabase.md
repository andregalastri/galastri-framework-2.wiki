![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Trait `CoreDatabase`

Localizado em `galastri/modules/database/traits/CoreDatabase.php`.

- A `trait` **CoreDatabase** é a base que contém as propriedades e métodos para conexão de banco de dados.

- Optou-se pelo formato de `trait` para permitir a reutilização do código em múltiplas classes de conexão de banco de dados.





<br><hr><br>





## Propriedades

```php
private string $configFile = PROJECT_DIR.'/app/config/database.php';

private \PDO $pdo;
private bool $connected = false;
private array $bind = [];
private array $namedResult = [];
private array $lastResult = [];
private string $host = '';
private string $port = '';
private string $database = '';
private string $username = '';
private string $password = '';
private array $options = [];
private string $location = '';
private array $queryChain = [];
private array $errorChain = [];
private array $additionalData = [];
private array $failMessage;
private array $messageFlagValues = [];
private bool $displayError = false;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$configFile`** |  `string` | O caminho para o arquivo que contém as configurações para conexão de banco de dados. |
| **`$pdo`** |  `PDO` | O objeto PDO responsável por fazer a conexão e as requisições ao banco de dados. |
| **`$connected`** |  `bool` | Armazena se a conexão foi estabelecida. |
| **`$bind`** |  `array` | Armazena os dados que substituirão as flags `:`. |
| **`$namedResult`** |  `array` | Armazena os resultados das *queries* nomeadas. |
| **`$lastResult`** |  `array` | Armazena o resultado da última *query*. |
| **`$host`** |  `string` | O host ou endereço do servidor de banco de dados. |
| **`$port`** |  `string` | A porta de conexão com o banco de dados. |
| **`$database`** |  `string` | O nome do banco de dados que será conectado. |
| **`$username`** |  `string` | O nome de usuário que irá conectar ao banco de dados. |
| **`$password`** |  `string` | A senha do usuário que irá conectar ao banco de dados. |
| **`$options`** |  `array` | Opções da classe PDO. |
| **`$location`** |  `string` | O caminho onde o arquivo do banco de dados está (usado em bancos de dados como SQLite). |
| **`$queryChain`** |  `array` | O conjunto de requisições e *binds* armazenados em **Closures** que serão executados em sequência. |
| **`$errorChain`** |  `array` | O conjunto de mensagens de erro armazenados em **Closures** que serão executados em sequência quando houver um erro. |
| **`$additionalData`** |  `array` | Dados adicionais que serão repassados ao `catch` quando uma exceção ocorrer. |
| **`$failMessage`** |  `array` | Mensagem de erro e o respectivo código que serão repassados ao `catch` quando uma exceção ocorrer. |
| **`$messageFlagValues`** |  `array` | Valores que substituirão flags estilo `printf` (`%s`) da mensagem. |
| **`$displayError`** |  `bool` | Permite alterar o status do parâmetro de rota **`displayError`** para exibir a mensagem de erro de forma correta. |





<br><hr><br>





## Métodos

### setHost()

```php
public function setHost(string $host): self
{
    $this->host = $host;
    return $this;
}
```

<br>

Armazena o host ou endereço do servidor de banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$host` | `string` | O host ou endereço do servidor. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setPort()

```php
public function setPort(string $port): self
{
    $this->port = $port;
    return $this;
}
```

<br>

Armazena a porta de conexão com o banco de dados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setDatabase()

```php
public function setDatabase(string $database): self
{
    $this->database = $database;
    return $this;
}
```

<br>

Armazena o nome do banco de dados que será conectado.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$database` | `string` | O nome do banco de dados. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setUsername()

```php
public function setUsername(string $username): self
{
    $this->username = $username;
    return $this;
}
```

<br>

Armazena o nome de usuário que irá conectar ao banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$username` | `string` | O nome de usuário. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setPassword()

```php
public function setPassword(string $password): self
{
    $this->password = $password;
    return $this;
}
```

<br>

Armazena a senha do usuário que irá conectar ao banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$password` | `string` | A senha do usuário. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setOptions()

```php
public function setOptions(array $options): self
{
    $this->options = $options;
    return $this;
}
```

<br>

Armazena opções adicionais da classe PDO.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$options` | `array` | Opções da classe PDO. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### setLocation()

```php
public function setLocation(string $location): self
{
    $this->location = $location;
    return $this;
}
```

<br>

Armazena o caminho onde o arquivo do banco de dados está (usado em bancos de dados como SQLite).

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$location` | `string` | O caminho onde o arquivo do banco de dados. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### connect()

```php
abstract public function connect(): self;
```

<br>

Define que o método `connect()` é obrigatório e deve ser definido nas classes de drivers de banco de dados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### disconnect()

```php
public function disconnect(): self
{
    $this->pdo = null;
    $this->connected = false;

    return $this;
}
```

<br>

Desconecta do banco de dados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### begin()

```php
public function begin(): self
{
    $this->isConnected();

    if (!$this->pdo->inTransaction()) {
        $this->pdo->beginTransaction();
    }

    return $this;
}
```

<br>

Abre uma transação apenas se já não houver uma transação aberta. Permitindo que a query seja preparada e testada antes de ser definitivamente executada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________




### cancel()

```php
public function cancel(): self
{
    $this->isConnected();
    $this->pdo->rollBack();

    return $this;
}
```

<br>

Cancela uma transação iniciada pelo método `begin()`, interrompendo a execução sem alterar o banco de dados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### commit()

```php
public function commit(): self
{
    $this->isConnected();
    $this->pdo->commit();

    return $this;
}
```

<br>

Efetiva uma transação iniciada pelo método `begin()`.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### query()

```php
public function query(string $queryString, int|null|string $label = null): self
{
    $this->isConnected();

    $this->queryChain[] = function () use ($queryString, $label) {

        $pdoTypes = [
            'string' => \PDO::PARAM_STR,
            'int' => \PDO::PARAM_INT,
            'float' => \PDO::PARAM_STR,
            'bool' => \PDO::PARAM_BOOL,
            'null' => \PDO::PARAM_NULL,
            'resource' => \PDO::PARAM_LOB,
        ];

        try {
            $pdo = $this->pdo->prepare(
                preg_replace('/[\t\n]+/u', ' ', trim($queryString))
            );

            foreach ($this->bind as $key => &$value) {
                $type = Tools::typeOf($value);

                if (isset($pdoTypes[$type])) {
                    $pdo->bindParam($key, $value, $pdoTypes[$type]);

                } elseif (empty($value) && !in_array($value, [0, 0.0, '0'], true)) {
                    $pdo->bindParam($key, $value, \PDO::PARAM_NULL);
                    $value = null;

                } else {
                    throw new Exception(
                        Message::get('DATABASE_BIND_PARAMETER_TYPE'),
                        [
                            $type,
                            'string, int, float, bool, null e resource'
                        ]
                    );
                }
            }
            unset($value);

            if ($pdo->execute($this->bind)) {
                $result = $this->processResult($pdo);

                $this->setResult($result, $label);
            }

        } catch (\PDOException $e) {
            $this->filterPdoExceptionMessage($e);
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Realiza uma *query* SQL no banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$queryString` | `string` | A *query* SQL. |
  | `$label` | `int` `null` `string` | Um rótulo que identifica a *query*, permitindo que seu resultado seja armazenado e recuperado posteriormente. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.

<br>

- **EXPLICAÇÃO**:

  - Prepara a consulta, deixando-a pronta para receber possíveis *bindParams*.
  
    - A *querystring* é limpa, ajustando espaços vazios, quebras de linha e tabulações que possam atrapalhar a preparação.

  - Define os *bindParams* (se existirem), definindo os tipos de parâmetros aceitos pelo método `bindParam()` da classe **PDO** e aplicando para cada tipo de valor.

    - Se o tipo não estiver definido em `$pdoTypes`, testa se o valor é vazio ou zero, salvando-o como `null`.

    - Se o valor não for do tipo permitido, uma exceção é lançada.

    - **NOTA**: o tipo `float` não possui um parâmetro específico, sendo tratado pelo **PDO** como uma *string* **`PDO::PARAM_STR`**.

  - Executa a consulta que, não retornando erro nem `false`, tem o seu resultado processado e salvo.





<br><br>________________





### bind()

```php
public function bind(array|int|string $bind, float|int|null|string $value = null): self
{
    $this->isConnected();

    if (!is_array($bind)) {
        $bind = [$bind => $value];
    }

    foreach ($bind as $key => $value) {
        $this->bind[$key] = $value;
    }

    return $this;
}
```

<br>

Armazena dados que serão vinculados (*bind*) aos parâmetros da *query* SQL.

Os valores vinculados são usados posteriormente durante a execução da *query*, para substituir as *flags* informadas na string da consulta (exemplo: `:username`, `:id`, etc).

É possível definir múltiplos vínculos passando um *array*, ou definir um vínculo único informando o nome do parâmetro e o valor.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$bind` | `array` `int` `string` | A flag que identifica o valor na *query*. |
  | `$value` | `int` `null` `string` | O valor que será associado. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.

<br>

- **EXPLICAÇÃO**:

  - O usuário pode usar o método de duas formas os dois parâmetros
  
    - **Com 2 parâmetros:** O primeiro sendo o nome da *flag* e o segundo o valor associado
    
    - **Com apenas 1 parâmetro:** Sendo uma *array* contendo cada chave com o nome da flag e o valor sendo o valor associado.

  - Os dados passados são armazenados na propriedade `$bind`.





<br><br>________________





### clearBind()

```php
public function clearBind(): self
{
    $this->bind = [];

    return $this;
}
```

<br>

Limpa a propriedade **`$bind`**.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.





<br><br>________________





### throwError()

```php
private function throwError(): void
{
    $this->displayError = true;

    if (Exception::hasFlags($this->failMessage[0])) {
        throw new Exception(
            $this->failMessage, $this->messageFlagValues, $this->additionalData
        );
    }
    
    throw new Exception(
        $this->failMessage, $this->additionalData
    );
}
```

<br>

Lança uma exceção que pode ser capturada pela classe **Exception** do framework.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### onError()

```php
public function onError(array|string $message, int|string $code, array $additionalData = []): self
{
    $this->errorChain[] = function () use ($message, $code, $additionalData) {
        if (Tools::typeOf($message) !== 'array') {
            $message = [$message];
        }
        
        $this->additionalData = $additionalData;
        $this->failMessage = [array_shift($message), $code];
        $this->messageFlagValues = $message ?? [];
    };

    return $this;
}
```

<br>

Cria uma mensagem personalizada para quando uma exceção **\PDOException** ocorrer.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$message` | `array` `string` | A mensagem de erro personalizada. |
  | `$code` | `int` `string` | O código, ou trecho da mensagem vinda do **\PDOException** informar. |
  | `$additionalData` | `array` | Dados adicionais que serão repassados ao `catch` do **Exception** do framework. |

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.

<br>

- **EXPLICAÇÃO**:

  - A mensagem só será mostrada se o código informado em **`$code`** coincidir com um código de erro do PDO ou do driver de banco de dados), ou com algum termo contido na mensagem de erro vinda do **\PDOException**.

  - **Exemplo:**
    Se o usuário tentar adicionar um valor que já existe em uma coluna **UNIQUE** de uma tabela do *MySQL*, o **\PDOException** irá retornar uma propriedade **`$e->errorInfo`** contendo os seguintes valores:

    ```php
    [
        0 => '23000',                             // SQLSTATE (categoria do erro)
        1 => 1062,                                // Código específico do driver (MySQL)
        2 => "Duplicate entry 'valor' for key ..."// Mensagem descritiva
    ]
    ```

  - Neste caso, pode-se utilizar o método `onError()` para criar uma mensagem personalizada baseando-se no erro SQLSTATE, no código específico do driver ou em qualquer parte da mensagem de erro:

    **Exemplo:**
    ```php
    $db->onError('O valor informado já existe.', 23000);
    // ou
    $db->onError('O valor informado já existe.', 1062);
    // ou
    $db->onError('O valor informado já existe.', 'Duplicate entry');
    ```

  - Ou seja, o valor informado no parâmetro $code é que será crucial para a identificação de qual mensagem de erro personalizada será mostrada.






<br><br>________________





### submit()

```php
public function submit(): self
{
    $this->isConnected();

    foreach ($this->queryChain as $key => $function) {
        $function();
        unset($this->queryChain[$key]);
    }

    $this->errorChain = [];

    return $this;
}
```

<br>

Executa toda a cadeia de consultas armazenada na propriedade `$queryChain`.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto do driver do banco de dados onde a `trait` foi importada.

<br>

- **IMPORTANTE**:

  - Caso uma transação tenha sido iniciada por meio do método `begin()`, será necessário executar o método `commit()` após o `submit()` para efetivar as alterações realizadas na transação.

    - Alternativamente, pode-se utilizar o método `cancel()` caso se deseje reverter as alterações realizadas.

  - Isso se deve pois o método `submit()` **não finaliza transações**. Ele apenas executa as *queries* armazenadas, mantendo a transação aberta até que seja finalizada explicitamente com `commit()` ou `cancel()`.





<br><br>________________





### getResult()

```php
public function getResult(int|null|string $label = null): array
{
    $this->isConnected();

    if ($label === null) {
        return $this->lastResult;
    }

    if (!isset($this->namedResult[$label])) {
        throw new Exception(
            Message::get('DATABASE_RESULT_DOESNT_EXIST'),
            [$label]
        );
    }

    return $this->namedResult[$label];
}
```

<br>

Recupera o resultado de uma *query*, podendo ser uma *query* nomeada ou a última que foi executada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$label` | `int` `null` `string` | O rótulo de uma *query* nomeada. |

<br>

- **RETORNO**:

  Retorna um *array* contendo dados referentes à consulta e o seu resultado.





<br><br>________________





### getLastId()

```php
public function getLastId(int|null|string $label = null): int
{
    $this->isConnected();

    if ($label === null) {
        return $this->lastResult['lastId'] ?? -1;
    }

    return $this->namedResult[$label]['lastId'] ?? -1;
}
```

<br>

Retorna o último ID de uma inserção de dados (funciona apenas para *queries* **INSERT INTO** e para tabelas com **AUTO INCREMENT**).

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$label` | `int` `null` `string` | O rótulo de uma *query* nomeada. |

<br>

- **RETORNO**:

  Retorna um inteiro com o número do último ID inserido.





<br><br>________________





### hasResult()

```php
public function hasResult(int|null|string $label = null): bool
{
    $this->isConnected();

    if ($label === null) {
        return !empty($this->lastResult) && ($this->lastResult['found'] ?? false);
    }

    return isset($this->namedResult[$label]['found']) && $this->namedResult[$label]['found'];
}
```

<br>

Retorna se uma consulta trouxe resultados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$label` | `int` `null` `string` | O rótulo de uma *query* nomeada. |

<br>

- **RETORNO**:

  Retorna `true` se houve resultados ou `false` caso não.





<br><br>________________





### establishConnection()

```php
private function establishConnection(\PDO $pdo): void
{
    try {
        foreach ($this->requiredProperties as $property) {
            if ($this->$property === '') {
                throw new Exception(
                    Message::get('DATABASE_MISSING_REQUIRED_PROPERTY'),
                    [$property]
                );
            }
        }

        $this->pdo = $pdo;

        $this->pdo->setAttribute(\PDO::ATTR_ERRMODE, \PDO::ERRMODE_EXCEPTION);
        $this->pdo->setAttribute(\PDO::ATTR_EMULATE_PREPARES, false);

        $this->connected = true;

    } catch (\PDOException $e) {
        $this->filterPdoExceptionMessage($e);
        $this->throwError();
    }
}
```

<br>

Estabelece uma conexão com um banco de dados conforme o objeto da classe **PDO** recebido.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$pdo` | `PDO` | Um objeto da classe **PDO** contendo as configurações para conexão com o banco de dados. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setResult()

```php
private function setResult(array $result, int|null|string $label): void
{
    $result = [
        'label' => $label,
        'data' => $result['data'] ?? [],
        'found' => (bool)($result['found'] ?? null),
        'affectedRows' => (int)($result['affectedRows'] ?? -1),
        'lastId' => (int)$result['lastId'] ?? -1,
    ];

    if ($label === null) {
        $this->lastResult = $result;
    } else {
        $this->namedResult[$label] = $result;
    }
}
```

<br>

Armazena os dados do resultado de uma *query*.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$result` | `array` | *Array* com os dados do processamento realizado pelo método `processResult()` . |
  | `$label` | `int` `null` `string` | O rótulo de uma *query* nomeada. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **FORMATO DO RESULTADO**:

  Após a execução de qualquer query, são armazenados os seguintes dados:

  | Dado | Tipo | Descrição |
  | --- | --- | --- |
  | `label` | `string` | O rótulo da *query*. Retorna `null` caso não haja rótulo definido. |
  | `data` | `array` | Os dados recebidos do banco de dados após um **`SELECT`**. Outros comandos retornam um *array* vazio. |
  | `found` | `bool` | Armazena `true` quando um **`SELECT`** encontra dados e `false` quando não encontra. Outros comandos retornam sempre `null`. |
  | `affectedRows` | `int` | Armazena a quantidade de linhas afetadas após um **`UPDATE`**. Outros comandos retornam sempre `-1`. |
  | `lastId` | `int` | Armazena o último ID após um **`INSERT INTO`**, desde que a tabela tenha uma coluna com **`AUTO INCREMENT`** ativo. Outros comandos retornam sempre `-1`. |

<br>

- **EXPLICAÇÃO**:

  - *Queries* nomeadas ficam armazenadas na propriedade `$namedResult`, em *array* associativa com a chave sendo o nome do rótulo e seus respectivos valores.

  - *Queries* sem nome ficam armazenadas na propriedade `$lastResult` e os dados são sempre sobrepostos caso novas *queries* não nomeadas sejam executadas.





<br><br>________________





### isConnected()

```php
private function isConnected(): void
{
    if (!$this->connected) {
        throw new Exception(
            Message::get('DATABASE_DISCONNECTED'),
        );
    }
}
```

<br>

Método interno responsável por validar se há uma conexão ativa com o banco de dados.

Deve ser chamado antes da execução de métodos que dependem da conexão para garantir seu funcionamento adequado.

Caso a conexão ainda não tenha sido estabelecida, será lançada uma exceção.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getLastInsertId()

```php
private function getLastInsertId(): int
{
    try {
        $lastId = $this->pdo->lastInsertId();
        return $lastId == 0 ? -1 : $lastId;
    } catch (\PDOException $e) {
        return -1;
    }
}
```

<br>

Método interno responsável por retornar o último ID inserido em uma tabela.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `int` maior que zero com o último ID inserido na tabela ou `-1` caso não haja nenhum ID encontrado ou ocorra algum erro.





<br><br>________________





### processResult()

```php
private function processResult(\PDOStatement $pdo): array
{
    if ($pdo->rowCount() > 0) {
        while ($found = $pdo->fetch(\PDO::FETCH_ASSOC)) {
            $result['data'][] = $found;
        }

        $result['found'] = true;
    }

    $result['affectedRows'] = $pdo->rowCount();
    $result['lastId'] = $this->getLastInsertId();

    return $result;
}
```

<br>

Método interno que processa o resultado da *query*, fazendo um *fetch* associativo para retornar os dados do banco de dados e outras informações relevantes.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$pdo` | `PDOStatement` | O objeto PDO após o `execute()`. |

<br>

- **RETORNO**:

  Retorna uma *array* contendo dados retornados pela *query* e outras informações relevantes.

<br>

- **EXPLICAÇÃO**:

  - Caso o método `rowCount()` retorne que uma ou mais linhas foram encontradas, armazena o resultado em uma chave `data`. Este trecho basicamente só funciona para comandos **`SELECT`**.

  - Armazena a quantidade de linhas encontradas e o último ID.





<br><br>________________





### resolveDatabaseConfig()

```php
private function resolveDatabaseConfig(?string $dbConfigName = null): array
{
    if ($dbConfigName === null || !file_exists($this->configFile)) {
        return [];
    }

    $configData = require $this->configFile;

    if (!isset($configData[$dbConfigName])) {
        throw new Exception(
            Message::get('DATABASE_CONFIG_DOESNT_EXIST'),
            [$dbConfigName]
        );
    }

    $config = $configData[$dbConfigName];

    foreach ($this->requiredConfigKeys as $property) {
        if (!array_key_exists($property, $config)) {
            throw new Exception(
                Message::get('DATABASE_CONFIG_MISSING_REQUIRED_PROPERTY'),
                [$dbConfigName, $property]
            );
        }
    }

    return $config;
}
```

<br>

Método interno que verifica a configuração recebida do arquivo `/app/config/database.php`.

Este arquivo de configuração possui características que precisam ser cumpridas, a depender do driver de banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$dbConfigName` | `null` `string` | O chave que identifica a configuração no `/app/config/database.php`. |

<br>

- **RETORNO**:

  Retorna uma *array* vazia (caso nenhum nome seja informado) ou uma *array* contendo dados da configuração para conexão com o banco de dados.

<br>

- **EXPLICAÇÃO**:

  - Verifica se o nome de identificação foi informado ou se arquivo de configuração existe.

  - Testa se o nome de identificação existe, lançando uma exceção em caso negativo.

  - Para cada dado, é verificado se todas as propriedades requeridas foram informadas, lançando uma exceção caso falte alguma.





<br><br>________________





### filterPdoExceptionMessage()

```php
private function filterPdoExceptionMessage(\PDOException $e): void
{
    $info = $e->errorInfo ?? [];
    $sqlstateErrorCode = $e->getCode();
    $driverErrorCode = $info[1] ?? null;
    $constraintErrorCode = $info[2] ?? $e->getMessage();

    if (empty($this->errorChain)) {
        $message = preg_replace('/[\t\n]+/u', ' ', trim($e->getMessage()));
        $message = str_replace('%', '%%', $message);
        $this->failMessage = [$message, $e->getCode()];
        
        return;
    }

    foreach ($this->errorChain as $key => $function) {
        $function();
        unset($this->errorChain[$key]);

        $message = $this->failMessage[0];
        $code = $this->failMessage[1];

        if (
            $sqlstateErrorCode == $code ||
            $driverErrorCode == $code ||
            ($code && is_string($constraintErrorCode) && strpos($constraintErrorCode, (string)$code) !== false)
        ) {
            return;
        }

        $message = preg_replace('/[\t\n]+/u', ' ', trim($e->getMessage()));
        $message = str_replace('%', '%%', $message);
        $this->failMessage = [$message, $e->getCode()];
    }
}
```

<br>

Limpa a mensagem de exceção do **PDO**, ajustando espaços vazios, quebras de linha e tabulações além de duplicar os caracteres `%` para evitar incompatibilidade com *flags* de substituição.

Além disso, filtra o a exceção do **PDO** para, caso uma mensagem personalizada tenha sido definida via `onError()`, detecte o código de erro ou nome de constraint para exibir a mensagem personalizada ao invés da mensagem padrão do **PDO**.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$e` | `\PDOException` | O objeto **PDOException** contendo a mensagem e outros dados da exceção. |

<br>

- **RETORNO**:

  Retorna uma *string* com a mensagem limpa ou, se for o caso, a mensagem personalizada.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)