![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Lista de configurações

O framework é configurado por meio do arquivo de configuração de rotas, permitindo que cada rota tenha definições próprias de forma flexível.

As configurações são organizadas em quatro contextos: `route`, `node` e `endpoint`, que controlam o roteamento e o processamento de requisições, e `debug`, voltado para configurações de depuração.





<br><hr><br>





## Contexto `route`

Esse contexto reúne configurações aplicadas ao percurso da URL, desde o `node` onde ele foi configurado até o `endpoint`.

As configurações desse tipo permanecem ativas ao longo de todo o caminho percorrido, sem serem redefinidas para seus valores padrão a cada `node`. Isso permite definir valores globais para o projeto apenas uma vez, evitando repetições desnecessárias.

As configurações do contexto `route` podem ser aplicadas tanto a `nodes` quanto a `endpoints`.





<br><br>________________





### `projectName`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define o nome do projeto. Esse valor é incorporado à saída de dados, podendo ser utilizado, por exemplo, para definir dinamicamente o título da janela no *frontend*.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',

        '@main' => [
            // Configurações do endpoint
        ],

        // Outros nodes ou endpoints
    ],
];
```





<br><br>________________





### `title`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define um título específico para a rota. Esse valor é incluído na saída de dados, permitindo sua aplicação, por exemplo, no título da janela do navegador.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configurações do endpoint
        ],

        '@produtos' => [
            'title' => 'Lista de produtos',
        ],

        // Outros nodes ou endpoints
    ],
];
```





<br><br>________________





### `output`

- Tipo: `string`
- Valor padrão: `'view'`
- Valores permitidos: `view`, `json`, `file`

<br>

Define o formato da saída de dados da rota, determinando como a resposta será entregue ao usuário que fez a requisição.

