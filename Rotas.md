![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

# Rotas

Uma rota nada mais é do que o caminho de uma URL. No framework, este caminho deve, via de regra, apontar para uma classe *controller* e definir qual método desta classe será executado.

A URL é processada ignorando o domínio/subdomínio e dividindo o restante em partes fundamentais que determinam o comportamento do framework.

Esse comportamento é configurado no arquivo de rotas, localizado em `app/config/routes.php`.

<br><hr><br>

## Partes de uma URL

As partes da URL operam em contextos definidos no arquivo de configuração de rotas. Existem três contextos principais:

| Contexto | Descrição |
| --- | --- |
| **`node`** | Representa a parte da URL que define a *controller* a ser chamada. Por padrão, a `string` do `node` tem o mesmo nome da classe correspondente, convertida para PascalCase. No arquivo de configuração de rotas, toda chave iniciada com `/` indica um `node`. |
| **`endpoint`** | Representa o final da rota, indicando o método da *controller* que será executado. Por padrão, a `string` do `endpoint` tem o mesmo nome do método correspondente, convertido para camelCase. No arquivo de configuração de rotas, toda chave iniciada com `@` indica um `endpoint`. |
| **`route`** | Representa toda a URL (exceto o domínio), partindo do primeiro `node` até o `endpoint`. |

<br>

**Exemplo:**

Dada a URL a seguir:<br>
**`www.dominio.com/produtos/listar`**

<br>

E a seguinte configuração de rotas:

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',
        'output' => 'view',

        '@main' => [
            ...
        ],

        '/produtos' => [
            '@main' => [
                ...
            ],
            '@listar' => [
                ...
            ],
        ],
    ],
];
```

O framework processa a URL da seguinte forma:

1. **Identifica o `node`**

    - A primeira parte da URL é `produtos`. O framework busca no arquivo de configuração e encontra a chave `/produtos`.

    - O caractere `/` indica que `produtos` é um `node`, ou seja, corresponde a uma classe *controller* chamada **`Produtos`**.

2. **Identifica o `endpoint`**

    - A segunda parte da URL é `listar`. Dentro do `node` `/produtos`, o framework busca pela chave correspondente e encontra `@listar`.

    - O caractere `@` indica que `listar` é um `endpoint`, ou seja, um método dentro da classe **`Produtos`**, chamado **`listar()`**.

3. **Executa o método `listar()`**

    - O framework executa o método **`listar()`** da classe **`Produtos`**, processando os dados e retornando o resultado ao usuário.

<br>

Esse mecanismo permite um roteamento flexível e organizado, facilitando a estruturação das rotas dentro do framework.

<br>

## Partes adicionais

Apesar do `endpoint` representar o final da rota, a URL pode conter partes adicionais, como parâmetros e *query strings*. São elas:

| Nome | Descrição |
| --- | --- |
| **`parameters`** | Representam valores dinâmicos passados diretamente na URL, separados por `/`. Esses valores podem ser armazenados e utilizados pelo *controller*. |
| **`querystring`** | Representam valores passados após um `?`, geralmente usados para filtros e configurações. A estrutura padrão é **`?chave1=valor1&chave2=valor2`**. |

<br>

**Exemplo:**

Dada a URL a seguir:<br>
**`www.dominio.com/produtos/listar/todos`**

<br>

E a seguinte configuração de rotas:

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',
        'output' => 'view',

        '@main' => [
            ...
        ],

        '/produtos' => [
            '@main' => [
                ...
            ],
            '@listar' => [
                'parameters' => '/exibicao'
            ],
        ],
    ],
];
```

<br>

O framework irá processar a URL da mesma forma do primeiro exemplo, mas com uma execução adicional:

4. **Armazena os parâmetros**

    - A terceira parte da URL é `todos`. Dentro do `endpoint` `@listar`, está definida a configuração chamada `parameters`, cujo valor é `/exibicao`. O framework irá armazenar o valor `todos` dentro do parâmetro `exibicao`, que poderá ser usado dentro do método `listar`.

<br><hr><br>

## `Nodes` dinâmicos

Existem casos em que se deseja que `nodes` armazenem um valor dinâmico, em vez de representarem uma classe *controller* específica.

<br>

**Exemplo:**

