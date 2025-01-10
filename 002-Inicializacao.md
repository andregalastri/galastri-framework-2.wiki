# INICIALIZAÇÃO

- O framework é iniciado através do arquivo `index.php`, localizado na pasta `public`.

- Toda requisição feita ao servidor será redirecionada ao `index.php`, conforme definido no arquivo `.htaccess`. Desta forma, conseguiremos tratar a requisição através do framework e não pelo Apache.

<br><hr><br>

## Arquivo `index.php`

Localizado em `public/index.php`.


<br>

#### RESUMO

> *Arquivo chamado em todas as requisições recebidas pelo servidor para iniciar o bootstrap do framework.*

<br>


#### EXPLICAÇÃO DETALHADA

- Define o parâmetro `display_errors` do `php.ini` como `true`, e a função `error_reporting(E_ALL)`.

  - Isso é importante pois todos os erros precisam estar visiveis para a classe **ErrorHandler** gerenciá-los corretamente.

  - Não se preocupe em desativar estes parâmetros em produção, pois a exibição destes erros é completamente configurável no framework, portanto, mantenha-os sempre ativos.

- É, por fim, incorporado o arquivo de bootstrap que fará as primeiras configurações e a execução do framework em si.



<br><hr><br>