| Valor | Descrição |
| --- | --- |
| `view` | Passa o `array` de saída do método `endpoint` para um template PHP e/ou um arquivo *view* correspondente, retornando um HTML ao usuário.|
| `json` | Converte o `array` de saída do método `endpoint` para formado JSON e retorna ao usuário. |
| `file` | Se houver um *controller*, o `array` de saída do método `endpoint` será utilizado para criar ou apontar para um arquivo.<br><br>Caso contrário, URL será interpretada como um caminho direto para acessar arquivos. |

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'output' => 'view',

        '@main' => [
            // Configurações do endpoint
        ],

        '/imagens' => [
            'output' => 'file',
        ],

        '/api' => [
            'output' => 'json',
          
            '@main' => [
                'parameters' => '/?tipo/?valor',
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```





<br><br>________________





### `timezone`

- Tipo: `string`
- Valor padrão: `date_default_timezone_get()`

<br>

Define o fuso horário (*timezone*) em formato IANA a ser utilizado para configurações de data e hora no projeto.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'timezone' => 'America/Sao_Paulo',

        '@main' => [
            // Configurações do endpoint
        ],

        // Outros nodes ou endpoints
    ],
];
```





<br><br>________________





### `offline`

- Tipo: `bool`
- Valor padrão: `false`

<br>

Define se a rota deve ser desativada, tornando-a inacessível. Quando definida como `true`, qualquer tentativa de acesso à rota resultará em uma resposta ou redirecionamento indicando que ela está offline.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configurações do endpoint
        ],

        '/produtos' => [

            '@main' => [
                // Configurações do endpoint
            ],
        ],

        '/sobre-a-empresa' => [
            'offline' => true,

            '@main' => [
                // Configurações do endpoint
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```





<br><br>________________





### `offlineRedirectTo`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define o endereço de redirecionamento para quando uma rota estiver offline. Caso a rota seja desativada com a configuração `offline` definida como `true`, o usuário será automaticamente redirecionado para o URL especificado em `offlineRedirectTo`.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota "produtos"
            ],
        ],

        '/site-em-manutencao' => [
            '@main' => [
                // Configuração da rota "site-em-manutencao"
            ],
        ],

        '/sobre-a-empresa' => [
            'offline' => true,  // Rota desativada
            'offlineRedirectTo' => '/site-em-manutencao',  // Redirecionamento

            '@main' => [
                // Configuração da rota "sobre-a-empresa"
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```
Neste exemplo, ao acessar qualquer página, a navegação segue normalmente, mas ao acessar `www.dominio.com/sobre-a-empresa`, o usuário será redirecionado para `www.dominio.com/site-em-manutencao`.





<br><br>________________





### `offlineMessage`

- Tipo: `string`
- Valor padrão: `'System is temporarily offline.'`

<br>

Define uma mensagem que será exibida ao usuário caso a rota esteja offline e não haja um redirecionamento definido via `offlineRedirectTo`. Esta mensagem é apresentada diretamente ao usuário, informando-o sobre o estado da rota.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota "produtos"
            ],
        ],

        '/sobre-a-empresa' => [
            'offline' => true,  // Rota desativada
            'offlineMessage' => 'O endereço está offline temporariamente.',  // Mensagem exibida

            '@main' => [
                // Configuração da rota "sobre-a-empresa"
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, ao acessar qualquer outra página, o funcionamento estará normal. Porém, ao acessar `www.dominio.com/sobre-a-empresa`, o usuário verá a mensagem *"O endereço está offline temporariamente."*





<br><br>________________





### `authTag`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define uma tag de autenticação associada à rota. Se um usuário não tiver um cookie com essa tag, o acesso à rota será negado, forçando a autenticação antes que o conteúdo seja acessado.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota "produtos"
            ],
        ],

        '/area-do-usuario' => [
            'authTag' => 'login-area-usuario',  // Tag de autenticação

            '@main' => [
                // Configuração da rota "área do usuário"
            ],

            '/pedidos' => [
                '@main' => [
                    // Configuração da rota "pedidos" dentro da área do usuário
                ],
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, se um usuário tentar acessar `www.dominio.com/area-do-usuario` ou `www.dominio.com/area-do-usuario/pedidos` sem ter o cookie contendo a tag `login-area-usuario`, o acesso será negado.





<br><br>________________





### `authFailRedirectTo`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define o endereço para o qual o usuário será redirecionado caso a autenticação via `authTag` falhe. Isso é útil para encaminhar o usuário a uma página de login ou outra área de autenticação.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/login' => [
            '@main' => [
                // Configuração da rota "login"
            ],
        ],

        '/area-do-usuario' => [
            'authTag' => 'login-area-usuario',  // Tag de autenticação
            'authFailRedirectTo' => '/login',  // Redirecionamento em caso de falha de autenticação

            '@main' => [
                // Configuração da rota "área do usuário"
            ],

            '/pedidos' => [
                '@main' => [
                    // Configuração da rota "pedidos" dentro da área do usuário
                ],
            ],
        ],

        // Outros nodes ou endpoints
    ],
];

