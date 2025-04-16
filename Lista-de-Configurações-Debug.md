![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Lista de configurações

O framework é configurado por meio do arquivo de configuração de rotas, permitindo que cada rota tenha definições próprias de forma flexível.

As configurações são organizadas em quatro contextos: `route`, `node` e `endpoint`, que controlam o roteamento e o processamento de requisições, e `debug`, voltado para configurações de depuração.





<br><hr><br>





## Contexto `debug`

Trata-se de uma extensão do contexto `route`, pois seu funcionamento é idêntico. Porém,conceitualmente, é um contexto separado, já que trata de configurações de depuração, não de rota e processamento de requisições.





<br><br>________________





### `displayErrors`

- Tipo: `bool`
- Valor padrão: `false`

<br>

Define se mensagens de erros serão mostrados integralmente quando **`true`** ou se apenas uma mensagem genérica será mostrada.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'displayErrors' => true,
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso haja algum erro na programação PHP ou qualquer outro tipo de erro no projeto, as mensagens de erros serão mostradas de forma detalhada.

Isso é excelente para desenvolvimento, mas para produção pode ser um grande problema de segurança, já que dados sensíveis podem ser exibidos.

Uma característica importante é que o parâmetro pode ser configurado por rota, ou seja, é possível habilitar ou desabilitar a apresentação erros apenas para determinadas rotas.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        '@listar' => [
            'displayErrors' => true,

            // Configuração do endpoint listar
        ],

        // Outros nodes ou endpoints
    ],
];
```

Supondo que a URL **`www.dominio.com/listar`** esteja com algum erro, o exemplo acima permite a exibição das mensagens de erro apenas para esta rota, mantendo as demais com o comportamento padrão.





<br><br>________________





### `stopOnWarnings`

- Tipo: `bool`
- Valor padrão: `true`

<br>

Altera o comportamento padrão do PHP de prosseguir com a execução do código mesmo havendo erros de nível *warning*. Ao habilitar este parâmetro como `true`, este comportamento é alterado, e a execução do código é interrompida em erros de nível *warning*.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'stopOnWarnings' => true,
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso haja algum erro de nível *warning* na programação PHP ou qualquer outro tipo de erro no projeto, a execução do código será interrompida.

Uma característica importante é que o parâmetro pode ser configurado por rota, ou seja, é possível habilitar ou desabilitar o comportamento citado apenas para determinadas rotas.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        '@listar' => [
            'stopOnWarnings' => false,

            // Configuração do endpoint listar
        ],

        // Outros nodes ou endpoints
    ],
];
```

Supondo que a URL **`www.dominio.com/listar`** esteja com algum erro de nível *warning*, o exemplo acima não irá parar a execução do código, mas apenas para esta rota. Para as demais, o comportamento será o padrão do framework, ou seja, irá parar a execução.





<br><br>________________





### `showTrace`

- Tipo: `bool`
- Valor padrão: `false`

<br>

Define se o relatório de erros irá mostrar também o *trace route* do erro. Caso seja `true`, o framework irá tentar imprimir o *trace route* junto com o relatório de erros. Caso `false`, o *trace route* é omitido.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'showTrace' => true,
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso haja algum erro na programação PHP ou qualquer outro tipo de erro no projeto, o *trace route* será mostrado junto com a mensagem de erro.

Uma característica importante é que o parâmetro pode ser configurado por rota, ou seja, é possível habilitar ou desabilitar o comportamento citado apenas para determinadas rotas.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        '@listar' => [
            'showTrace' => true,

            // Configuração do endpoint listar
        ],

        // Outros nodes ou endpoints
    ],
];
```

Supondo que a URL **`www.dominio.com/listar`** esteja com algum erro, o exemplo acima irá apresentar também o *trace route* junto com a mensagem de erro.





<br><br>________________





### `createLogsOnError`

- Tipo: `bool`
- Valor padrão: `true`

<br>

Habilita ou desabilita a geração de logs de erros na pasta **`/logs`**.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'createLogsOnError' => true,
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso haja algum erro na programação PHP ou qualquer outro tipo de erro no projeto, um log contendo as informações do erro será salvo na pasta **`/logs`**.

Uma característica importante é que o parâmetro pode ser configurado por rota, ou seja, é possível habilitar ou desabilitar o comportamento citado apenas para determinadas rotas.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'output' => 'view',

        '@main' => [
            // Configuração do endpoint principal
        ],

        '@listar' => [
            'createLogsOnError' => true,

            // Configuração do endpoint listar
        ],

        // Outros nodes ou endpoints
    ],
];
```

Supondo que a URL **`www.dominio.com/listar`** esteja com algum erro, o exemplo acima irá salvar um arquivo de log apenas para erros desta rota.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
