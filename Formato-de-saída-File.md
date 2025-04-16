![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Formato de saída

O formato de saída no framework define como os dados processados, mensagens ou arquivos serão retornados ao *client*.





<br><hr><br>





# File

O formato *file* não exige um *controller* por ele possui dois comportamentos possíveis:
- A busca direta pelo arquivo com base no mesmo caminho informado na URL
- A passagem da requisição por uma controller para pré-processamento antes da exibição do arquivo.





<br><hr><br>





## Busca direta

O arquivo é buscado em um diretório seguindo a estrutura de caminho da URL. A rota é seguida até o `endpoint`. A partir de então, todas as demais partes da URL são interpretadas como sendo o caminho do arquivo.

É importante definir a configuração `fileFolder` nas configurações de rota para que o framework saiba onde estão os arquivos a serem buscados.

**Exemplo**

Dada a URL:<br>
**`www.dominio.com/imagens/icones/empresa.jpg`**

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

        '/imagens' => [
            'output' => 'file',
            'fileFolder' => '/app/assets/imagens',
            'notFoundRedirectTo' => '/erro',
        ],

        '/erro' => [
            '@main' => [
                ...
            ],
        ],
    ],
];
```

A classe **File** irá processar a rota da seguinte forma:

- A rota `www.dominio.com/imagens` é definida como sendo uma rota que irá retornar um arquivo.

- Os arquivos estão armazenados em `/app/assets/imagens`.

- Não foi definido um método, portanto, nenhum *controller* será executado.

- O restante da URL `/icones/empresa.jpg` será o caminho buscado em `/app/assets/imagens`.

- Se o arquivo existir, ele será exibido. Caso contrário, o usuário será redirecionado para `www.dominio.com/erro`.

### Passagem pelo *controller*

Neste caso, antes do arquivo ser procurado, a rota passa por um *controller*. Isso é útil para processar dados de permissão de acesso, por exemplo, ou processar os parâmetros do `endpoint` para direcionar a exibição, ou ainda para se criar um arquivo do zero, como no caso de um gerador de imagens *captcha*.





<br><hr><br>





## Organização do fluxo de dados

Quando o conteúdo do arquivo já vem definido do *controller* ele já passa diretamente para a etapa de finalização em que se define se o arquivo será do tipo baixável ou se seu conteúdo será enviado de volta ao *client*.

Antes, porém, é necessário entender que há um fluxo de dados que ocorre caso o conteúdo não venha de um *controller*.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