```
No exemplo acima, se o usuário acessar `www.dominio.com/area-do-usuario` ou `www.dominio.com/area-do-usuario/pedidos` sem ter o cookie com a tag `login-area-usuario`, ele será redirecionado para `www.dominio.com/login`.





<br><br>________________





### `authFailMessage`

- Tipo: `string`
- Valor padrão: `'Forbidden.'`

<br>

Define a mensagem de erro que será exibida caso a autenticação via `authTag` falhe e não haja um redirecionamento definido via `authFailRedirectTo`. Isso é útil para fornecer uma resposta personalizada ao usuário que não possui as credenciais necessárias.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/area-do-usuario' => [
            'authTag' => 'login-area-usuario',  // Tag de autenticação
            'authFailMessage' => 'Faça o login para acessar.',  // Mensagem de erro

            '@main' => [
                // Configuração da rota "área do usuário"
            ],

            '/pedidos' => [
                '@main' => [
                    // Configuração da rota "pedidos" dentro da área do usuário
                ],
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, se o usuário acessar `www.dominio.com/area-do-usuario` ou `www.dominio.com/area-do-usuario/pedidos` sem ter o cookie com a tag `login-area-usuario`, a mensagem *"Faça o login para acessar."* será retornada.





<br><br>________________





### `notFoundRedirectTo`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define o endereço de redirecionamento para ser utilizado caso a rota solicitada seja inválida ou não encontrada.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'notFoundRedirectTo' => '/nao-encontrado',  // Rota de redirecionamento

        '@main' => [
            // Configuração do endpoint principal
        ],

        '/nao-encontrado' => [
            '@main' => [
                // Configuração da rota "não encontrado"
            ],
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso o usuário acesse `www.dominio.com/produtos` a rota será considerada inválida pois não foi configurada. O usuário será automaticamente redirecionado para `www.dominio.com/nao-encontrado`.





<br><br>________________





### `notFoundMessage`

- Tipo: `string`
- Valor padrão: `'404 - Route not found'`

<br>

Define uma mensagem que será exibida ao usuário caso a rota solicitada seja inválida ou não encontrada e não haja um redirecionamento definido via `notFoundRedirectTo`. Esta mensagem é apresentada diretamente ao usuário, informando-o sobre o estado da rota.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'notFoundMessage' => 'O endereço informado não foi encontrado ou é inválido.',  // Rota de redirecionamento

        '@main' => [
            // Configuração do endpoint principal
        ],

        '/nao-encontrado' => [
            '@main' => [
                // Configuração da rota "não encontrado"
            ],
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, caso o usuário acesse `www.dominio.com/produtos` a rota será considerada inválida pois não foi configurada. O usuário receberá a mensagem *"O endereço informado não foi encontrado ou é inválido."*.





<br><br>________________





### `forceRedirectTo`

- Tipo: `bool` ou `string`
- Valor padrão: `false`

<br>

Força o redirecionamento de uma rota para outra rota ou página, seja interna ou externa.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            'forceRedirectTo' => '/produtos-novo',  // Redireciona de "/produtos" para "/produtos-novo"
        ],

        '/produtos-novo' => [
            '@main' => [
                // Configuração da nova rota
            ],
        ],

        '/nosso-whatsapp' => [
            'forceRedirectTo' => 'https://api.whatsapp.com/send?phone=0000000000000',  // Redireciona para uma URL externa
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima:

- Caso o usuário acesse `www.dominio.com/produtos`, ele será automaticamente redirecionado para `www.dominio.com/produtos-novo`.

- Caso o usuário acesse `www.dominio.com/nosso-whatsapp`, ele será redirecionado para o link externo do WhatsApp.





<br><br>________________





### `namespace`

- Tipo: `string`
- Valor padrão: `''`

<br>

Altera o *namespace* para um caminho diferente do padrão, redirecionando para outra localização da classe controller.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota
            ],
        ],

        '/empresa' => [
            'namespace' => 'app\outros',  // Modifica o namespace para "app\outros"

            '@main' => [
                // Configuração da rota para a empresa
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, o *namespace* padrão para a rota `www.dominio.com/empresa` seria `app\controllers`, mas foi alterado para `app\outros`, possivelmente porque o arquivo da classe *controller* **Empresa** está localizado na pasta `app/outros`.





<br><br>________________





### `browserCache`

- Tipo: `array`
- Valor padrão: `[]`

<br>

Define se o conteúdo a ser retornado será armazenado em cache no navegador do usuário. Funciona apenas para saídas *view* e *file*.

<br>

**Configuração dos índices**

  | Índice | Tipo | Descrição |
  | --- | --- | --- |
  | **`[0]`** | `int` | A duração do cache em milissegundos. |
  | **`[1]`** | `string` | Opcional: As definições do cabeçalho Cache-Control. |

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'browserCache' => [4000, 'immutable, private'],  // Define que o cache terá a duração de 4000ms e será 'immutable, private'.

        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota para produtos
            ],
        ],

        '/empresa' => [
            'browserCache' => [],  // Desabilita o cache para a rota "/empresa"

            '@main' => [
                // Configuração da rota para a empresa
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

<br>

No exemplo acima, todos os endpoints das rotas serão armazenados em cache no navegador do usuário por *4000 ms*, com as propriedades `'immutable, private'`, exceto para a rota `www.dominio.com/empresa`, que teve o `browserCache` desabilitado (vazio).

<br>


```php
<?php

