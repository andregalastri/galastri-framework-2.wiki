![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `File`

Localizado em `galastri/core/output/File.php`.

- A classe **File** é responsável retornar arquivos de quaisquer tipos, como imagens, documentos, scripts Javascript e CSS, etc.

- O arquivo pode existir em uma pasta, com uma extensão, ou pode seu conteúdo pode ter sido importado ou gerado através do próprio PHP.

- O retorno deste arquivo também pode ser definido como apenas para exibição ou com cabeçalhos que permitem que ele seja baixável.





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
private static array $contents = [];
private static string $folder = '';
private static string $path = '';
private static string $extension = '';
private static string $mimeType = '';
```

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$contents`** |  `array` | Armazena o conteúdo do arquivo, dividido em três chaves: **`[0]`**: O conteúdo do arquivo. **`[1]`**: O nome do arquivo e sua extensão, no formato <arquivo>.<ext>. **`[2]`**: O tipo MIME do arquivo. |
| **`$folder`** |  `string` | O caminho da pasta base onde estão os arquivos. Usado quando a propriedade **`$contents`** estiver vazia. |
| **`$path`** |  `string` | O caminho do arquivo. Usado quando a propriedade **`$contents`** estiver vazia.|
| **`$extension`** |  `string` | A extensão do arquivo. Usado quando a propriedade **`$contents`** estiver vazia.|
| **`$mimeType`** |  `string` | O tipo MIME do arquivo. Usado quando a propriedade **`$contents`** estiver vazia.|





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **File** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    self::getControllerFileContents();

    if (self::$contents == []) {
        self::checkFolderExists();
        self::checkFileExists();
        self::checkExtension();
        self::checkMimeType();
        self::createFileData();
    }

    if (Config::get('isDownloadableFile')) {
        self::download();
    } else {
        self::render();
    }
}
```

<br>

Executa os métodos que irão verificar se o conteúdo de um arquivo veio de uma controller. Caso não, faz uma série de verificações para identificar e localizar o arquivo conforme as configurações de rota.

Estando tudo definido, retorna o arquivo, solicitando ao navegador que exiba ou baixe o arquivo conforme a configuração da rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### getControllerFileContents()

```php
private static function getControllerFileContents(): void
{
    if (Galastri::controllerExists()) {
        self::$contents = Galastri::getControllerFileContents();
    }
}
```

<br>

Verifica se há uma *controller*. Caso sim, então pega o conteúdo que a *controller* retornou (podendo ou não ser vazio);

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### checkFolderExists()

```php
private static function checkFolderExists(): void
{
    $folder = ltrim(Config::get('fileFolder'), '/');

    if ($folder == '') {
        throw new Exception(
            Message::get('OUTPUT_UNDEFINED_FILE_FOLDER')
        );
    }

    self::$folder = $folder;
}
```

<br>

Quando o conteúdo vindo da *controller* for vazio, então é necessário usar as configurações de rota. Neste caso, será necessário que a configuração de rota **`fileFolder`** esteja definida, do contrário, uma exceção será lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### checkFileExists()

```php
private static function checkFileExists(): void
{
    $urlParts = implode('/', Router::getUrlParts());
    $path = PROJECT_DIR.'/'.self::$folder.'/'.$urlParts;

    if ($urlParts == '' or !file_exists($path)) {
        Galastri::notFound();
    }

    self::$path = $path;
}
```

<br>

Com base na pasta de arquivos definida na configuração de rota **`fileFolder`**, verifica-se se o caminho informado na URL coincide com o caminho de um arquivo existente. Se o arquivo não existir, então retorna-se erro 404.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - Quando o formato de saída é File, isso significa que o comportamento da URL pode funcionar em modo de acesso direto ao arquivo.
  
  - O caminho base onde o arquivo será buscado é definido na configuração de rota **`fileFolder`**. Em seguida, todo o caminho da URL a partir do *endpoint* é tratado como o caminho onde o arquivo está dentro da pasta definida em **`fileFolder`**.

    **Exemplo**

    - Dada a URL:<br>
    **`www.dominio.com/imagens/icones/empresa.jpg`**

    - E o **`fileFolder => '/app/assets/imagens-publicas'`**

    - O código considera que o *endpoint* é **`imagens`**, então todo o restante **`icones/empresa.jpg`** é o caminho até o arquivo que está dentro de */app/assets/imagens-publicas*. Portanto, o que é esperado é que haja um arquivo localizado em */app/assets/imagens-publicas/icones/empresa.jpg*.





<br><br>________________





### checkExtension()

```php
private static function checkExtension(): void
{
    $fileInfo = pathinfo(self::$path);

    $extension = $fileInfo['extension'] ?? '';
    $allowedExtensions = Config::get('allowedFileExtensions');

    if ($allowedExtensions != [] and !in_array($extension, $allowedExtensions)) {
        throw new Exception(
            Message::get('OUTPUT_INVALID_FILE_EXTENSION'), [
                $extension,
                Tools::readableImplode(', ', ' ou ', $allowedExtensions)
            ]
        );
    }

    self::$extension = $extension;
}
```

<br>

Com base no arquivo encontrado, verifica-se se a extensão do arquivo é de um tipo permitido ou não, caso isso tenha sido configurado na rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - A configuração de rota **`allowedFileExtensions`**, quando definida, restringe quais extensões de arquivos podem ser acessados.

  - Caso a configuração exista, então a extensão do arquivo requisitado é testada. Se não coincidir com as extensões permitidas, então uma exceção é lançada.





<br><br>________________





### checkMimeType()

```php
private static function checkMimeType(): void
{
    $extension = self::$extension;
    $mimeType = mime_content_type(self::$path);

    if (Config::get('validateMimeType')) {
        if (!isset(MIME_TYPE_LIST[$extension])) {
            throw new Exception(
                Message::get('OUTPUT_UNDEFINED_FILE_MIME_EXTENSION'), [
                    $extension
                ]
            );
        }

        
        if (!in_array($mimeType, MIME_TYPE_LIST[$extension])) {
            throw new Exception(
                Message::get('OUTPUT_UNLISTED_FILE_MIME_TYPE'), [
                    $mimeType,
                    $extension,
                ]
            );
        }
    }

    self::$mimeType = $mimeType;
}
```

<br>

Com base no arquivo encontrado, verifica-se se o tipo MIME do arquivo é de um tipo permitido ou não, caso isso tenha sido configurado na rota.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**

  - A configuração de rota **`validateMimeType`**, quando definida como **`true`**, força a verificação do arquivo, conferindo se a extensão coincide com o tipo MIME que se espera.

  - A verificação é baseada na lista de tipos MIME localizada em **`/app/config/mime-types.php`**. O usuário pode adicionar novos tipos se preferir.

  - Na lista, é definida extensão seguido de quais tipos MIME aquela extensão normalmente possui. O método basicamente verifica se a extensão foi definida e, caso positivo, se o tipo MIME do arquivo requisitado é o mesmo de um dos tipos possíveis. Em todos os casos negativos, uma exceção é lançada.






<br><br>________________





### setFileContents()

```php
private static function setFileContents(): void
{
    self::$contents = [file_get_contents(self::$path), pathinfo(self::$path)['basename'], self::$mimeType];
}
```

<br>

Estando tudo corretamente definido nas verificações anteriores, a propriedade **`$contents`** finalmente é preenchida.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### render()

```php
private static function render(): void
{
    if (self::checkBrowserCache((string) self::$contents[0].self::$contents[1])) {
        return;
    }

    header('Content-type: '.self::$contents[2]);
    @print(self::$contents[0]);
}
```

<br>

Imprime o conteúdo do arquivo que será retornado ao navegador.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Antes de imprimir o resultado, é verificado se o conteúdo é o mesmo que o usuário possui no cache de seu navegador.

    - Esta comparação só é feita se a configuração de rota `browserCache` estiver ativa.

    - Se a comparação retornar `true`, então o conteúdo em cache será mostrado. Caso `false`, então o conteúdo do servidor será mostrado.





<br><br>________________





### download()

```php
private static function download(): void
{
    header('Content-Description: File Transfer');
    header('Content-Type: application/octet-stream');
    header('Content-Disposition: attachment; filename="'.self::$contents[1].'"');
    header('Expires: 0');
    header('Content-Length: '.mb_strlen(self::$contents[0], '8bit'));
    flush();
    ob_start();
    @print(self::$contents[0]);
    ob_end_flush();
    flush();
}
```

<br>

Informa o navegador, através de cabeçalhos, de que o conteúdo deverá ser baixado. O conteúdo, ao invés de impresso, é armazenado em buffer para que se faça o download.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### requiresController()

```php
public static function requiresController(): bool
{
    return false;
}
```

<br>

Define se o formato de saída requer ou não um *controller*. Isso é usado pela classe **Galastri** para verificar se o usuário definiu se um *controller* é obrigatório para o funcionamento do formato de saída. Neste caso aqui, o formato de saída *file* não exige uma *controller*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna sempre *true*.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
