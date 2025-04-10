![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)





# Lista de configurações

O framework é configurado por meio do arquivo de configuração de rotas, permitindo que cada rota tenha definições próprias de forma flexível.

As configurações são organizadas em quatro contextos: `route`, `node` e `endpoint`, que controlam o roteamento e o processamento de requisições, e `debug`, voltado para configurações de depuração.





<br><hr><br>





## Contexto `node`

Este contexto abrange configurações que se aplicam exclusivamente a um `node` específico.

As configurações dentro desse contexto são válidas apenas para o `node` em que foram definidas, ou seja, não permanecem ativas ao longo do caminho percorrido. Cada `node` pode ter suas próprias definições, sem que isso afete os demais nós da URL.





<br><br>________________





### `controller`

- Tipo: `string`
- Valor padrão: `''`

<br>

Define um *controller* alternativo para a rota, substituindo o *controller* padrão que seria atribuído automaticamente com base no nome da rota.

<br>

**Exemplo:**

```php
<?php

return [
    '/' => [
        '@main' => [
            // Configuração do endpoint principal
        ],

        '/empresa' => [
            'controller' => 'SobreNossaEmpresa',  // Define o controller como "SobreNossaEmpresa"

            '@main' => [
                // Configuração da rota para a empresa
            ],

            '/contato' => [
                '@main' => [
                    // Configuração da rota para "contato"
                ],
            ],
        ],

        // Outros nodes ou endpoints
    ],
];

```

No exemplo acima, o *controller* padrão para a rota `www.dominio.com/empresa` seria **Empresa**, mas foi alterado para **SobreNossaEmpresa**, permitindo que o nome do arquivo da classe seja `SobreNossaEmpresa.php`.

Porém, para a rota `www.dominio.com/empresa/contato`, o *controller* padrão permanece como sendo o mesmo nome da parte `/contato`, ou seja, **Contato**.

Lembre-se de que a configuração `controller`, não altera o padrão do *namespace* das classes posteriores. Ele altera apenas o nome da classe *controller* (e consequentemente o nome do arquivo contendo a classe), mas as demais rotas permanecem conforme o padrão.