return [
    '/' => [
        'browserCache' => [4000],  // Define que o cache terá a duração de 4000ms e será 'immutable, private'.

        '@main' => [
            // Configuração do endpoint principal
        ],

        // Outros nodes ou endpoints
    ],
];
```

<br>

No exemplo acima, todos os endpoints das rotas serão armazenados em cache no navegador do usuário por *4000 ms*. Como o segundo índice foi omitido, então ele automaticamente irá definir como `'public'`





<br><br>________________





### `templateFile`

- Tipo: `string`
- Valor padrão: `'/app/templates/template.php'`

<br>

Define o caminho do arquivo de template que será utilizado para retornar a *view* HTML, caso o formato de saída da rota seja `view`.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        'templateFile' => '/app/template/template.php',  // Template padrão para todas as rotas

        '@main' => [
            // Configuração do endpoint principal
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota para produtos
            ],
        ],

        '/empresa' => [
            'templateFile' => '/app/template/template-empresa.php',  // Template específico para a rota "/empresa"

            '@main' => [
                // Configuração da rota para a empresa
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, todas as rotas utilizam o template localizado em `/app/template/template.php`, exceto a rota `www.dominio.com/empresa`, que utiliza o template localizado em `/app/template/template-empresa.php`.





<br><br>________________





### `viewFolder`

- Tipo: `string`
- Valor padrão: `'/app/views'`

<br>

Define o diretório onde os arquivos de *view* (HTML) estão localizados quando o `output` for definido como `view`.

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

        '/empresa' => [
            'viewFolder' => '/app/views-empresa',  // Define que a pasta que contém as views é '/app/views-empresa'

            '@main' => [
                // Configuração da rota para a empresa
            ],

            '@contato' => [
                // Configuração da rota para o contato da empresa
            ],

        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, os `nodes` e `endpoints` irão acessar as *views* no diretório padrão, com exceção da rota `www.dominio.com/empresa`, onde as *views* serão localizadas na pasta `/app/views-empresa`.





<br><br>________________





### `fileFolder`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define o diretório onde estão localizados os arquivos que serão acessados diretamente quando o `output` for definido como `file`, e não houver um *controller* especificado.

Esse parâmetro só é relevante quando o valor de `output` for `file`.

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

        '/images' => [
            'output' => 'file',  // Define que o tipo de saída será 'file'
            'fileFolder' => '/app/images/public',  // Pasta onde os arquivos estão localizados
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, a rota `/images` não possui um *controller* ou um `endpoint` definido, portanto, o sistema procurará os arquivos na pasta `/app/images/public`.

Se houver um arquivo chamado `logo.jpg` em `/app/images/public/logo.jpg`, a URL `www.dominio.com/images/logo.jpg` irá retornar esse arquivo.





<br><br>________________





### `isDownloadableFile`

- Tipo: `bool`
- Valor padrão: `false`

<br>

Se `true`, define que o arquivo acessado será tratado como um arquivo para download, ou seja, o navegador irá entender que o arquivo deve ser baixado ao invés de exibido. Se `false`, o arquivo será exibido diretamente no navegador (quando possível).

Esse parâmetro só é relevante quando o valor de `output` for `file`.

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

        '/images' => [
            'output' => 'file',  // Define que o tipo de saída será 'file'
            'fileFolder' => '/app/images/public',  // Pasta onde os arquivos estão localizados
            'isDownloadableFile' => true,  // Define que o arquivo é baixável
        ],

        // Outros nodes ou endpoints
    ],
];
```
No exemplo acima, ao acessar um arquivo na rota `/images`, o arquivo não será exibido diretamente no navegador, mas será forçado o download, devido à configuração de `isDownloadableFile` estar definida como `true`.





