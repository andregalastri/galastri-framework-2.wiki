![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)





# Sobre módulos

Módulos são ferramentas que oferecem facilidades e informações tanto ao usuário quanto para desenvolvimento do framework.

<br>

Os módulos ficam localizadoss em `galastri/modules`.

Na filosofia de programação do framework é entendido que uma classe é um módulo se:

- Oferece métodos para usos específicos, como manipulação de arquivos, debug ou performance.

- São funcionais para o framework, podendo ou não serem fundamentais para seu funcionamento, e também podem ser úteis para o usuário.





<br><hr><br>





## Arquivos que são módulos

Atualmente os módulos são:

- **`Tools.php`**<br>
  Classe contendo diversos métodos prontos que são de uso comum, como criação de pastas e arquivos e manipulação de dados.

- **`VarDump.php`**<br>
  Classe que permite gerar um relatório mais legível do `var_dump()`.
