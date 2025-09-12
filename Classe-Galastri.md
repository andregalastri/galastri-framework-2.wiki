![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Galastri`

Localizado em `galastri/core/Galastri.php`.

- A classe **Galastri** é responsável por unir todas as demais classes, módulos, extensões, etc.

- Ele verifica o resultado retornado pela classe **Router**, aplica as configurações conforme o necessário, executa o método da classe *controller* quando necessário e repassa os dados para um dos formatos de saída.





<br><hr><br>





## Constantes

```php
private const MODULE_CONTROLLER = 'galastri\modules\Controller';
private const OUTPUT_NAMESPACE = 'galastri\core\output';
```

<br>

| Nome | Descrição |
| --- | --- |
| **`MODULE_CONTROLLER`** | Define o namespace da classe pai **Controller** que contém os métodos para processamento e retorno dos dados. |
| **`OUTPUT_NAMESPACE`** | O namespace padrão dos formatos de saída. É necessário pois o termo *use* não funciona para classes importadas dinamicamente, o que é o caso das classes de formato de saída. |





<br><hr><br>





## Propriedades

```php
private static string $controllerNamespace = '';
private static string $controllerMethodName = '';
private static string $controllerHttpMethodName = '';

private static bool $controllerExists = true;
private static bool $controllerMethodExists = true;

private static string $output;
private static ?object $controller = null;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$controllerNamespace`** | `string` | Armazena o *namespace* da *controller*, conforme definido pela rota. |
| **`$controllerMethodName`** | `string` | O método que será executado da *controller*, conforme definido pela rota. |
| **`$controllerHttpMethodName`** | `string` | O método de requisição HTTP que será executado da *controller*, caso definido na rota. |
| **`$controllerExists`** | `bool` | Armazena se a classe *controller* existe ou não. |
| **`$controllerMethodExists`** | `bool` | Armazena se o método existe na classe *controller*. |
| **`$output`** | `string` | Armazena o nome do formato de saída. |
| **`$controller`** | `null` `object` | Armazena um objeto da classe **Controller**. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **Galastri** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    Config::run();
    Router::run();

    self::setTimezone();
    self::setOutputClass();
    self::checkForceRedirectTo();
    self::checkOffline();
    self::isValidRoute();
    self::checkAuthentication();
    self::setControllerNamespace();
    self::setMethodName();
    self::setHttpMethodName();

    if (self::controllerExists()) {
        self::executeController();
    }

    self::executeOutput();
}
```

<br>

Método principal responsável por iniciar e coordenar a execução do framework. Ele reúne as classes e configurações necessárias, realizando validações e verificações para garantir que a execução ocorra corretamente.

Caso haja alguma inconsistência, o método pode redirecionar a execução ou exibir mensagens de erro apropriadas.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  A execução segue uma sequência lógica:

  **a.)** Carregamento de configurações e rotas: As classes **Config** e **Router** são inicializadas.

  **b.)** Definição do fluxo de execução: São realizadas verificações como `checkForceRedirectTo()`, `checkOffline()` e `isValidRoute()`, garantindo que a requisição pode prosseguir.

  **c.)** Autenticação e controle de acesso: O método `checkAuthentication()` verifica se o usuário está autenticado para acessar a rota.

  **d.)** Determinação do controlador e do método: O *namespace* e os métodos do controller são definidos (`setControllerNamespace()`, `setMethodName()`, `setHttpMethodName()`).

  **e.)** Execução do controlador e da saída: Se um *controller* válido existir, ele será executado, e o framework finalizará com `executeOutput()`.





<br><br>________________





### checkForceRedirectTo()

```php
private static function checkForceRedirectTo(): void
{
    $forceRedirectTo = Config::get('forceRedirectTo');

    if ($forceRedirectTo !== false && $forceRedirectTo !== '') {
        Redirect::to($forceRedirectTo);
    }
}
```

<br>

Verifica se a configuração `forceRedirectTo` está vazia. Caso não, a execução deve ser interrompida e a requisição redirecionada para o endereço especificado.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setTimezone()

```php
private static function setTimezone(): void
{
    $timezone = Config::get('timezone');

    if ($timezone !== false && $timezone !== '') {
        date_default_timezone_set($timezone);
    }
}
```

<br>

Aplica a configuração de rota `timezone` se for definida.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### checkOffline()

```php
private static function checkOffline(): void
{
    $offline = Config::get('offline');
    $offlineRedirectTo = Config::get('offlineRedirectTo');
    $offlineMessage = Config::get('offlineMessage');

    if ($offline) {

        if ($offlineRedirectTo !== '') {
            Redirect::to($offlineRedirectTo);
        }

        throw new Exception(
            $offlineMessage
        );
    }
}
```

<br>

