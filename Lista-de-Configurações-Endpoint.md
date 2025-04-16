![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Lista de configurações

O framework é configurado por meio do arquivo de configuração de rotas, permitindo que cada rota tenha definições próprias de forma flexível.

As configurações são organizadas em quatro contextos: `route`, `node` e `endpoint`, que controlam o roteamento e o processamento de requisições, e `debug`, voltado para configurações de depuração.





<br><hr><br>





## Contexto `endpoint`

Este contexto abrange configurações específicas aplicadas a um `endpoint` determinado. Cada `endpoint` pode ter suas próprias definições, de forma independente, sem afetar outros `endpoints` do projeto.





<br><br>________________





### `method`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define um método alternativo para o `endpoint`, substituindo o método padrão que seria atribuído automaticamente com base no nome da rota.

Ao configurar esta opção, você pode especificar um método diferente para ser executado no `endpoint`, caso o nome do método padrão (gerado automaticamente a partir da rota) não seja adequado ou desejado.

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

        '/produtos' => [
            '@main' => [
                // Configuração da rota para a produtos
            ],

            '@listar' => [
                'method' => '@exibirProdutos', // Substitui o método padrão "listar" por "exibirProdutos"
            ],
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, o método padrão para a rota `www.dominio.com/produtos/listar` seria **`listar()`**, mas foi alterado para **`exibirProdutos()`**, conforme configurado no parâmetro `method`.

Assim, ao acessar a rota, o framework executará o método **`exibirProdutos()`** no lugar do **`listar()`**.





<br><br>________________





### `parameters`

- Tipo: `string`
- Valor padrão: `''`

<br>

Especifica os parâmetros de uma rota, que podem ser de dois tipos:

- **Parâmetro obrigatório `/`**<br>
  Indica um parâmetro que deve obrigatoriamente estar presente na URL. Caso contrário, a rota será considerada inválida pelo framework.

  - Definição: `/parâmetro`

<br>

- **Parâmetro opcional `/?`**<br>
  Indica um parâmetro opcional, que pode ser omitido na URL sem invalidar a rota.

  - Definição: `/?parâmetro`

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

        '/produtos' => [
            '@main' => [
                // Configuração da rota para a produtos
            ],

            '@listar' => [
                'parameters' => '/tipo/?ordem',
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

Na URL **`www.dominio.com/produtos/listar/todos/decrescente`**, `todos` e `decrescente` são parâmetros. O primeiro é armazenado em `tipo`, enquanto o segundo é armazenado em `ordem`.

Se a URL não incluir `decrescente`, a rota continuará válida, pois `ordem` é um parâmetro opcional.

Já se `todos` for omitido, a rota será invalidada, pois `tipo` é um parâmetro obrigatório.

<br>

**Em resumo**

- ✅ `www.dominio.com/produtos/listar/todos/decrescente` → **Válido**
- ✅ `www.dominio.com/produtos/listar/novos` → **Válido**
- ✅ `www.dominio.com/produtos/listar/novos/crescente` → **Válido**
- ❌` www.dominio.com/produtos/listar` → **Inválido**





<br><br>________________





### `httpMethod`

- Tipo: `array`
- Valor padrão: `[]`

<br>

Define o comportamento do `endpoint` com base no tipo de requisição HTTP (como `GET`, `POST`, etc.), especificando o método da classe *controller* que será executado para cada tipo de requisição.

A configuração é definida no formato `tipo => @método`, onde:

- `tipo`: O tipo da requisição (`GET`, `POST`, `PUT`, etc.)
- `@método`: O nome do método da classe *controller* que será executado para aquela requisição.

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

        '/produtos' => [
            '@main' => [
                // Configuração da rota para a produtos
            ],

            '@cadastro' => [
                'httpMethod' => [
                    'GET' => '@listar'
                    'POST' => '@adicionar'
                    'DELETE' => '@remover'
                ]
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```

No exemplo acima, o `endpoint` `cadastro` terá comportamentos diferentes conforme o tipo de requisição HTTP:

- **`GET`**: irá executar o método `listar`.
- **`POST`**: irá executar o método `adicionar`.
- **`DELETE`**: irá executar o método `remover`.

Além disso, é importante observar que o método `cadastro` se torna opcional. Caso ele esteja presente na classe *controller*, ele será executado antes do método associado ao tipo de requisição. O fluxo de execução seria:

- **`GET`**: o método `cadastro` será executado e seus resultados passados para o método `listar`.
- **`POST`**: o método `cadastro` será executado e seus resultados passados para o método `adicionar`.
- **`DELETE`**: o método `cadastro` será executado e seus resultados passados para o método `remover`.

Isso é útil pois permite uma execução prévia antes do método da requisição.





<br><br>________________





### `viewFile`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define um arquivo de visualização (*view*) específico para o `endpoint`, ignorando o comportamento padrão de busca pelo arquivo de view.

Caso `viewFile` não seja definido, o framework buscará automaticamente um arquivo de `view` baseado na estrutura padrão do projeto, conforme o nome do `controller` e do `endpoint`.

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

        '@vendas' => [
            'viewFile' => '/app/viewsCustoms/venda.php' 
        ],

        '/produtos' => [
            '@main' => [
                // Configuração da rota para a produtos
            ],
        ],

        // Outros nodes ou endpoints
    ],
];
```
No exemplo acima, o `endpoint` `vendas` utilizará o arquivo de visualização definido em *viewFile* (`/app/viewsCustoms/venda.php`).

Caso `viewFile` não fosse definido, o framework buscaria a *view* no caminho padrão `/app/views/Index/vendas.php`.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
