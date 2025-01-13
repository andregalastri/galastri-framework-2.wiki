# Estrutura de pastas
O sistema de organização das pastas segue a seguinte estrutura:

```
app/
└── config/
└── controllers/
└── templates/
└── views/

galastri/
├── bootstrap/
│   └── files/
├── core/
│   └── config/
│       └── definitions/
├── extensions/
├── language/
├── misc/
└── modules/

logs/
public/
vendor/
```

<br><hr><br>

## Pasta `app`

É a pasta contendo os arquivos do site/app onde o desenvolvedor irá trabalhar.
Ela é separada da pasta do framework a fim de manter os arquivos do site/app mais organizados e de fácil gerenciamento.

- ### Subpasta `app/config`
  Contém as configurações do site/app, como:

  - Roteamento
  - Configurações gerais
  - Controllers e views
  - Debug

<br><hr><br>

## Pasta `galastri`

É a pasta contendo o framework em si.

<br>

> ***Nota:** Esta pasta não será o local principal onde o desenvolvedor criará seu site/app. Apesar de ser possível fazer modificações, isso pode acarretar problemas no framework. O desenvolvimento deve ser focado na pasta `app`*.

<br>

- ### Subpasta `galastri/bootstrap`
  Contém os inicializadores do framework.

- ### Subpasta `galastri/core`
  Contém o núcleo do framework, que junta todas as outras partes e processa suas funções.

- ### Subpasta `galastri/extensions`
  Contém extensões de classes do PHP, permitindo alterações nas classes padrão.

  **Não** se trata de extensões de terceiros. Estas devem ser incorporadas através do `composer`.

- ### Subpasta `galastri/language`

  Contém mensagens de erros em diversos idiomas.

- ### Subpasta `galastri/misc`

  Contém arquivos diversos que não se enquadram nas demais subpastas.

- ### Subpasta `galastri/modules`

  Contém ferramentas do framework, como:

  - Análise de dados
  - Análise de performance

<br><hr><br>

## Pasta `logs`

Armazena relatórios gerados pelo framework, como:
  - Relatórios de erros
  - Relatórios de performance

<br><hr><br>

## Pasta `public`

Pasta de acesso público.
Basicamente, onde estará a **index** do site/app.

<br><hr><br>

## Pasta `vendor`

Criada e gerenciada pelo `composer`.

<br><hr><br>
