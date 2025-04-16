![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Sobre o núcleo

O núcleo do framework é a parte mais fundamental do sistema. É ele que irá:

- Inicializar as configurações, checando se foram preenchidas corretamente.

- Gerenciar as rotas, formadas por *nodes* e *endpoints*.

- Aplicar as permissões de rota.

- Executar a programação feita pelo usuário.

- Retornar o resultado da requisição em um dos formatos de saída disponíveis.

<br>

O núcleo é localizado em `galastri/core` e é formado por vários arquivos contendo classes. Estas classes foram desenvolvidas para serem unidas pela classe principal **Galastri**.

Na filosofia de programação do framework é entendido que uma classe é parte do núcleo se:

- É obrigatória para o funcionamento do framework.

- É usada apenas pelo framework, não sendo uma ferramenta a ser usada pelo usuário.





<br><hr><br>





## Arquivos que formam o núcleo

Atualmente o núcleo é formado pelos seguintes arquivos:

- **`ErrorHandler.php`**<br>
  Classe que opera como gerenciador de erros personalizado.

- **`Galastri.php`**<br>
  Classe principal que unifica todas as outras.

- **`config/Config.php`**<br>
  Classe que gera, define e manipula as configurações possíveis pelo framework.

- **`config/Define.php`**<br>
  Classe que faz composição com a `Config`, definindo as configurações.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