Dada a URL a seguir:<br>
**`www.dominio.com/usuario/joe/painel`**

<br>

Observe que o valor `joe` não se trata do nome de uma classe *controller*, mas sim de um parâmetro que define o comportamento do `endpoint` `painel`. Neste caso, `joe` deve ser armazenado como um valor dinâmico e não interpretado como uma classe.

Mas qual classe será chamada neste caso? Isso é definido na configuração de rotas como um `node` dinâmico.

Veja a configuração de rotas abaixo:

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',
        'output' => 'view',

        '@main' => [
            ...
        ],

        '/usuario' => [
            '@main' => [
                ...
            ],
            
            '/?apelido' => [
                '@main' => [
                    ...
                ],
                '@painel' => [
                    ...
                ],
            ],
        ],
    ],
];
```

<br>

O processamento da URL ocorre como já mencionado, até a parte `usuario`. Porém, `joe` não corresponde a um `node` ou `endpoint` estático. Neste caso, o framework verifica se existe um `node` dinâmico, que sempre é definido com `/?` na configuração.

Na configuração acima, há um `node` dinâmico chamado `apelido`. Assim, o framework processa a parte `joe` da seguinte forma:

1. **Armazena o valor dinâmico**

    - A parte `joe` da URL é armazenada como o valor do parâmetro `apelido`, que ficará disponível para o `endpoint`.

1. **Identifica o `node` correto**

    - Como `joe` corresponde a um `node` dinâmico, o framework não busca uma classe *controller* chamada `Joe`, mas sim uma classe genérica chamada **`Apelido`**, que será responsável por processar qualquer valor passado nessa posição.

3. **Identifica e executa o método `painel()`**

    - O framework executa o método **`painel()`** da classe **`Apelido`**, utilizando o valor armazenado (`joe`) conforme necessário dentro do método.
<br>

Esse mecanismo permite que a segunda parte da URL aceite valores variados, tornando a rota flexível. O valor dinâmico fica disponível dentro do método **`painel()`**, permitindo comportamentos personalizados com base no parâmetro fornecido.





<br><hr><br>

## Organização dos *controllers*

As classes *controllers* são armazenadas em `app/controllers`. A estrutura dos arquivos deve refletir a configuração das rotas.

<br>

**Exemplo:**

Dada a URL a seguir:<br>
**`www.dominio.com/produtos/listar`**:

<br>

E a seguinte configuração de rotas:

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',
        'output' => 'view',

        '@main' => [
            ...
        ],

        '/produtos' => [
            '@main' => [
                ...
            ],
            '@listar' => [
                'parameters' => '/exibicao'
            ],
        ],
    ],
];
```
<br>

A classe correspondente estará em `app/controllers/Produtos.php` contendo o seguinte código:

```php
<?php
namespace app\controller;

class Produtos extends Controller
{
    protected function main(): array
    {
        // ...
    }

    protected function listar(): array
    {
        // ...
    }
}
```

<br>

Observe que o nome da classe *controller* e o nome do arquivo deverão ser os mesmos. Isso é necessário pois o autoloader do **Composer** irá buscar o arquivo com base no nome da classe.

<br>

Se houver aninhamento de `nodes`, a estrutura das pastas deve refletir essa hierarquia.

<br>

**Exemplo:**

Dada a URL a seguir:<br>
**`www.dominio.com/sobre/nossa-empresa/contato`**:

<br>

E a seguinte configuração de rotas:

```php
<?php

return [
    '/' => [
        'projectName' => 'Galastri Framework',
        'output' => 'view',

        '@main' => [
            ...
        ],

        '/sobre' => [
            '@main' => [
                ...
            ],

            '/nossa-empresa' => [
                '@main' => [
                    ...
                ],
                '@contato' => [
                    ...
                ],
            ],
        ],

    ],
];
```

A classe correspondente estará em `app/controllers/Sobre/NossaEmpresa.php` contendo o seguinte código:

```php
<?php
namespace app\controller\Sobre;

class NossaEmpresa extends Controller
{
    protected function main(): array
    {
        // ...
    }

    protected function contato(): array
    {
        // ...
    }
}
```

Essa organização garante um roteamento intuitivo e eficiente dentro do framework.
