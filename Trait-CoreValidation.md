![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Trait `CoreValidation`

Localizado em `galastri/modules/validation/traits/CoreValidation.php`.

- A `trait` **CoreValidation** é a base que contém as propriedades e métodos para validar dados.

- Optou-se pelo formato de `trait` para permitir a reutilização do código em múltiplas classes validadoras.





<br><hr><br>





## Propriedades

```php
private array $validationChain = [];
private mixed $value = null;
private array $failMessage;
private array $messageFlagValues = [];
private array $additionalData = [];
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$validationChain`** |  `array` | O conjunto de validações e mensagens armazenados em **Closures** e em sequência. |
| **`$value`** |  `mixed` | O valor que será testado. |
| **`$failMessage`** |  `array` | A mensagem de erro usado pelo método `withMessage()`, formado pelas chaves:<br> [0]: A mensagem de texto.<br>[1]: O código do erro (opcional) |
| **`$messageFlagValues`** |  `array` | Dados que serão repassados ao método `withMessage()` para que eles substituam flags `%` que a mensagem opcionalmente contiver. |
| **`$additionalData`** |  `array` | Dados que serão repassados ao método `withMessage()` para que sejam repassados ao `Exception`, podendo ser recuperados através do método `getData()` dentro do `catch`. |





<br><hr><br>





## Métodos

### __construct()

```php
public function __construct()
{
    $this->failMessage = Message::get('VALIDATION_FAIL');
}
```

<br>

Inicializa o objeto já definindo uma mensagem de erro padrão.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.





<br><br>________________





### withMessage()

```php
public function onError(string $message, int|null|string $code = null, $additionalData = []): self
{
    $this->validationChain[] = function () use ($message, $code, $additionalData) {
        $this->additionalData = $additionalData;
        $this->failMessage = [$message, $code ?? $this->failMessage[1]];
    };

    return $this;
}
```

<br>

Cria um **Closure** que define uma mensagem de erro para caso o teste de validação anterior falhe.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$message` | `string` | A mensagem de erro. |
  | `$code` | `int` `null` `string` | O código do erro. |
  | `$additionalData` | `array` | Valores a serem repassados ao `catch` do `Exception`. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe de validação onde a `trait` foi importada.





<br><br>________________





### validate()

```php
public function validate(mixed $value): void
{
    $this->value = $value;

    if (empty($this->validationChain)) {
        return;
    }

    foreach (array_reverse($this->validationChain) as $validation) {
        $validation();
    }
}
```

<br>

Executa toda a cadeia de validação armazenada na propriedade `$validationChain`, testando o valor informado.

A execução ocorre na ordem inversa, ou seja, do último validador definido para o primeiro.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$value` | `mixed` | O valor que será testado. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### throwError()

```php
private function throwError(): void
{
    Validation::$displayError = true;

    if (Exception::hasFlags($this->failMessage[0])) {
        throw new Exception(
            $this->failMessage, $this->messageFlagValues, $this->additionalData
        );
    }
    
    throw new Exception(
        $this->failMessage, $this->additionalData
    );
}
```

<br>

Método interno que abstrai o lançamento de exceções.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **EXPLICAÇÃO**:

  - Este método, quando chamado, define que a propriedade `$displayError` da classe **Validation** é `true`.
  
    - Isso é necessário para sobrepor a configuração de rota `displayError`, que pode (e deve) estar como `false`, o que oculta as mensagens de erro.

    - Desta forma, a mensagem de erro definida pelo usuário é mostrada.

    - Esta sobreposição, porém, só tem efeito sobre a mensagem, as demais informações regidas pela configuração de rota `displayError` não são sobrepostas.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)