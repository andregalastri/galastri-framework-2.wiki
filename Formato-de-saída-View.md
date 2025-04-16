![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Formato de saída

O formato de saída no framework define como os dados processados, mensagens ou arquivos serão retornados ao *client*.





<br><hr><br>





# View

A *view* é um formato de saída que exige um *controller*. Os dados acessados pela classe **View** passam por verificações para garantir que a saída seja um HTML.





<br><hr><br>





## Composição dos arquivos

### Arquivo *view*

- Localização padrão: `/app/views/`, com a estrutura de pastas do controller.

**Exemplo:**

Dada a URL:<br>
**`www.dominio.com/produtos/listar`**

Com um *controller* `Produtos` e método `lista`, espera-se a *view* `lista.php` em `/app/views/Produtos/lista.php`.

Este é o comportamento padrão, mas configurações de rota podem modificar esse comportamento.

<br>

### Arquivo de *template* (Opcional)
Um arquivo *template* pode ser usado como estrutura básica do *layout*, onde a *view* da rota é incluída.

Quando se define um *template*, todas as rotas apontam primeiro para ele, que contém a estrutura básica do layout. A *view* da rota pode, então, ser importada dentro deste *template* para compor o conteúdo dentro da estrutura.





<br><hr><br>





## Templating

O *templating* é feito diretamente em PHP. A classe **PhpEngine** cria o objeto **`$g`**, que armazena os dados do *controller* e possui métodos para incluir arquivos externos.

Motores de *templating* como **Twig** e **Latte** podem ser futuramente adicionados.





<br><hr><br>





Esse é o fluxo básico de processamento de uma *view* no **Galastri Framework**.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
