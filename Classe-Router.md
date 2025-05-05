![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Router`

Localizado em `galastri/core/Router.php`.

A classe **Router** é responsável por:

- Processar a URL da requisição, dividindo-a em suas partes fundamentais (`nodes`, `endpoints`, `parameters` e `querystrings`).

- Percorrer o arquivo de configuração de rotas em busca das chaves que correspondam às partes da URL, determinando qual *controller* e método devem ser executados.

- Percorrer pelo arquivo de configuração de rota em busca das chaves que correspondam às partes da URL, definindo a classe *controller* e o método a ser executado.

- Armazenar as configurações de rota, de `nodes` e de `endpoints`.





<br><hr><br>





## Constantes

```php
private const APP_CONFIG_FILE_ROUTES = PROJECT_DIR.'/app/config/routes.php';
```

<br>

| Nome | Descrição |
| --- | --- |
| **`APP_CONFIG_FILE_ROUTES`** | Armazena o caminho do arquivo de configuração de rotas. |





<br><hr><br>





## Propriedades

```php
private static string $rootDir;
private static array $routeData;
private static array $urlParts;
private static string $nodeName = '';
private static string $controllerName = '';
private static array $controllerNamespace = ['app', 'controllers'];
private static array $dynamicNodes = [];
private static string $methodName = 'main';
private static bool $isValidRoute = true;
private static bool $removedIndexFromNamespace = false;
private static array $parameters = [];
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$rootDir`** |  `string` | Armazena a pasta raiz onde o framework está em relação à pasta pública. |
| **`$routeData`** |  `array` | Armazena os valores de cada `node` ou `endpoint` conforme o framework for percorrendo a rota. |
| **`$urlParts`** |  `array` | Armazena as partes da URL (as que são divididas por `/`). |
| **`$nodeName`** |  `string` | Armazena o nome atual do `node` que está sendo processado para ser informado em mensagens de erro. |
| **`$controllerName`** |  `string` | Armazena o nome da classe *controller*. |
| **`$controllerNamespace`** |  `array` | Armazena o *namespace* que leva até o *controller*. |
| **`$dynamicNodes`** |  `array` | Armazena os valores de `nodes` dinâmicos. |
| **`$methodName`** |  `string` | Armazena o nome do método da classe *controller* que será executado. |
| **`$isValidRoute`** |  `bool` | Identifica se a rota leva à um caminho considerado inválido. |
| **`$removedIndexFromNamespace`** |  `bool` | Identifica que a classe `Index` foi removida do *namespace* que leva até o *controller*. |
| **`$parameters`** |  `array` | Armazena os valores dos parâmetros do `endpoint`. |





<br><hr><br>





## Métodos


### __construct()

```php
private function __construct() {}
```

<br>

A classe **Router** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    self::$routeData = Config::importConfig(self::APP_CONFIG_FILE_ROUTES);

    self::configureRootDir();
    self::setUrlParts();
    self::resolveNodes();
    self::configureNodeProperties();
    self::resolveEndpoints();
    self::resolveParameters();
}

```

<br>

Inicia o processo de roteamento, chamando vários métodos para configurar e resolver as partes da URL.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### configureRootDir()

```php
private static function configureRootDir(): void
{
    $rootDir = array_key_first(self::$routeData);
    
    if (preg_match('/^\/(?:[\p{L}\p{N}_-]+\/?)*[\p{L}\p{N}_-]+$|^\/$/u', $rootDir)) {
        self::$rootDir = $rootDir;
    } else {
        throw new Exception(
            Message::get("ROUTER_INVALID_URL_ROOT"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $rootDir,
            ]
        );
    }
}
```

<br>

Define o valor de `rootDir`, lançando uma exceção caso o valor seja inválido.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setUrlParts()

```php
private static function setUrlParts(): void
{
    $requestUri = self::removePrefixOnce($_SERVER['REQUEST_URI'], self::$rootDir);
    $urlSplit = explode('?', $requestUri);

    $querystring = $urlSplit[1] ?? [];
    $parts = $urlSplit[0] ?? [];

    $urlParts = [''];

    foreach (explode('/', $parts) as $partValue) {
        if (!is_null($partValue) && $partValue !== '') {
            $urlParts[] = $partValue;
        }
    }

    self::$urlParts = $urlParts;
}
```

<br>

Divide a URL em suas partes fundamentais e armazena em um array.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - A URL é dividida em partes. Por exemplo, na URL **www.dominio.com/produtos/listar**, as partes são divididas pelo caractere `/`, ou seja, as partes são `produtos` e `listar`.

    **Observação**: O domínio é ignorado.





<br><br>________________





### resolveNodes()

```php
private static function resolveNodes(): void
{
    $found = false;

    foreach (self::$urlParts as $partValue) {

        if (array_key_exists('/'.$partValue, self::$routeData)) {
            $found = true;

            self::$routeData = self::$routeData['/'.$partValue];
            self::$nodeName = '/'.$partValue;

            self::processNodeData($partValue);
            break;
        }

        if (!$found) {
            foreach (self::$routeData as $key => $routeData) {
                if ('@'.$partValue == $key) {
                    $found = true;
                    break 2;
                }
            }
        }

        if (!$found) {
            foreach (self::$routeData as $key => $routeData) {
                if (strpos($key, '/?') === 0) {
                    $found = true;

                    self::$routeData = $routeData;
                    self::$nodeName = $key;

                    self::$dynamicNodes = [ltrim($key, '/?') => $partValue];

                    self::processNodeData($key);
                    break 2;
                }
            }
        }
    }
}
```

<br>

Percorre a URL, verificando se as partes dela correspondem a um `node` configurado.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - O método percorre por cada parte da URL, verificando se existem índices que correspondam a um `node`.

    **Exemplo**

    Dada a URL:
    **www.dominio.com/produtos/listar**

    O método irá buscar se existe algum `node` chamado `/produtos`. Ao encontrar, então prossegue para ver se há um `node` `/listar`.

  - Caso não seja encontrado um `node` estático, verifica-se se há um `endpoint` que coincida com a parte buscada (iniciados por `@`).

  - Caso não seja encontrado, então verifica-se se há um `node` dinâmico (iniciados por `/?`).

  - Remove o termo `Index` do armazenamento dos *namespaces* caso sejam encontrados um ou mais *controllers*.





<br><br>________________





### processNodeData()

```php
private static function processNodeData(string $className): void
{
    array_shift(self::$urlParts);

    self::configureRouteProperties();
    self::resolveNamespace($className);
    self::resolveNodes();
}
```

<br>

Processa os dados do `node` encontrado e resolve as propriedades de configuração do contexto da rota.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$className`** | `string` | O nome do `node` encontrado que será armazenado como sendo o nome da classe *controller*. |

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Os parâmetros de rota são armazenados caso existirem.

  - Caso o parâmetro de rota `namespace` estiver configurado na rota, então todos os valores armazenados na propriedade **`self::$controllerNamespace`** devem ser substituídos pelo valor de `namespace`.

  - O método é chamado novamente para prosseguir verificando as próximas partes da URL.





<br><br>________________





### configureRouteProperties()

```php
private static function configureRouteProperties(): void
{
    self::setConfigIfExists('displayErrors', false);
    self::setConfigIfExists('stopOnWarnings', true);
    self::setConfigIfExists('useErrorHandler', true);
    self::setConfigIfExists('showTrace', false);
    self::setConfigIfExists('performanceAnalysis', false);
    self::setConfigIfExists('createLogsOnError', true);

    self::setConfigIfExists('projectName');
    self::setConfigIfExists('title');
    self::setConfigIfExists('output');
    self::setConfigIfExists('timezone');
    self::setConfigIfExists('offline');
    self::setConfigIfExists('offlineRedirect');
    self::setConfigIfExists('offlineMessage');
    self::setConfigIfExists('authTag');
    self::setConfigIfExists('authFailRedirect');
    self::setConfigIfExists('authFailMessage');
    self::setConfigIfExists('notFoundRedirect');
    self::setConfigIfExists('notFoundMessage');
    self::setConfigIfExists('forceRedirectTo');

    try {
        self::setConfigIfExists('namespace');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_NAMESPACE"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }

    self::setConfigIfExists('browserCache');

    try {
        self::setConfigIfExists('templateFile');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_TEMPLATE_FILE"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }

    try {
        self::setConfigIfExists('viewFolder');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_VIEW_FOLDER"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }

    try {
        self::setConfigIfExists('fileFolder');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_VIEW_FILE"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }

    self::setConfigIfExists('isDownloadableFile');
    self::setConfigIfExists('allowedFileExtensions');
    self::setConfigIfExists('permissionFailMessage');
    self::setConfigIfExists('validateMimeType');
}
```

<br>

Aplica os valores de configuração do contexto `route` encontrados no caminho da rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### configureNodeProperties()

```php 
private static function configureNodeProperties(): void
{
    if(self::setConfigIfExists('controller')) {
        self::$controllerName = self::$routeData['controller'];
        
        array_pop(self::$controllerNamespace);

        self::$controllerNamespace[] = self::$routeData['controller'];
    }
}
```

<br>

Aplica os valores de configuração do contexto `node` encontrados no caminho da rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### configureEndpointProperties()

```php 
private static function configureEndpointProperties(): void
{
    self::setConfigIfExists('method');

    if (isset(self::$routeData['httpMethod'])) {
        $httpMethod = [];

        foreach(self::$routeData['httpMethod'] as $type => $method) {
            $httpMethod[mb_strtolower($type)] = ltrim($method, '@');
        }

        Config::set('httpMethod', $httpMethod);
    }

    try {
        self::setConfigIfExists('parameters');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_ENDPOINT_PARAMETERS"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }

    try {
        self::setConfigIfExists('viewFile');
    } catch (Exception $e) {
        throw new Exception(
            Message::get("ROUTER_INVALID_VIEW_FILE"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                $e->getData('testedValue'),
            ]
        );
    }
}
```

Aplica os valores de configuração do contexto `endpoint` encontrados no caminho da rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### resolveEndpoints()

```php 
private static function resolveEndpoints(): void
{
    if (Config::get('output') !== 'file' && count(preg_grep('/^@main(:|$)/', array_keys(self::$routeData))) == 0) {
        throw new Exception(
            Message::get("ROUTER_MAIN_METHOD_NOT_FOUND"),
            [
                str_replace(PROJECT_DIR.'/', '', self::APP_CONFIG_FILE_ROUTES),
                self::$nodeName,
            ]
        );
    }

    $methodName = 'main';

    foreach (self::$routeData as $key => $routeData) {
        if (strpos($key, '@') === 0) {
            $endpointMethodName = ltrim($key, '@');
            $urlPartAsMethod = self::$urlParts[0] ?? 'main';

            if ($urlPartAsMethod == $endpointMethodName) {
                array_shift(self::$urlParts);
                
                $methodName = $endpointMethodName;
                break;
            }
        }
    }

    self::$routeData = self::$routeData['@'.$methodName];
    self::configureRouteProperties();

    self::$methodName = Tools::toCamelCase($methodName);
    self::configureEndpointProperties();
}
```

<br>

Determina o método da *controller* que será executado.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getInvalidValues()

```php 
private static function resolveParameters(): void
{
    $parametersValues = array_values(array_filter(explode('/', Config::get('parameters'))));

    if (count(self::$urlParts) > 0 && count($parametersValues) <= 0) {
        self::$isValidRoute = false;
    }

    foreach ($parametersValues as $parameterId) {
        if (strpos($parameterId, '?') !== 0 && count(self::$urlParts) <= 0) {
            self::$isValidRoute = false;
        }

        self::$parameters[ltrim($parameterId, '?')] = array_shift(self::$urlParts);
    }
}
```

<br>

Determina os parâmetros do `endpoint`, definindo que a rota é inválida, caso haja uma quantidade de partes da URL diferente da quantidade de parâmetros obrigatórios.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### resolveNamespace()

```php 
private static function resolveNamespace(string $partValue): void
{
    if (isset(self::$routeData['namespace'])) {
        self::$controllerNamespace = array_filter(explode('\\', self::$routeData['namespace']));
    }

    if (!self::$removedIndexFromNamespace && count(self::$controllerNamespace) > 2) {
        self::$removedIndexFromNamespace = true;

        self::$controllerNamespace = array_filter(self::$controllerNamespace, function($value) {
            return $value !== 'Index';
        });
    }

    self::$controllerName = $partValue === '' ? 'Index' : Tools::toPascalCase($partValue);

    self::$controllerNamespace[] = self::$controllerName;
}
```

<br>

Resolve o *namespace* da *controller* e remove o termo `Index` do *namespace*, se necessário.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$partValue`** | `string` | O valor da parte da URL ou o identificador do `node` dinâmico. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### removePrefixOnce()

```php 
private static function removePrefixOnce(string $string, string $prefix): string
{
    if (str_starts_with($string, $prefix) && (strlen($string) === strlen($prefix) || $string[strlen($prefix)] === '/')) {
        return substr($string, strlen($prefix));
    }

    return $string;
}
```

Remove uma  *`string`*  do começo de outra string. Ao contrário de um `ltrim()`, a substring é removida apenas uma vez.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$string`** | `string` | A  *`string`*  que será processada. |
  | **`$prefix`** | `string` | A  *`string`*  que será removida do começo da `$string`. |

<br>

- **RETORNO**:

  Retorna uma `string` sem o prefixo que estava no começo da  *`string`*  informada.





<br><br>________________





### setConfigIfExists()

```php 
private static function setConfigIfExists(string $configName /*, [1]*/): bool
{
    if (isset(self::$routeData[$configName])) {
        Config::set($configName, self::$routeData[$configName]);
        return true;
    }
    
    if (isset(func_get_args()[1]) && Config::notExists($configName)) {
        Config::set($configName, func_get_args()[1]);
        return true;
    }

    return false;
}
```

<br>

Aplica o valor de uma configuração caso ela exista na rota do arquivo de configuração de rota.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$configName`** | `string` | O nome da configuração. |
  | **`func_get_args()[1]`** | `mixed` | Parâmetro oculto. Permite adicionar um valor padrão caso a configuração não exista. |

<br>

- **RETORNO**:

  Retorna `true` caso a configuração tenha sido definida ou `false` caso não.





<br><br>________________





### getUrlParts()

```php 
public static function getUrlParts(): array
{
    return self::$urlParts;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo as partes da URL.





<br><br>________________





### getControllerName()

```php 
public static function getControllerName(): string
{
    return self::$controllerName;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome da classe *controller* encontrada.





<br><br>________________





### getControllerNamespace()

```php 
public static function getControllerNamespace(): string
{
    return self::$controllerName;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o caminho do *namespace* até à classe *controller*.





<br><br>________________





### getDynamicNodeValues()

```php 
public static function getDynamicNodeValues(): array
{
    return self::$dynamicNodes;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os `nodes` dinâmicos e seus respectivos valores.





<br><br>________________





### getDynamicNode()

```php 
public static function getDynamicNode(string $key): string
{
    return self::$dynamicNodes[$key];
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$key`** | `string` | O nome do nó dinâmico. |

<br>

- **RETORNO**:

  Retorna um `string` contendo os valor do `node` dinâmico.





<br><br>________________





### getMethodName()

```php 
public static function getMethodName(): string
{
    return self::$methodName;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do método da classe *controller* a ser chamado.





<br><br>________________





### isValidRoute()

```php 
public static function isValidRoute(): bool
{
    return self::$isValidRoute;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `false` se a rota é válida ou `true` se for inválida.





<br><br>________________





### getParameterValues()

```php 
public static function getParameterValues(): array
{
    return self::$parameters;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os parâmetros do `endpoint` e seus respectivos valores.





<br><br>________________





### getParameter()

```php 
public static function getParameter(string $key): string
{
    return self::$parameters[$key];
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$key`** | `string` | O nome do parâmetro. |

<br>

- **RETORNO**:

  Retorna um `string` contendo o valor do parâmetro do `endpoint`.





<br><br>________________





### getRootDir()

```php 
public static function getRootDir(): string
{
    return self::$rootDir;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `string` contendo o valor do parâmetro do `endpoint`.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
