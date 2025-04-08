![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)





# Classe `Controller`

Localizado em `galastri/modules/Controller.php`.

- O módulo **Controller** é uma classe abstrata que serve de base para todos os controllers do framework, permitindo que o usuário desenvolva a lógica de negócios e organize suas funcionalidades em métodos de maneira estruturada.

- A classe deve ser estendida pela classe *controller* associada à rota, disponibilizando ao usuário os dados da rota bem como ferramentas para auxiliar no processamento e retorno dos dados.





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
private bool $isConstructed = false;
private array $controllerMethodData = [];
private array $controllerHttpMethodData = [];
private array $response = [];
private array $fileContents = [];
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$isConstructed`** |  `bool` | Define se a classe *controller* já foi executada uma vez. Impede que as definições do método `__contruct()` sejam executadas novamente em caso de chamadas subsequentes, assegurando que o processamento inicial ocorra apenas uma vez.  |
| **`$controllerMethodData`** |  `array` | Armazena os dados retornados pelo método da rota, associado ao `endpoint`.  |
| **`$controllerHttpMethodData`** |  `array` | Armazena os dados retornados pelo método de requisição da rota (como GET, POST, etc.). Método executado apenas quando for definido nas configurações da rota.  |
| **`$response`** |  `array` | Armazena a combinação dos dados de todos os métodos executados para serem repassados ao formato de saída.  |
| **`$fileContents`** |  `array` | Armazena os dados do arquivo que será enviado para o formato de saída **File**. A array contém três valores: **`[0]`**: O conteúdo do arquivo em formato binário ou texto. **`[1]`**: O nome do arquivo, incluindo sua extensão. **`[2]`**: O tipo MIME do arquivo (por exemplo `application/pdf`, `image/png`, etc.). |





<br><hr><br>





## Métodos

### __construct()

```php
final public function __construct()
{
    if (!$this->isConstructed) {
        
        // $this->callDoBefore();
        $this->callControllerMethod();
        $this->callHttpMethod();
        // $this->callDoAfter();
        $this->mergeReturns();

        $this->isConstructed = true;
    }
}
```

<br>

Executa os métodos na ordem adequada quando a classe *controller* é instanciada, garantindo que o fluxo de execução seja processado corretamente.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - **`$this->callControllerMethod()`**: Executa o método principal associado à rota (o método da *controller* correspondente ao `endpoint`).

  - **`$this->callHttpMethod()`**: Executa o método da controller associado ao tipo de requisição HTTP (como GET, POST, etc.), se configurado. Este método permite a personalização do comportamento dependendo do tipo de requisição.

  - **`$this->mergeReturns()`**: Combina os dados retornados pelo método da rota e pelo método de requisição HTTP (se aplicável), preparando a resposta que será repassada para o formato de saída.





<br><br>________________





### main()

```php
abstract protected function main(): array;
```

<br>

Método abstrato que deve ser implementado na *controller* herdeira. Ele será executado quando a URL acessada não corresponder a nenhum `endpoint` específico nas configurações de rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os dados que serão repassados para o formato de saída.





<br><br>________________





### callControllerMethod()

```php
private function callControllerMethod(): void
{
    $controllerMethodName = Galastri::getControllerMethodName();

    $this->controllerMethodData = $this->$controllerMethodName();
}
```

<br>

Executa o método da rota e armazena os dados retornados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### callHttpMethod()

```php
private function callHttpMethod(): void
{
    $controllerHttpMethodName = Galastri::getControllerHttpMethodName();

    if (Galastri::httpMethodExists()) {
        $this->controllerHttpMethodData = $this->$controllerHttpMethodName();
    }
}
```

<br>

Executa o método de requisição HTTP da rota, quando estiver configurado, e armazena os dados retornados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### mergeReturns()

```php
private function mergeReturns(): void
{
    $this->response = array_merge(
        $this->controllerMethodData,
        $this->controllerHttpMethodData,
        [
            'projectName' => Config::get('projectName'),
            'title' => Config::get('title'),
            'rootDir' => Router::getRootDir(),
        ]
    );
}
```

<br>

Combina o resultado de todos os métodos executados em uma única array. Também são incluídas alguns dados a mais, como o nome do projeto, título da rota e a raíz do diretório.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### setProjectName()

```php
final protected function setProjectName(string $value): void
{
    Config::set('projectName', $value);
}
```

<br>

Define o nome do projeto na configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` |O nome do projeto. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getProjectName()

```php
final protected function getProjectName(): string
{
    return Config::get('projectName');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do projeto.





<br><br>________________





### setTitle()

```php
final protected function setTitle(string $value): void
{
    Config::set('title', $value);
}
```

<br>

Define o título da rota na configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` |O título da rota. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getTitle()