<br><br>________________





### `allowedFileExtensions`

- Tipo: `array`
- Valor padrão: `[]`

<br>

Define uma lista de extensões de arquivo que são permitidas para serem acessados. Se um arquivo solicitado não tiver uma extensão que esteja na lista definida, a rota será considerada inválida.

Esse parâmetro só é relevante quando o valor de `output` for `file`.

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

        '/images' => [
            'output' => 'file',  // Define que o tipo de saída será 'file'
            'fileFolder' => '/app/images/public',  // Pasta onde os arquivos estão localizados
            'allowedFileExtensions' => ['jpg', 'gif', 'png'],  // Define as extensões permitidas
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, ao acessar um arquivo na rota `/images`, o framework irá verificar a extensão do arquivo. Caso a extensão não seja uma das permitidas, como `jpg`, `gif` ou `png`, o arquivo não será acessado e a rota será considerada inválida.





<br><br>________________





### `permissionFailMessage`

- Tipo: `string`
- Valor padrão: `'Forbidden.'`

<br>

Define a mensagem de erro que será exibida quando o módulo **Permission** detectar que o usuário não tem permissão para realizar uma ação específica.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/area-do-usuario' => [
            'authTag' => 'login-area-usuario',  // Autenticação da área do usuário

            '@main' => [
                // Configuração para a página principal da área do usuário
            ],

            '/pedidos' => [
                '@main' => [
                    // Configuração para a rota de pedidos
                ],

                '@deletar' => [
                    'permissionFailMessage' => 'Você não tem permissão para esta ação.',  // Mensagem de erro para falta de permissão
                ],
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, se o usuário tentar deletar pedidos na rota `/area-do-usuario/pedidos/deletar`, ele será barrado se não tiver as permissões necessárias, e a mensagem personalizada *"Você não tem permissão para esta ação."* será exibida.

**Importante:** Essa configuração só funcionará se o módulo **Permission** estiver sendo utilizado dentro do método (como em `@deletar`), pois é esse módulo que gerencia e verifica as permissões do usuário.





<br><br>________________





### `validateMimeType`

- Tipo: `bool`
- Valor padrão: `true`

<br>

Define se o framework deve validar o tipo MIME de um arquivo antes de exibi-lo ou disponibilizá-lo para download. Essa verificação garante que o tipo real do arquivo corresponda ao esperado para sua extensão, ajudando a evitar a execução ou o download de arquivos maliciosos.

Os tipos MIME permitidos podem ser configurados no arquivo `app\config\mime-types.php`.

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

        '/images' => [
            'output' => 'file',  // Define que o tipo de saída será 'file'
            'fileFolder' => '/app/images/public',  // Pasta onde os arquivos estão localizados
            'validateMimeType' => false,  // Desabilita a validação.
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, caso `validateMimeType` esteja ativado (`true`), o framework verificará se o tipo MIME do arquivo corresponde ao esperado para sua extensão.

Por exemplo, se a configuração de tipos MIME especificar que um arquivo `.jpg` deve ter o tipo `image/jpg` ou `image/jpeg`, um arquivo `.exe` renomeado para `.jpg` será automaticamente bloqueado.





<br><br>________________





### `forceMimeType`

- Tipo: `array`
- Valor padrão: `[]`

<br>

Faz com que o framework ignore a auto detecção do tipo MIME de uma extensão, aplicando um tipo MIME forçadamente.

Esta configuração faz com que a configuração `validateMimeType` seja ignorada.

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

        '/images' => [
            'output' => 'file',  // Define que o tipo de saída será 'file'
            'fileFolder' => '/app/images/public',  // Pasta onde os arquivos estão localizados
            'forceMimeType' => [
                'js' => 'text/javascript' // Define um tipo MIME pra uma extensão.
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, a configuração `forceMimeType` irá aplicar o tipo MIME `text/javascript` para todos os arquivos com extensão `.js`, mesmo que a auto detecção do PHP identifique o arquivo com outro tipo MIME.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
