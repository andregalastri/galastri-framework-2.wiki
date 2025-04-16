![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Fluxo de dados

O fluxo de dados no **Galastri Framework** refere-se à ordem em que a requisição será processada, desde o momento em que ela é recebida pelo servidor até a resposta final.





<br><hr><br>





## Recebimento da requisição

Quando o servidor recebe a requisição, ela é direcionada para o arquivo `index.php`, que realiza a inicialização básica do framework, conforme explicado na seção de [Inicialização](/andregalastri/galastri-framework-2/wiki/Inicializacao).





<br><hr><br>





## Processamento e configuração da rota

O próximo passo é processar a URL recebida, a fim de determinar a rota e organizar suas partes. A definição da rota e suas configurações determinam onde e como o processamento dos dados será realizado.

- A URL é dividida em parâmetros e `nodes` dinâmicos. Dados recebidos via **POST** não são organizados aqui, já que existe o módulo `HttpData`, responsável por capturá-los e organizá-los.


O processo completo de configuração e organização das rotas é detalhado na seção de [Rotas](/andregalastri/galastri-framework-2/wiki/Visão-Geral-Rotas).





<br><br>_______________





Processo realizado por:

- **Config** (para configurações gerais)
- **Router** (para roteamento)





<br><hr><br>





## Processamento das configurações

Após definir a rota e suas configurações, o framework realiza diversas verificações:

- Verifica se a configuração de redirecionamento está definida.

- Confirma se a opção de desativar o sistema temporariamente está ativa, interrompendo a execução se necessário.

Nesse ponto, os dados são repassados para o *controller*, e o método correspondente à rota é executado, incluindo o tratamento de métodos específicos para o tipo de requisição HTTP (quando houver).





<br><hr><br>





## Execução da *controller*

A *controller* executa o método associado à rota e, quando configurado, também executa o método adequado para o tipo de requisição HTTP (GET, POST, etc.).

A programação do usuário ocorre nesses métodos, que podem incluir importações de classes ou dados personalizados. Os dados processados devem ser retornados em uma `array`, a qual será utilizada na etapa de retorno de dados.

<br>

### Ordem dos métodos

1. Execução do Método da Rota: O primeiro passo é a execução do método da rota, que processa os dados necessários para a requisição. Os dados retornados por esse método são armazenados e ficam disponíveis para os métodos subsequentes.

2. Execução do Método para o Tipo de Requisição HTTP: Quando for configurado um  método correspondente ao tipo de requisição HTTP (por exemplo, get(), post(), etc.) ele é executado em seguida. Os dados retornados por esse método são anexados aos dados já armazenados do método da rota.

O resultado final será uma array contendo todos os dados processados, prontos para serem retornados e usados na etapa de saída.





<br><hr><br>





## Retorno dos dados

O fluxo é finalizado com a execução da classe responsável pelo formato de saída, que pode ser uma das seguintes:

| Nome | Descrição |
| --- | --- |
| **View** | Retorna os dados para um arquivo *view*, que gera um HTML. Os dados são armazenados no objeto `$g`, que oferece métodos para recuperar as informações processadas pela *controller*, além de permitir a importação de conteúdo de outros arquivos. |
| **Json** | Retorna os dados processados pela *controller* em formato JSON. |
| **File** | Retorna um arquivo com base no caminho fornecido. Se uma *controller* for definida, ela é executada antes de retorná-lo, permitindo verificações adicionais a respeito do arquivo. Pode-se retornar um arquivo diretamente ou usar o caminho informado na URL para gerenciar ou até gerar um arquivo. |





<br><hr><br>





Esse é o fluxo básico dos dados através do **Galastri Framework**, desde o momento em que a requisição é recebida até o retorno da resposta final.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
