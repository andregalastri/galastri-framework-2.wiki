![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)




# Bootstrap

- O bootstrap do framework inicializa o gerenciador de erros e o framework em si.





<br><hr><br>





## Arquivo `bootstrap.php`

Localizado em `galastri/bootstrap/bootstrap.php`.

 - Este arquivo inicializa o gerenciador de erros e o framework. Toda saída é armazenada em buffer com o objetivo de permitir a formatação de erros, caso ocorram.

<br>

#### EXPLICAÇÃO

- Ativa o buffer de saída do PHP através da função ***ob_start()***. Com ela, tudo o que for, digamos, "impresso" pelo PHP não será mostrado ao usuário imediatamente, ou seja, ele é armazenado em um buffer temporário que pode ser manipulado antes de ser mostrado.

    - Isso é especialmente útil para o gerenciador de erros, pois permite que consigamos formatar mensagens de erros antes de exibí-las ao usuário.

    - Isso inclui erros do próprio PHP, mas não todos, pois alguns erros do PHP são exibidos antes da execução de qualquer script, o que impossibilita a formatação.

    Nestes casos, a classe **ErrorHandler** fará algumas configurações internas do PHP para mitigar as chances disso acontecer.

    ↪ ***[Documentação PHP: Que Saída é Armazenada em Buffer?](https://www.php.net/manual/pt_BR/outcontrol.what-output-is-buffered.php)***

- São importados os primeiros arquivos base, contendo constantes e funções do framework, seguido do autoloader do Composer. Isso já deixa as próximas ações com a possibilidade de usar classes facilmente.

- A classe **VarDump** é preparada para poder ser executada usando o alias `\VarDump`, facilitando a sua chamada.

    - Sem isso, para chamar a classe seria necessário executar o termo completo `\galastri\modules\VarDump`, o que torna o uso mais complicado, já que este é um módulo usado quase que constantemente.

- O método ***run()*** da classe **ErrorHandler** é chamada para configurar o gerenciador de erros e deixá-lo pronto para caso algum erro seja detectado.

    - É importante ressaltar que qualquer erro que ocorrer antes deste trecho será exibido como um erro comum, com a formatação padrão do PHP. Somente a partir daqui é que teremos a formatação definida pelo gerenciador de erros.

- O framework permite que o usuário insira comandos para serem executados antes da chamada do framework. Para isso, ele deverá criar um arquivo em `app/bootstrap.php`. Caso o arquivo existir, ele será executado **ANTES** do framework.

- Por fim, o framework é iniciado através do método ***run()*** da classe **Galastri**.





<br><hr><br>





## Arquivo `constants.php`

Localizado em `galastri/bootstrap/constants.php`.

- Este arquivo armazena constantes que servem de parâmetros para o framework.

<br>

| Nome | Descrição |
| --- | --- |
| `PROJECT_DIR` | Define a localização absoluta da raiz da pasta onde o framework está localizaddo no servidor. |
| `PERFORMANCE_ANALYSIS_TAG` | - |
| `GALASTRI_VERSION` | Armazena, quando houver, os dados de versão do framework. |
| `MIME_TYPE_LIST` | Armazena a lista de configuração de tipos MIME. |
| `RESET_BACKTRACE_LEVEL` | Forma descritiva para retornar `true` para resetar o índice do `debug_backtrace()` em algumas classes. |
| `KEEP_BACKTRACE_LEVEL` | Forma descritiva para retornar `false` para <u>**não resetar**</u> o índice do `debug_backtrace()` em algumas classes. |
| `INSERT_CONTENT_AT_START` | Forma descritiva para retornar `1` para definir a inserção de um conteúdo no começo do conteúdo anterior. |
| `INSERT_CONTENT_AT_END` | Forma descritiva para retornar `2` para definir a inserção de um conteúdo no final do conteúdo anterior. |
| `OVERWRITE_CONTENT` | Forma descritiva para retornar `3` para definir a sobreposição do conteúdo novo sobre o conteúdo anterior. |





<br><hr><br>





## Arquivo `functions.php`

Localizado em `galastri/bootstrap/functions.php`.

- Armazena funções básicas para serem usadas no framework. Em geral devem ser apenas abstrações ou wrappers para facilitar o desenvolvimento.

<br>

| Nome | Descrição |
| --- | --- |
| `vardump()` | É um *wrapper* para a chamada `\VarDump::print()`. |





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
