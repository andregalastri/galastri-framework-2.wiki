![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)




# Arquivos de definição de configuração

O framework precisa disponibilizar ao usuário diversas opções de configuração e por isso é necessário lidar com o problema de validar se tais configurações foram preenchidas corretamente. A solução para isso foi a criação de definições que especificam o funcionamento destas configurações.





<br><hr><br>





## Localização dos arquivos de definição

Tais definições ficam armazenadas nos chamados **arquivos de definição de configuração**, que ficam localizados em:

- `galastri/core/config/definitions`, para definições de configurações do framework.

- `app/config/definitions`, para definições de configurações criados pelo usuário.





<br><hr><br>





## Diretrizes para o arquivo de configuração.

Os arquivos de definição de configuração devem:

- Ser arquivos `.php`

- Conter apenas o retorno de um array com a seguinte base:

    ```php
    <?php

    return [
        <nome da configuração> => [
            'defaultValue' => <valor inicial da configuração>,
            'allowedTypes' => [] ou [<lista de tipos>],
            'allowedValues' => [] ou [<lista de valores permitidos>],
            'configFile' => <local do arquivo>,
            'configContext' => <debug> ou <route> ou <node> ou <endpoint>,
            'execute' => <null> ou <função a ser executada>
        ],
        <outra configuração> => [
            'defaultValue' => <valor inicial da configuração>,
            'allowedTypes' => [] ou [<lista de tipos>],
            'allowedValues' => [] ou [<lista de valores permitidos>],
            'configFile' => <local do arquivo>,
            'configContext' => <debug> ou <route> ou <node> ou <endpoint>,
            'execute' => <null> ou <função a ser executada>
        ],
        ...etc
    ];
    ```

- É importante não adicionar processamentos ou comandos adicionais. Se for o caso, minimizar ao máximo. Isso é importante para manter o arquivo limpo, contendo apenas as definições das configurações.

- Cada arquivo pode conter uma série de definições de configuração, mas é importante que sejam configurações de contextos similares.





<br><hr><br>





## Detalhamento das configurações

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`defaultValue`** | `mixed` | Especifica o valor inicial ou padrão da configuração. Por exemplo, uma configuração de **debug** pode estar ativa ou inativa, mas precisa ter um valor padrão para caso a configuração não esteja definida nos arquivos.<br><br>**Importante:** este valor precisa coincidir com o que estiver definido em **`allowedTypes`** e **`allowedValues`**. |
| **`allowedTypes`** | `array` | Especifica quais tipagens de valores a configuração pode ter.<br><br> Por exemplo:<br>Se uma configuração só pode armazenar `strings` e `bools`, então é possível definir o `allowedTypes => ['string', 'bool']`. Caso seja apenas `int`, então `allowedTypes => ['int']`.<br><br> Desta forma, caso o usuário especifique um tipo inválido para a configuração, então uma exceção será lançada informando o erro.<br><br>Para permitir quaisquer tipos, basta especificar o array como vazio `[]`. |
| **`allowedValues`** | `array` | Especifica quais valores a configuração pode ter.<br><br> Por exemplo:<br>Se uma configuração só pode armazenar os valores `"Opção 1"` e `"Opção 2"`, então é possível definir o `allowedValues => ['Opção 1', 'Opção 2']`.<br><br>Desta forma, caso o usuário especifique um valor inválido para a configuração, então uma exceção será lançada informando o erro.<br><br>Para permitir quaisquer valores, basta especificar o array como vazio `[]`. |
| **`configFile`** | `string` | Especifica o local onde a configuração será preenchida pelo usuário. Esta definição serve mais para poder informar ao usuário onde a configuração está em caso de mensagem de erro. |
| **`configContext`** | `string` | Especifica o contexto da configuração. Existem 4 contextos possíveis:<br><br> **`route`**: A configuração funciona no contexto de rota, sendo aplicada a partir de um *node* e herdado pelos *nodes* subsequentes. <br> **`node`**: A configuração opera em contexto de rota, especificamente sobre um *node*, sem ser herdado pelos *nodes* subsequentes. <br> **`endpoint`**: A configuração opera sobre o contexto de rota, especificamente sobre um *endpoint*. <br>**`debug`**: Contexto especial que opera do mesmo modo que o contexto `route`, usado como parâmetro de depuração. |
| **`execute`** | `string` | Especifica uma função que será executada dependendo de situações em que é necessário fazer um processamento de dados.<br><br>Para não especificar nenhuma função, basta informar `null`. |





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