Verifica se a aplicação está em modo offline. Caso a configuração `offline` esteja ativada (`true`), a execução é interrompida.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - **Redirecionamento:** Se `offlineRedirectTo` estiver definido, o usuário será redirecionado para o endereço configurado.
  - **Exibição de mensagem:** Caso contrário, uma exceção será lançada contendo a mensagem definida em `offlineMessage`.





<br><br>________________





### isValidRoute()
```php
private static function isValidRoute(): void
{
    if (!Router::isValidRoute() && self::$output::requiresController()) {
        self::notFound();
    }
}
```

<br>

Verifica se a rota é válida conforme as definições da classe **Router**. Caso a rota não seja válida e o formato de saída exija um *controller*, a execução é interrompida e o usuário recebe ou é redirecionado para uma página de erro de rota não encontrada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### notFound()

```php 
public static function notFound(): void
{
    $output = Config::get('output');
    $notFoundRedirectTo = Config::get('notFoundRedirectTo');
    $notFoundMessage = Config::get('notFoundMessage');

    if ($notFoundRedirectTo !== '' && $output != 'json') {
        Redirect::to($notFoundRedirectTo);
    }

    header("HTTP/1.0 404 Not Found");
    throw new Exception(
        $notFoundMessage
    );
}
```

<br>

Este método é chamado quando a execução precisa retornar um erro *404 - Not Found*. O comportamento depende das configurações definidas em **Config**:

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

    - Se `notFoundRedirectTo` estiver definido e o formato de saída não for `json`, o usuário será redirecionado para o endereço especificado.
    
    - Se não houver redirecionamento, o cabeçalho* HTTP 404 Not Found* será enviado, e uma exceção será lançada contendo a mensagem definida em `notFoundMessage`.





<br><br>________________





### checkAuthentication()

```php 
private static function checkAuthentication(): void
{
    $authTag = Config::get('authTag');
    $authFailRedirectTo = Config::get('authFailRedirectTo');
    $authFailMessage = Config::get('authFailMessage');
    $output = Config::get('output');

    if (!empty($authTag) && !Authentication::validate($authTag)) {
        if ($authFailRedirectTo !== '' && $output != 'json') {
            Redirect::to($authFailRedirectTo);
        }

        throw new Exception(
            $authFailMessage
        );
    }
}
```

<br>

Verifica se uma `authTag` foi definida. Caso sim, então é verificado se o usuário possui a autenticação necessária. Caso não, então há duas possibilidades:

    - Se `authFailRedirectTo` estiver definido e o formato de saída não for `json`, o usuário será redirecionado para o endereço especificado.
    
    - Se não houver redirecionamento, uma exceção será lançada contendo a mensagem definida em `authFailMessage`.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Verifica se uma `authTag` foi definida. Caso positivo, ele valida se o usuário possui a autenticação necessária. Se a autenticação falhar, o comportamento segue uma das seguintes abordagens:

  - Se `authFailRedirectTo` estiver definido e o formato de saída não for `json`, o usuário será redirecionado para o endereço especificado.
  
  - Se não houver redirecionamento, uma exceção será lançada com a mensagem definida em `authFailMessage`.





<br><br>________________





### setOutputClass()

```php 
private static function setOutputClass(): void
{
    $output = Tools::toPascalCase(Config::get('output'));
    $outputClass = self::OUTPUT_NAMESPACE.'\\'.$output;
    
    self::$output = $outputClass;
}
```

<br>

Define o nome da classe referente ao formato de saída, concatenado ao *namespace* padrão das classes de formato de saída.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  O *namespace* das classes de saída deve ser fornecido como uma `string`. Isso ocorre porque, no PHP, não é possível atribuir uma classe de forma dinâmica utilizando o termo *use* no início do arquivo.





<br><br>________________





### setControllerNamespace()

```php 
private static function setControllerNamespace(): void
{
    self::$controllerNamespace = implode('\\', Router::getControllerNamespace());

    if (!class_exists(self::$controllerNamespace)) {
        $controllerLocation = implode('/', Tools::deleteLastKey(Router::getControllerNamespace()));

        if (self::$output::requiresController()) {
            throw new Exception(
                Message::get("CONTROLLER_NOT_FOUND"),
                [
                    self::$controllerNamespace,
                    $controllerLocation,
                ]
            );
        }

        self::$controllerExists = false;

    } elseif (!is_subclass_of(self::$controllerNamespace, self::MODULE_CONTROLLER)) {

        throw new Exception(
            Message::get("CONTROLLER_MUST_EXTEND_MODULE"),
            [
                self::$controllerNamespace,
            ]
        );
    }
}
```

<br>

