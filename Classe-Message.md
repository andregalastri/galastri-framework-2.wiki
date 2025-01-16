![Logo do Galastri Framework](https://user-images.githubusercontent.com/49572917/112453870-df5b8700-8d36-11eb-9c31-0c3a628e5178.png)

# Classe `Message`

Localizado em `galastri/language/Message.php`.

- A classe **Message** tem como objetivo armazenar as mensagens de erro e exceção do framework.

- As mensagens são armazenadas em constantes públicas, através de `array` formado de duas chaves:

  | Nome | Descrição |
  | --- | --- |
  | **`[0]`** | Armazena a mensagem de erro. |
  | **`[1]`** | Armazena o código do erro. |

- O código do erro é o mesmo nome da constante.

- As mensagens de erro podem conter flags `%s`, de forma a serem substituídas por valores. Isso permite reaproveitar mensagens de erro em diversos contextos.

<br><hr><br>



## Constantes

Todas as constantes desta classe são apenas mensagens de erros do framework, não havendo a necessidade de descrevê-las aqui.

<br><hr><br>



## Propriedades

Esta classe não possui propriedades.

<br><hr><br>



## Métodos

Esta classe não possui métodos.
