# INICIALIZAÇÃO

- O framework é iniciado através do arquivo `index.php`, localizado na pasta `public`.

- O `index.php` é chamado em todas as requisições, conforme definido no arquivo `.htaccess`.

<br><hr><br>

## Arquivo `index.php`

- Localizado em `public/index.php`.

- Este arquivo funciona como bootstrap, incorporando dois arquivos:

  - `errorHandler.php` : Inicializa a classe **ErrorHandler**, responsável por formatar os erros do framework e do PHP.

  - `galastri.php` : Inicializa a classe **Galastri**, que é basicamente o framework em si.

- É necessário que a classe **ErrorHandler** seja iniciada antes do framework, pois o gerenciamento de erros precisa ser configurado antes da execução da classe **Galastri** ser realizada.

- É importante também manter a configuração `display_errors` do `php.ini` ativa, incluindo o `error_reporting(E_ALL)`, pois todos os erros precisam estar visiveis para o **ErrorHandler** gerenciá-los corretamente.

  - **Importante:** A exibição destes erros, porém, é completamente configurável através das configurações do framework. Desta forma, não é preciso se preocupar em alterar a configuração `display_errors`, basta deixa-lo sempre em `true` e alterar as configurações de exibição no próprio framework.

<br><hr><br>