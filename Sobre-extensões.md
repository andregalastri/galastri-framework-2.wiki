![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)





# Sobre extensões

Extensões, neste contexto, são classes que extendem as classes padrão do PHP, utilizando herança para fazer alterações e aprimoramentos.

<br>

As extensões ficam localizadas em `galastri/extensions`.

Na filosofia de programação do framework é entendido que uma classe é uma extensão se:

- Herda uma classe padrão do PHP com o intuito de realizar alterações ou melhorias em seu funcionamento.

- Tem como objetivo substituir a classe padrão do PHP para ser usada no framework.

- É desenvolvida especificamente para o framework, não sendo de terceiros.

<br>

É importante ressaltar que aqui não se está falando sobre extensões no sentido de bibliotecas ou códigos criados por terceiros. Nestes casos, deve-se usar a inclusão via **Composer**.





<br><hr><br>





## Arquivos que são extensões

Atualmente as extensões são:

- **`Exception.php`**<br>
  Classe altera o funcionamento da classe `Exception` padrão do PHP e implementa melhorias.
