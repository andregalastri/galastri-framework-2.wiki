![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)





# Visão Geral

O Galastri Framework tem como premissa a organização estruturada dos arquivos que compoem o site/app de forma que simule a organização de pastas, em que todos os arquivos ficam estruturados em pastas e subpastas seguindo um esquema similar ao das URLs de um servidor web. Isso é definido pela arquitetura que o framework se utiliza.





<br>





## Arquitetura

Utiliza-se uma variante da arquitetura MVC chamada **Thin Model MVC**, em que apenas *Controllers* e *Views* possuem estruturas e funcionalidades específicas e inerentes ao framework.

Ao menos até o momento, *Models* não possuem especificidades, podendo ser aplicadas pelo próprio *Controller* ou implementadas à vontade do usuário.

- ### Diretrizes de arquitetura

  - *Controllers* são arquivos contendo uma classe, cujo nome e funcionalidade devem seguir o conceito de **nós de rota**.

  - Os métodos das classes *Controller* devem serguir o conceito de **endpoints de rota**.

  - *Views* são os tipos de saída de dados que o framework responde à requisição do servidor, resultado do processamento da requisição pela *Controller*. Esta saída pode ser um HTML, uma saída JSON ou um arquivo qualquer.





<br>





## Paradigma de programação

Utiliza-se de uma variação da programação OOP chamada de programação orientada a classes (**Class-Oriented Programming**), em que os códigos devem estar sempre encapsulados em classes, mas sem a obrigatoriedades de se seguir os princípios da OOP, como polimorfismo ou herança, por exemplo. Ou seja, não há restrição quanto ao uso de classes estáticas, por exemplo.





<br>





- ### Diretrizes de programação

  **No desenvolvimento do framework**

  - O código deve estar em uma classe.

  - A classe pode ser estática ou instanciável.

  - Não utilizar herança. Preferir o uso de **composição** para criar um objeto da classe.

  **No uso do framework**

  - O código deve estar em uma classe *Controller*.

  - O processamento dos dados deve ocorrer no método que representa um *endpoint* do *Controller*.

  - Ao criar códigos externos para serem importados, <u>não</u> colocar em pastas como *app/Controller*. Crie novas pastas para organizar seus arquivos adicionais.

  - Cada arquivo deve conter apenas uma classe.

  - Importar usando `use` seguido do `namespace`e da `classe`. Minimizar ao máximo a importação usando `require` ou `include`.