```php
final protected function getTitle(): string
{
    return Config::get('projectName');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o título da rota.





<br><br>________________





### setOutput()

```php
final protected function setOutput(string $value): void
{
    Config::set('output', $value);
}
```

<br>

Define o formato de saída na configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O nome do formato de saída, podendo ser `view`, `json` ou `file`. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getOutput()

```php
final protected function getOutput(): string
{
    return Config::get('output');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do formato de saída.





<br><br>________________





### setOutput()

```php
final protected function setOutput(string $value): void
{
    Config::set('output', $value);
}
```

<br>

Define o formato de saída na configuração.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O nome do formato de saída, podendo ser `view`, `json` ou `file`. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getOutput()

```php
final protected function getOutput(): string
{
    return Config::get('output');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o nome do formato de saída.





<br><br>________________





### setTimezone()

```php
final protected function setTimezone(string $value): void
{
    Config::set('timezone', $value);
}
```

<br>

Define o fuso horário (*timezone*).

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O fuso horário em formato IANA. |

<br>

- **RETORNO**:

  Este método não retorna dados.



<br><br>________________

### getTimezone()

```php
final protected function getTimezone(): string
{
    return Config::get('timezone');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o fuso horário em formato IANA.





<br><br>________________





### setTemplateFile()

```php
final protected function setTemplateFile(string $value): void
{
    Config::set('templateFile', $value);
}
```

<br>

Define o caminho do arquivo de template que será utilizado para retornar a *view* HTML.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O caminho para o arquivo de template. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getTemplateFile()

```php
final protected function getTemplateFile(): string
{
    return Config::get('templateFile');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o caminho para o arquivo de template.





<br><br>________________





### setViewFolder()

```php
final protected function setViewFolder(string $value): void
{
    Config::set('viewFolder', $value);
}
```

<br>

Define o diretório onde os arquivos de *view* (HTML) estão localizados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O caminho para o diretório contendo as *views*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getViewFolder()

```php
final protected function getViewFolder(): string
{
    return Config::get('viewFolder');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o caminho para o diretório contendo as *views*.





<br><br>________________





### setViewFolder()

```php
final protected function setViewFolder(string $value): void
{
    Config::set('viewFolder', $value);
}
```

<br>

Define o diretório onde os arquivos de *view* (HTML) estão localizados.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O caminho para o diretório contendo as *views*. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getViewFolder()

```php
final protected function getViewFolder(): string
{
    return Config::get('viewFolder');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o caminho para o diretório contendo as *views*.





<br><br>________________





### setFileFolder()

```php
final protected function setFileFolder(string $value): void
{
    Config::set('fileFolder', $value);
}
```

<br>

Define o diretório onde os arquivos diversos estão localizados para serem exibidos pelo formato de saída `file`.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `string` | O caminho para o diretório contendo arquivos. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getFileFolder()

```php
final protected function getFileFolder(): string
{
    return Config::get('fileFolder');
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna uma `string` contendo o caminho para o diretório dos arquivos.





<br><br>________________





### setFileContents()

```php
final protected function setFileContents(string $contents, string $fileName, string $mimeType): void
{
    $this->fileContents = [$contents, $fileName, $mimeType];
}
```

<br>

Define a composição de um arquivo que será renderizado pelo formato de saída `file`.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$contents`** | `string` | O conteúdo de um arquivo. |
  | **`$fileName`** | `string` | O nome do arquivo com sua extensão. |
  | **`$mimeType`** | `string` | O tipo MIME do arquivo. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getFileContents()

```php
final public function getFileContents(): array
{
    return $this->fileContents;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os dados que compõem o arquivo.





<br><br>________________





### isDownloadableFile()

```php
final protected function isDownloadableFile(bool|null $value = null): bool
{
    if ($value == null) {
        return Config::get('isDownloadableFile');
    }

    Config::set('isDownloadableFile', $value);
}
```

<br>

Define ou retorna se o arquivo será baixável ou não.

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$value`** | `bool` `null` | O status sobre se o arquivo é ou não baixável. |

<br>

- **RETORNO**:

  Retorna um `bool` quando o parâmetro `$value` é `null`, definindo `true` se o arquivo for baixável ou `false` caso não seja.

<br>

- **EXPLICAÇÃO**:

  - O método funciona como *getter* e *setter*. Quando o parâmetro é informado, então ele opera como *setter*. Se o parâmetro for omitido ou `null`, então retorna o valor atual da configuração `isDownloadableFile`.





<br><br>________________





### getResponse()

```php
final public function getResponse(): array
{
    return $this->response;
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os dados processados por todos os métodos executados na requisição.





<br><br>________________





### getParameterValues()

```php
final protected function getParameterValues(): array
{
    return Route::getParameterValues();
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os parâmetros do `endpoint`, caso estejam definidos.





<br><br>________________





### getParameter()

```php
final protected function getParameter(string $key): bool|null|string
{
    return Route::getParameter($key) ?? false;
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave que identifica o parâmetro. |

<br>

- **RETORNO**:

  Pode retornar:

  - **Um valor `null`**: Quando o parâmetro existe mas não possui valor.
  - **Uma `string`**: Quando o parâmetro existe e possui um valor armazenado.
  - **Um valor `false`**: Quando o nome do parâmetro não existe.





<br><br>________________





### getDynamicNodeValues()

```php
final protected function getDynamicNodeValues(): array
{
    return Route::getDynamicNodeValues();
}
```

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna um `array` contendo os `nodes` dinâmicos, caso estejam definidos.





<br><br>________________





### getDynamicNode()

```php
final protected function getDynamicNode(string $key): bool|null|string
{
    return Route::getDynamicNode($key);
}
```

<br>

- **PARÂMETROS**:

  | Nome | Tipo | Descrição  |
  | --- | --- | --- |
  | **`$key`** | `string` | A chave que identifica o `node` dinâmico. |

<br>

- **RETORNO**:

  Pode retornar:

  - **Um valor `null`**: Quando o `node` dinâmico existe mas não possui valor.
  - **Uma `string`**: Quando o `node` dinâmico existe e possui um valor armazenado.
  - **Um valor `false`**: Quando o nome do `node` dinâmico não existe.
