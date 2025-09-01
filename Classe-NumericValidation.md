![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `NumericValidation`

Localizado em `galastri/modules/validation/NumericValidation.php`.

- O módulo **NumericValidation** contém métodos para validar números.





<br><hr><br>





## Traits

```php
use traits\CoreValidation;
use traits\EmptyValidation;
use traits\ListValidation;
```

<br>

| Nome | Descrição |
| --- | --- |
| **`CoreValidation`** | Importa os métodos básicos para o funcionamento da classe de validação. |
| **`EmptyValidation`** | Contém os métodos que validam se o valor é vazio. |
| **`ListValidation`** | Contém os métodos que validam se o valor faz parte de uma lista de valores possíveis. |





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

Esta classe não possui propriedades.





<br><hr><br>





## Métodos

### minValue()

```php
public function minValue(float|int $minValue): self
{
    $this->validationChain[] = function () use ($minValue) {
        $value = $this->value;

        if ($value < $minValue) {
            $this->messageFlagValues = [$value, $minValue];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o número é menor do que o mínimo definido. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$minValue` | `float` `int` | O valor mínimo que o número testado pode ter. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |
    | `%2` | O valor mínimo permitido. |





<br><br>________________





### maxValue()

```php
public function maxValue(float|int $maxValue): self
{
    $this->validationChain[] = function () use ($maxValue) {
        $value = $this->value;
        
        if ($value > $maxValue) {
            $this->messageFlagValues = [$value, $maxValue];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o número é maior do que o máximo definido. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$maxValue` | `float` `int` | O valor máximo que o número testado pode ter. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |
    | `%2` | O valor máximo permitido. |





<br><br>________________





### valueRange()

```php
public function valueRange(int $minValue, int $maxValue): self
{
    $this->validationChain[] = function () use ($minLength, $maxLength) {
        $value = $this->value;
        
        if ($value < $minValue || $value > $maxValue) {
            $this->messageFlagValues = [$value, $minValue, $maxValue];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o número está entre dois valores definidos. Caso não esteja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$minValue` | `float` `int` | O valor mínimo que o número testado pode ter. |
  | `$maxValue` | `float` `int` | O valor máximo que o número testado pode ter. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |
    | `%2` | O valor mínimo permitido. |
    | `%3` | O valor máximo permitido. |





<br><br>________________





### denyFloat()

```php
public function denyFloat(): self
{
    $this->validationChain[] = function () {
        $value = $this->value;

        if (is_float($value)) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o número é do tipo decimal/*float*. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |





<br><br>________________





### denyZero()

```php
public function denyZero(): self
{
    $this->validationChain[] = function () {
        $value = (int)$this->value;

        if ($value === 0) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }
    };
    
    return $this;
}
```

<br>

Testa se o número é zero. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |





<br><br>________________





### denyNegative()

```php
public function denyNegative(): self
{
    $this->validationChain[] = function () {
        $value = (int)$this->value;

        if ($value < 0) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }
    };
    
    return $this;
}
```

<br>

Testa se o número é menor do que zero. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **NumericValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)