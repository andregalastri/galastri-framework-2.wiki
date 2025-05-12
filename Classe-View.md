![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `View`

Localizado em `galastri/core/output/View.php`.

- A classe **View** é responsável por validar a existência de um arquivo `.php` que contém o código HTML para retornar à requisição. Caso o arquivo não exista, então um erro é disparado.

- Também checa a existência de um arquivo que agirá como *template*, este sendo opcional. Quando informado, então o arquivo precisa existir, do contrário, um erro será disparado.





<br><hr><br>





## Traits

```php
use traits\BrowserCache;
```

<br>

| Nome | Descrição |
| --- | --- |
| **`$BrowserCache`** | Importa o método de verificação e armazenamento de arquivos e páginas no cache do navegador. |





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
public static string $viewPath;
private static string $templateFile = '';
```

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$viewPath`** |  `string` | Armazena o caminho para o arquivo *view*. |
| **`$templatePath`** |  `string` | Armazena o caminho para o arquivo de *template*. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>


A classe **View** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    self::checkViewFile();
    self::checkTemplateFile();
    
    self::render();
}
```

<br>

Executa os métodos que irão verificar se os arquivos informados existem, disparando exceções caso algum não exista.

Estando tudo correto, então chama a função que imprime o resultado em formato HTML.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### checkViewFile()

```php
private static function checkViewFile(): void
{
    $viewFile = Config::get('viewFile');

    if (Config::get('viewFile') == '') {
        $controllerName = implode('/', Tools::deleteFirstKey(Router::getControllerNamespace(), 2));
        $viewFile =  $controllerName.'/'.Galastri::getControllerMethodName().'.php';
    }

    $viewFile = '/'.ltrim($viewFile, '/');

    $viewPath = PROJECT_DIR.Config::get('viewFolder').$viewFile;

    if (!file_exists($viewPath)) {
        throw new Exception(
            Message::get("OUTPUT_VIEW_FILE_NOT_FOUND"),
            [
                $viewPath,
            ]
        );
    }

    self::$viewPath = $viewPath;
}
```

<br>

Faz uma série de verificações para garantir que o arquivo *view* existe. Estando tudo correto, então armazena o caminho para o arquivo na propriedade **`$viewPath`**.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

    - O formato de saída *View* obrigatoriamente precisa de um arquivo *view*. Ele pode ser definido de dois modos:

      1. **Automaticamente**: quando o parâmetro de *endpoint* **`viewFile`** não for informado, o framework irá buscar por ele no local padrão definido pelo parâmetro de rota **`viewFolder`**.

        *Observação:* se a **`viewFolder`** também não estiver definida, o local padrão será **`/app/views`**.

      2. **Manualmente**: quando o parâmetro de *endpoint* **`viewFile`** for informado, contendo o caminho completo até o arquivo contendo o HTML. 

    - Se não houver um arquivo *view*, então uma exceção será lançada.





<br><br>________________





### checkTemplateFile()

```php
private static function checkTemplateFile(): void
{
    $templateFile = Config::get('templateFile');
    $templatePath = PROJECT_DIR.$templateFile;

    if ($templateFile != '') {
        if (!file_exists($templatePath)) {
            throw new Exception(
                Message::get("OUTPUT_TEMPLATE_FILE_NOT_FOUND"),
                [
                    $templatePath,
                ]
            );
        }

        self::$templatePath = $templatePath;
    }
}
```

<br>

Faz uma série de verificações para garantir que o arquivo de *template* existe, quando for informado. Estando tudo correto, então armazena o caminho para o arquivo na propriedade **`$templatePath`**.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - O arquivo de *template* é opcional, mas quando ele for informado ele deve existir. Caso ele não exista, neste caso, então uma exceção é lançada.





<br><br>________________





### render()

```php
private static function render(): void
{
    ob_start();

    /**
     * Está assim pois futuramente pretendo inserir a possibilidade de usar
     * template engines alternativas.
     */
    $phpEngine = 'galastri\core\output\engines\PhpEngine';
    $g = new $phpEngine();

    require(self::$templatePath === '' ? self::$viewPath : self::$templatePath);

    $renderedContent = ob_get_clean();

    if (self::checkBrowserCache($renderedContent)) {
        return;
    }

    @print($renderedContent);
}
```

<br>

Importa o arquivo de *view* ou de *template*, criando um HTML. Uma instância da classe **PhpEngine** é criada contendo todos os dados de saída que pode ser utilizado na *view* ou na *template* através do objeto **`$g`**.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - De momento, o HTML é criado utilizando apenas PHP puro (por isso o nome da *engine* ser **PhpEngine**). Porém, futuramente, é fácil aplicar *template engines* bastando definir o caminho para a classe principal da *engine* no lugar do **PhpEngine**.

  - A prioridade é sempre para o arquivo de *template*. Caso ele não seja informado, então apenas a *view* é chamada.

  - O resultado é armazenado em buffer na variável `$renderedContent`.

    - O objetivo é permitir que se faça a comparação do conteúdo no servidor com o conteúdo no cache do navegador do usuário.

    - Esta comparação só é feita se a configuração de rota `browserCache` estiver ativa.

    - Se a comparação retornar `true`, então o conteúdo em cache será mostrado. Caso `false`, então o conteúdo do servidor será mostrado.





<br><br>________________





### requiresController()

```php
public static function requiresController(): bool
{
    return true;
}
```

<br>

Define se o formato de saída requer ou não um *controller*. Isso é usado pela classe **Galastri** para verificar se o usuário definiu se um *controller* é obrigatório para o funcionamento do formato de saída. Neste caso aqui, o formato de saída *view* exige uma *controller*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna sempre *true*.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