Este método define o *namespace* e a classe que será usada como *controller* da execução. Ele realiza uma série de verificações para garantir que a classe *controller* seja válida.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - **Verificação de Existência da Classe:** Caso a classe não exista e o formato de saída requeira obrigatoriamente uma classe *controller*, uma exceção será lançada. Se não for obrigatório, a propriedade `$controllerExists` será marcada como `false`.

  - **Verificação de Herança:** Se a classe *controller* existir, é verificado se ela é uma subclasse do módulo *controller* principal definido pela constante `MODULE_CONTROLLER`. Caso não seja, uma exceção será gerada.





<br><br>________________





### setMethodName()

```php 
private static function setMethodName(): void
{
    if (!self::controllerExists()) {
        self::$controllerMethodExists = false;
        return;
    }

    self::$controllerMethodName = Router::getMethodName();
    
    if(!method_exists(self::$controllerNamespace, self::$controllerMethodName)) {
    
        throw new Exception(
            Message::get("CONTROLLER_METHOD_NOT_FOUND"),
            [
                self::$controllerNamespace,
                self::$controllerMethodName.'()',
            ]
        );
    }
}
```

<br>

Este método define o nome do método da *controller* que será executado, com base na configuração da rota. Ele também realiza uma verificação para garantir que o método exista na classe *controller*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O método só será definido caso exista uma *controller*. Se a classe *controller* não existir, a propriedade `$controllerMethodExists` será configurada como `false`.

    - É importante ressaltar que isso pressupõe que a *controller* não é obrigatória para o formato de saída, pois a propriedade `$controllerExists` só é `false` quando o *controller* for opcional.

  - Caso o método não seja encontrado na *controller*, uma exceção será lançada com uma mensagem personalizada, informando o nome da classe e do método não encontrado.





<br><br>________________





### setHttpMethodName()

```php 
private static function setHttpMethodName(): void
{
    if (!self::controllerExists()) {
        return;
    }

    $httpMethodList = Config::get('httpMethod');
    $serverHttpMethod = mb_strtolower($_SERVER['REQUEST_METHOD']);

    if (!empty($httpMethodList) and array_key_exists($serverHttpMethod, $httpMethodList)) {

        self::$controllerHttpMethodName = $httpMethodList[$serverHttpMethod];
        self::$controllerHttpMethodExists = true;

        if(!method_exists(self::$controllerNamespace, self::$controllerHttpMethodName)) {
            throw new Exception(
                Message::get("CONTROLLER_METHOD_NOT_FOUND"),
                [
                    self::$controllerNamespace,
                    self::$controllerHttpMethodName.'()',
                ]
            );
        }
    }
}
```

<br>

Este método define o nome do método da *controller* que será executado com base no tipo de requisição HTTP definido na configuração da rota. Ele também realiza uma verificação para garantir que o método exista na classe *controller*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O método só será definido caso exista uma *controller*.
  
  - Se houverem métodos definidos para requisição HTTP, é verificado se a requisição atual corresponde a um destes métodos. Caso sim, então seu nome é definido.

  - Caso o método não seja encontrado na *controller*, uma exceção será lançada com uma mensagem personalizada, informando o nome da classe e do método não encontrado.





<br><br>________________





### executeController()

```php 
private static function executeController(): void
{
    self::$controller = new self::$controllerNamespace();
}
```

<br>

Cria a instância da controller (que irá executar os métodos logo que for estanciada);

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### controllerExists()

```php 
public static function controllerExists(): bool
{
    return self::$controllerExists;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna `true` caso a classe *controller* existir ou `false` caso não.





<br><br>________________





### methodExists()

```php 
public static function methodExists(): bool
{
    return self::$controllerMethodExists;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna `true` caso o método da classe *controller* existir ou `false` caso não.





<br><br>________________





### httpMethodExists()

```php 
public static function httpMethodExists(): bool
{
    return self::$controllerHttpMethodExists;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna `true` caso o método da requisição HTTP da classe *controller* existir ou `false` caso não.





<br><br>________________





### getControllerResponse()

```php 
public static function getControllerResponse(): array
{
    return self::$controller->getResponse();
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo a resposta do método da *controller*.





<br><br>________________





### getControllerFileContents()

```php 
public static function getControllerFileContents(): array
{
    return self::$controller->getFileContents();
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo o conteúdo de um arquivo gerado ou importado dinamicamente para a *controller*.





<br><br>________________





### executeOutput()

```php 
private static function executeOutput(): void
{
    self::$output::run();
}
```

<br>

Executa o método principal do formato de saída.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getControllerNamespace()

```php 
public static function getControllerNamespace(): string
{
    return self::$controllerNamespace;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o *namespace* para a *controller*.





<br><br>________________





### getControllerMethodName()

```php 
public static function getControllerMethodName(): string
{
    return self::$controllerMethodName;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do método da *controller*.





<br><br>________________





### getControllerHttpMethodName()

```php 
public static function getControllerHttpMethodName(): string
{
    return self::$controllerHttpMethodName;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do método da requisição HTTP da *controller*.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
