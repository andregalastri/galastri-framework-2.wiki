![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `DateTimeValidation`

Localizado em `galastri/modules/validation/DateTimeValidation.php`.

- O módulo **DateTimeValidation** contém métodos para validar datas/horas.





<br><hr><br>





## Traits

```php
use traits\CoreValidation {
    traits\CoreValidation::validate as private parentValidate;
}
use traits\EmptyValidation;
use traits\ListValidation;
```

<br>

| Nome | Descrição |
| --- | --- |
| **`CoreValidation`** | Importa os métodos básicos para o funcionamento da classe de validação.<br><br> O método *validate()* da trait **CoreValidation** precisa ser modificado, por isso, ele é renomeado para *parentValidate()* e um novo método *validate()* é criado para ser chamado em seu lugar. |
| **`EmptyValidation`** | Contém os métodos que validam se o valor é vazio. |
| **`ListValidation`** | Contém os métodos que validam se o valor faz parte de uma lista de valores possíveis. |





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
private string $format;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$format`** |  `string` | O formato de data/hora como `Y-m-d H:i:s` e similares. |





<br><hr><br>





## Métodos

### minDateTime()

```php
public function minDateTime(DateTime|string $minDateTime, ?string $format = null): self
{
    $this->validationChain[] = function () use ($minDateTime, $format) {
        $valueFormat = $this->format;
        $minFormat = $format ?? $valueFormat;

        $value = self::createDateTimeFromString($this->value, $valueFormat);
        $minDateTime = self::createDateTimeFromString($minDateTime, $minFormat);

        if ($value < $minDateTime) {
            $this->messageFlagValues = [$value->format($valueFormat), $minDateTime->format($valueFormat)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a data/hora informada é menor do que o mínimo definido. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$minDateTime` | `DateTime` `string` | A data/hora mínima que a data/hora testada pode ter. Aceita termos como `today`, `today +5 days`, etc. |
  | `$format` | `null` `string` | O formato da data/hora, como `Y-m-d H:i:s` e similares. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **DateTimeValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A data/hora testada. |
    | `%2` | A data/hora mínima. |





<br><hr><br>





### maxDateTime()

```php
public function maxDateTime(DateTime|string $maxDateTime, ?string $format = null): self
{
    $this->validationChain[] = function () use ($maxDateTime, $format) {
        $valueFormat = $this->format;
        $maxFormat = $format ?? $valueFormat;

        $value = self::createDateTimeFromString($this->value, $valueFormat);
        $maxDateTime = self::createDateTimeFromString($maxDateTime, $maxFormat);
        
        if ($value > $maxDateTime) {
            $this->messageFlagValues = [$value->format($valueFormat), $maxDateTime->format($valueFormat)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a data/hora informada é maior do que o máximo definido. Caso seja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$maxDateTime` | `DateTime` `string` | A data/hora máxima que a data/hora testada pode ter. Aceita termos como `today`, `today +5 days`, etc. |
  | `$format` | `null` `string` | O formato da data/hora, como `Y-m-d H:i:s` e similares. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **DateTimeValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A data/hora testada. |
    | `%2` | A data/hora máxima. |





<br><hr><br>





### dateTimeRange()

```php
public function dateTimeRange(DateTime|string $minDateTime, DateTime|string $maxDateTime, ?string $format = null): self
{
    $this->validationChain[] = function () use ($minDateTime, $maxDateTime) {
        $valueFormat = $this->format;
        $rangeFormat = $format ?? $inputFormat;

        $value = self::createDateTimeFromString($this->value, $valueFormat);
        $minDateTime = self::createDateTimeFromString($minDateTime, $rangeFormat);
        $maxDateTime = self::createDateTimeFromString($maxDateTime, $rangeFormat);
        
        if ($value < $minDateTime || $value > $maxDateTime) {
            $this->messageFlagValues = [$value->format($valueFormat), $minDateTime->format($valueFormat), $maxDateTime->format($valueFormat)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a data/hora está entre os dois valores definidos. Caso não esteja, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$minDateTime` | `DateTime` `string` | A data/hora mínima que a data/hora testada pode ter. Aceita termos como `today`, `today +5 days`, etc. |
  | `$maxDateTime` | `DateTime` `string` | A data/hora máxima que a data/hora testada pode ter. Aceita termos como `today`, `today +5 days`, etc. |
  | `$format` | `null` `string` | O formato da data/hora, como `Y-m-d H:i:s` e similares. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **DateTimeValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A data/hora testada. |
    | `%2` | A data/hora mínima. |
    | `%3` | A data/hora máxima. |





<br><hr><br>





### createDateTimeFromString()

```php
private function createDateTimeFromString(DateTime|string $value, ?string $format = null): DateTime
{
    if ($value instanceof DateTime) {
        return $value;
    }

    $format = $format ?? $this->format ?? 'Y-m-d H:i:s';

    if (is_string($value)) {
        try {
            $dateTime = new DateTime($value);     
            return $dateTime;
        } catch (\Exception) {
            $dateTime = DateTime::createFromFormat($format, $value);
            $errors = DateTime::getLastErrors();

            if (!$errors) {
                return $dateTime;
            }
        }
    }

    $this->messageFlagValues = [$value, $format];
    $this->failMessage = Message::get('VALIDATION_INVALID_DATETIME');
    $this->throwError();
}
```

<br>

Método responsável por verificar e converter uma `string` de data/hora para um objeto da classe **DateTime**. Se a `string` for inválida, lança uma exceção.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$value` | `DateTime` `string` | A data/hora que será convertida. Aceita termos como `today`, `today +5 days`, etc. |
  | `$format` | `null` `string` | O formato da data/hora, como `Y-m-d H:i:s` e similares. |

<br>

- **RETORNO**:

  Retorna um objeto da classe **DateTime** contendo a data/hora.

<br>

- **EXPLICAÇÃO**:

  - É verificado se `$value` já é um objeto **DateTime**. Caso sim, então não há nada a fazer e já retorna o próprio `$value`.

  - Caso seja apenas uma  *`string`* , então o valor deverá ser convertido para um objeto **DateTime**

  - É tentado criar um objeto **DateTime** sem informar formato. Isso é importante pois permite tentar criar o objetos através de termos naturais, como *"today"* ou *"+3 days"*, para datas relativas.

  - Se isso falhar, então é tentado criar uma data através do formato.

  - Se tudo falhar, então a exceção é lançada.





<br><hr><br>





### validate()

```php
public function validate(DateTime|string $value, string $format = 'Y-m-d H:i:s'): void
{
    $this->format = $format;
    $this->parentValidate($value);
}
```

<br>

Sobreposição ao método *validate()* da trait **CoreValidation** que permite informar o formato da data/hora. Porteriormente chama o método *validate()* original através do nome *parentValidate()*.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$value` | `DateTime` `string` | A data/hora que será convertida. Aceita termos como `today`, `today +5 days`, etc. |
  | `$format` | `null` `string` | O formato da data/hora, como `Y-m-d H:i:s` e similares. |

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)