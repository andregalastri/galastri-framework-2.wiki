![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `StringValidation`

Localizado em `galastri/modules/validation/StringValidation.php`.

- O módulo **StringValidation** contém métodos para validar *strings*.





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

```php
const LOWER_ACCENTED_CHARS = 'àáâãäåçèéêëìíîïñòóôõöùúûüýÿŕ';
const UPPER_ACCENTED_CHARS = 'ÀÁÂÃÄÅÇÈÉÊËÌÍÎÏÑÒÓÔÕÖÙÚÛÜÝŸŔ';
const LOWER_EXTENDED_ACCENTED_CHARS = 'ẃṕśǵḱĺźǘńḿẁỳǜǹẽỹũĩṽŵŷŝĝĥĵẑẅẗḧẍæœ';
const UPPER_EXTENDED_ACCENTED_CHARS = 'ẂṔŚǴḰĹŹǗŃḾẀỲǛǸẼỸŨĨṼŴŶŜĜĤĴẐẄT̈ḦẌÆŒ';
const SPECIAL_CHARS = "¹²³£¢¬º\\\\\/\-,.!@#$%\"'&*()_°ª+=\[\]{}^~`?<>:;";

const CHAR_FLAGS = [
    '--numbers' => '0-9',
    '--numbersUtf8' => '\p{Nl}',
    '--letters' => 'a-zA-Z',
    '--lettersUtf8' => '\p{L}',
    '--words' => 'a-zA-Z\s',
    '--wordsUtf8' => '\p{L}\s',
    '--upperLetters' => 'A-Z',
    '--upperWords' => 'A-Z\s',
    '--upperLettersUtf8' => '\p{Lu}',
    '--upperWordsUtf8' => '\p{Lu}\s',
    '--lowerLetters' => 'a-z',
    '--lowerWords' => 'a-z\s',
    '--lowerLettersUtf8' => '\p{Ll}',
    '--lowerWordsUtf8' => '\p{Ll}\s',
    '--specialChars' => self::SPECIAL_CHARS,
    '--accentedLetters' => self::UPPER_ACCENTED_CHARS.self::LOWER_ACCENTED_CHARS,
    '--accentedWords' => self::UPPER_ACCENTED_CHARS.self::LOWER_ACCENTED_CHARS.'a-zA-Z\s',
    '--upperAccentedLetters' => self::UPPER_ACCENTED_CHARS,
    '--upperAccentedWords' => self::UPPER_ACCENTED_CHARS.'A-Z\s',
    '--lowerAccentedLetters' => self::LOWER_ACCENTED_CHARS,
    '--lowerAccentedWords' => self::LOWER_ACCENTED_CHARS.'a-z\s',
    '--extendedAccentedLetters' => self::UPPER_EXTENDED_ACCENTED_CHARS.self::UPPER_EXTENDED_ACCENTED_CHARS,
    '--extendedAccentedWords' => self::UPPER_ACCENTED_CHARS.self::LOWER_ACCENTED_CHARS.self::UPPER_EXTENDED_ACCENTED_CHARS.self::UPPER_EXTENDED_ACCENTED_CHARS.'a-zA-Z\s',
    '--upperExtendedAccentedLetters' => self::UPPER_EXTENDED_ACCENTED_CHARS,
    '--upperExtendedAccentedWords' => self::UPPER_ACCENTED_CHARS.self::UPPER_EXTENDED_ACCENTED_CHARS.'a-zA-Z\s',
    '--lowerExtendedAccentedLetters' => self::LOWER_EXTENDED_ACCENTED_CHARS,
    '--lowerExtendedAccentedWords' => self::LOWER_ACCENTED_CHARS.self::LOWER_EXTENDED_ACCENTED_CHARS.'a-zA-Z\s',
    '--spaces' => '\s',
];
```

<br>

| Nome | Descrição |
| --- | --- |
| **`LOWER_ACCENTED_CHARS`** | Define os caracteres minúsculos acentuados. |
| **`UPPER_ACCENTED_CHARS`** | Define os caracteres maiúsculos acentuados. |
| **`LOWER_EXTENDED_ACCENTED_CHARS`** | Define os caracteres extendidos minúsculos acentuados. |
| **`UPPER_EXTENDED_ACCENTED_CHARS`** | Define os caracteres extendidos maiúsculos acentuados. |
| **`SPECIAL_CHARS`** | Define os caracteres especiais. |
| **`CHAR_FLAGS`** | Define uma lista de flags comumente usadas para validação de caracteres em *strings*. |





<br><hr><br>





## Propriedades

Esta classe não possui propriedades.





<br><hr><br>





## Métodos

### minLength()

```php
public function minLength(int $length): self
{
    $this->validationChain[] = function () use ($length) {
        $value = $this->value;

        if (mb_strlen($value) < $length) {
            $this->messageFlagValues = [$value, $length, mb_strlen($value)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém o mínimo de caracteres definido. Caso não, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$length` | `int` | A quantidade mínima de caracteres. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | A quantidade mínima de caracteres. |
    | `%3` | A quantidade de caracteres da *`string`* testada. |





<br><hr><br>





### maxLength()

```php
public function maxLength(int $length): self
{
    $this->validationChain[] = function () use ($length) {
        $value = $this->value;
        
        if (mb_strlen($value) > $length) {
            $this->messageFlagValues = [$value, $length, mb_strlen($value)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém o máximo de caracteres definido. Caso não, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$length` | `int` | A quantidade máxima de caracteres. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | A quantidade máxima de caracteres. |
    | `%3` | A quantidade de caracteres da *`string`* testada. |





<br><hr><br>





### lengthRange()

```php
public function lengthRange(int $minLength, int $maxLength): self
{
    $this->validationChain[] = function () use ($minLength, $maxLength) {
        $value = $this->value;
        
        if (mb_strlen($value) < $minLength || mb_strlen($value) > $maxLength) {
            $this->messageFlagValues = [$value, $minLength, $maxLength, mb_strlen($value)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a quantidade de caracteres da *`string`* está entre os dois valores definidos. Caso não, então uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$minLength` | `int` | A quantidade mínima de caracteres. |
  | `$maxLength` | `int` | A quantidade máxima de caracteres. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | A quantidade mínima de caracteres. |
    | `%3` | A quantidade máxima de caracteres. |
    | `%4` | A quantidade de caracteres da *`string`* testada. |





<br><hr><br>





### allowChars()

```php
public function allowChars(string ...$chars): self
{
    return $this->validateCharset('allowChars', ...$chars);
}
```

<br>

Chama o método que verifica se a *`string`* contém apenas caracteres definidos como válidos. A *`string`* só pode ter os caracteres definidos, do contrário, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$chars` | `array` | Lista de caracteres permitidos. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | Os caracteres não permitidos contidos na  *`string`* . |





<br><hr><br>





### denyChars()

```php
public function denyChars(string ...$chars): self
{
    return $this->validateCharset('denyChars', ...$chars);
}
```

<br>

Chama o método que verifica se a *`string`* contém caracteres definidos como inválidos. Caso tenha, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$chars` | `array` | Lista de caracteres não permitidos. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | Os caracteres não permitidos contidos na  *`string`* . |





<br><hr><br>





### allowWords()

```php
public function allowWords(string ...$words): self
{
    return $this->validateCharset('allowWords', ...$words);
}
```

<br>

Chama o método que verifica se a *`string`* contém apenas palavras definidas como válidas. A *`string`* só pode ter as palavras definidas, do contrário, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$chars` | `array` | Lista de palavras permitidas. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As palavras não permitidos contidos na  *`string`* . |





<br><hr><br>





### denyWords()

```php
public function denyWords(string ...$words): self
{
    return $this->validateCharset('denyWords', ...$words);
}
```

<br>

Chama o método que verifica se a *`string`* contém as palavras definidas como inválidas. Caso tenha, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$chars` | `array` | Lista de palavras não permitidas. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As palavras não permitidas contidas na  *`string`* . |





<br><hr><br>





### requiredChars()

```php
public function requiredChars(mixed ...$charGroups): self
{
    if (empty($charGroups)) {
        throw new Exception(
            Message::get("VALIDATION_INVALID_REQUIRED_CHAR_CONFIG"),
        );
    }

    if (count($charGroups) === 2 && is_string($charGroups[0]) && (is_int($charGroups[1]) || ctype_digit((string) $charGroups[1]))) {
        $charGroups = [[$charGroups[0], (int) $charGroups[1]]];
    }

    $this->validationChain[] = function () use ($charGroups) {
        $value = $this->value;

        foreach ($charGroups as $group) {
            if (!is_array($group) || count($group) !== 2 || !is_string($group[0]) || !is_int($group[1])) {
                throw new Exception(
                    Message::get("VALIDATION_INVALID_REQUIRED_CHAR_CONFIG"),
                );
            }

            [$dataset, $minimum] = $group;

            $dataset = self::CHAR_FLAGS[$dataset] ?? $dataset;

            $regex = '/['.$dataset.']/u';
            preg_match_all($regex, $value, $matches);

            $count = count($matches[0] ?? []);

            if ($count < $minimum) {
                $this->messageFlagValues = [$value, $dataset, $minimum, $count];
                $this->throwError();
            }
        }
    };

    return $this;
}
```

<br>

Define um grupo de caracteres que são obrigatórios e suas respectivas quantidades. Caso a *`string`* não cumpra os requisitos dos caracteres e suas respectivas quantidades, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$charGroups` | `mixed` | Possui dois modos.<br>**1º modo:** O primeiro parâmetro contendo uma *`string`* com o *charset* requerido e o segundo parâmetro um inteiro com a quantidade necessária deste charset.<br>**2º modo:** Vários parâmetros contendo *arrays*, sendo que cada array é formada pela primeira chave contendo uma *`string`* com o *charset* requerido e a segunda chave contendo um inteiro com a quantidade necessária deste charset. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | Os caracteres requeridos. |
    | `%3` | A quantidade requerida. |
    | `%4` | A quantidade encontrada na *`string`*. |

<br>

- **EXPLICAÇÃO**:

  - Testa se o `$charGroups` está preenchido.

  - Verifica se o `$charGroups` foi configurado no **1º modo**:

    - Se foram passados exatamente 2 parâmetros.
    - Se o primeiro parâmetro é uma *`string`* (contendo o charset requerido).
    - Se o segundo parâmetro é um inteiro (contendo a quantidade requerida).

  - Caso as condições do 1º modo sejam cumpridas, então recria o `$charGroups` transformando-o em algo compatível com o 2º modo, ou seja, uma array dentro de outra array, sendo que a segunda array possui duas chaves

    - [0]: Uma *`string`* contendo os caracteres requeridos.
    - [1]: Um inteiro informando a quantidade requerida.

  - Isso é importante pois permite que o código de validação seja reaproveitado nos dois modos.

  - Caso o $charGroups já contenha arrays, significa que foi configurado no 2º modo:

    - Múltiplas arrays, separadas por vírgula.
    - Cada array contém duas chaves:

      - [0]: Uma *`string`* contendo os caracteres requeridos.
      - [1]: Um inteiro informando a quantidade requerida.

  - Sendo o `$charGroups` uma array em quaisquer dos modos, então um `foreach` permite verificar se as condições foram cumprimdas.

  - Os caracteres são colocados na variável `$dataset` e sua quantidade requerida na variável `$minimum`.

  - O regex é gerado e verificado.

    - Caso haja uma quantidade de correspondências menor que a quantidade requerida, lança uma exceção.





<br><hr><br>





### denyUpperCase()

```php
public function denyUpperCase(): self
{
    return $this->validateCase('upperCase');
}
```

<br>

Chama o método que verifica se a *`string`* contém letras maiúsculas. Caso tenha, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As letras maiúsculas encontradas na *`string`*. |





<br><hr><br>





### denyLowerCase()

```php
public function denyLowerCase(): self
{
    return $this->validateCase('lowerCase');
}
```

<br>

Chama o método que verifica se a *`string`* contém letras minúsculas. Caso tenha, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As letras minúsculas encontradas na *`string`*. |





<br><hr><br>





### isCpf()

```php
public function isCpf(): self
{
    $this->validationChain[] = function () {
        $value = $this->value;

        $isFormatted = preg_match('/^\d{3}\.\d{3}\.\d{3}-\d{2}$/', $value);
        $isNumericOnly = preg_match('/^\d{11}$/', $value);

        if (!$isFormatted && !$isNumericOnly) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }

        $digits = preg_replace('/\D/', '', $value);

        if (preg_match('/^(\d)\1{10}$/', $digits)) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }

        for ($position = 9; $position < 11; $position++) {
            $sum = 0;

            for ($i = 0; $i < $position; $i++) {
                $weight = ($position + 1) - $i;
                $sum += $digits[$i] * $weight;
            }

            $digit = (10 * $sum) % 11;
            $digit = $digit % 10;

            if ((int) $digits[$position] !== $digit) {
                $this->messageFlagValues = [$value];
                $this->throwError();
            }
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém um CPF válido. Caso não, lança uma exceção.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |

<br>

- **EXPLICAÇÃO**:

  - O método aceita dois formatos:

    1) *`String`* formatada no padrão `###.###.###-##`.
    2) Apenas números com 11 dígitos.

  - Caso o valor não esteja em nenhum destes formatos, uma exceção é lançada.

  - Em seguida remove todas as pontuações para validar os dígitos verificadores.
  
    - Caso sejam 11 dígitos sequenciais (ex: 111.111.111-11), uma exceção é lançada.
    - Caso o valor dos dígitos verificadores seja inválido, uma exceção é lançada.





<br><hr><br>





### isCnpj()

```php
public function isCnpj(): self
{
    $this->validationChain[] = function () {
        $value = $this->value;

        $isFormatted = preg_match('/^\d{2}\.\d{3}\.\d{3}\/\d{4}-\d{2}$/', $value);
        $isNumericOnly = preg_match('/^\d{14}$/', $value);

        if (!$isFormatted && !$isNumericOnly) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }

        $digits = preg_replace('/\D/', '', $value);

        if (preg_match('/^(\d)\1{13}$/', $digits)) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }

        $weights = [
            [5, 4, 3, 2, 9, 8, 7, 6, 5, 4, 3, 2],
            [6, 5, 4, 3, 2, 9, 8, 7, 6, 5, 4, 3, 2],
        ];

        for ($round = 0; $round < 2; $round++) {
            $sum = 0;
            $limit = 12 + $round;

            for ($i = 0; $i < $limit; $i++) {
                $sum += $digits[$i] * $weights[$round][$i];
            }

            $digit = ($sum % 11 < 2) ? 0 : 11 - ($sum % 11);

            if ((int) $digits[$limit] !== $digit) {
                $this->messageFlagValues = [$value];
                $this->throwError();
            }
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém um CNPJ válido. Caso não, lança uma exceção.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |

<br>

- **EXPLICAÇÃO**:

  - O método aceita dois formatos:

    1) *`String`* formatada no padrão `##.###.###/####-##`.
    2) Apenas números com 14 dígitos.

  - Caso o valor não esteja em nenhum destes formatos, uma exceção é lançada.

  - Em seguida remove todas as pontuações para validar os dígitos verificadores.
  
    - Caso sejam 11 dígitos sequenciais (ex: 00.000.000/0000-00), uma exceção é lançada.
    - Caso o valor dos dígitos verificadores seja inválido, uma exceção é lançada.





<br><hr><br>





### isEmail()

```php
public function isEmail(): self
{
    $this->validationChain[] = function () {
        $value = $this->value;

        if (!is_string($value) || !filter_var($value, FILTER_VALIDATE_EMAIL)) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém um email válido. Caso não, lança uma exceção.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |

<br>

- **EXPLICAÇÃO**:

  - O método se utiliza da função `filter_var()` nativa do PHP para validação.





<br><hr><br>





### isPhone()

```php
public function isPhone(): self
{
    $this->validationChain[] = function () {
        $value = $this->value;

        if (!is_string($value)) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }

        $patternList = [
            '/^(\+55\s?)?(\(?\d{2}\)?\s?)?9\d{4}[-\s]?\d{4}$/',
            '/^(\+55\s?)?(\(?\d{2}\)?\s?)?[2-5]\d{3}[-\s]?\d{4}$/',
            '/^0[3-9]00[-\s]?\d{3}[-\s]?\d{4}$/',
        ];

        $valid = false;

        foreach ($patternList as $pattern) {
            if (preg_match($pattern, $value)) {
                $valid = true;
                break;
            }
        }

        if (!$valid) {
            $this->messageFlagValues = [$value];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se a *`string`* informada contém um telefone válido. Caso não, lança uma exceção.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |

<br>

- **EXPLICAÇÃO**:

  - Existem três padrões permitidos, armazenado em `$patternList`:

    - [0]: Telefones celulares
    - [1]: Telefones fixos
    - [2]: Números especiais como 0300, 0800, etc.

  - É testado se o valor corresponde a um dos padrões. Se for, o `foreach` é encerrado e a variável `$valid` é tornada `true`. Caso `$valid` continue `false`, ou seja, o valor não corresponda a nenhum dos padrões, então uma exceção é lançada.






<br><hr><br>





### validateCharset()

```php
private function validateCharset(string $mode, string ...$datasets): self
{
    $modeList = ['allowChars', 'denyChars', 'allowWords', 'denyWords'];

    if (!in_array($mode, $modeList)) {
        throw new Exception(
            Message::get("VALIDATION_INVALID_MODE"),
            [
                $mode,
            ]
        );
    }

    if (empty($datasets)) {
        throw new Exception(
            Message::get("VALIDATION_WRONG_CONFIG"),
            [
                $mode,
            ]
        );
    }

    $this->validationChain[] = function () use ($mode, $datasets) {
        $value = $this->value;

        foreach ($datasets as &$data) {
            $data = self::CHAR_FLAGS[$data] ?? preg_quote($data);
        }
        unset($data);

        $modeList = [
            'allowChars' => '/[^'.implode($datasets).']/u',
            'denyChars' => '/['.implode($datasets).']/u',
            'allowWords' => '/^(?:'.implode('|', $datasets).')$/u',
            'denyWords'  => '/(?:'.implode('|', $datasets).')/u',
        ];

        preg_match_all($modeList[$mode], $value, $matches);


        if (!empty($matches[0])) {
            $this->messageFlagValues = [$value, implode(', ', array_unique($matches[0]))];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Método interno responsável por centralizar o teste de palavras e caracteres de uma *`string`*.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$mode` | `string` | O modo de comportamento da validação, podendo ser<br>- `allowChars`: Testa se o valor possui apenas os caracteres definidos.<br>- `denyChars`: Testa se o valor possui os caracteres definidos como inválidos<br>- `allowWords`: Testa se o valor possui apenas as palavras definidas.<br>- `denyWords`: Testa se o valor possui as palavras definidos como inválidos. |
  | `$datasets` | `array` | Os caracteres ou palavras válida ou inválidas. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As palavras ou caracteres na *`string`* que correspondem ao padrão do REGEX do modo. |

<br>

- **EXPLICAÇÃO**:

  - Testa se o modo escolhido não existe e se o $datasets está vazio. Lança exceções em caso positivo.

  - Aplica preg_quote() nas REGEX para garantir que os caracteres sejam passados corretamente.

  - Testa se houve correspondência ao REGEX definido pelo modo. Caso sim, lança uma exceção.






<br><hr><br>





### validateCase()

```php
private function validateCase(string $mode): self
{
    $modeList = [
        'upperCase' => '/[^\p{Ll}]/u',
        'lowerCase' => '/[^\p{Lu}]/u',
    ];

    if (!isset($modeList[$mode])) {
        throw new Exception(
            Message::get("VALIDATION_INVALID_MODE"),
            [
                $mode,
            ]
        );
    }

    $this->validationChain[] = function () use ($mode, $modeList) {
        $value = $this->value;

        preg_match_all('/[\p{L}]/u', $value, $allLetters);

        if (empty($allLetters[0])) {
            return;
        }

        preg_match_all($modeList[$mode], implode($allLetters[0]), $unmatches);

        if (!empty($unmatches[0])) {
            $this->messageFlagValues = [$value, implode(', ', array_unique($unmatches[0]))];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Método interno responsável por centralizar o teste de caracteres maiúsculos e minúsculos de uma *`string`*.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$mode` | `string` | O modo de comportamento da validação, podendo ser<br>- `upperCase`: Testa se há letras maiúsculas.<br>- `lowerCase`: Testa se há letras minúsculas. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **StringValidation**.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | A *`string`* testada. |
    | `%2` | As letras maiúsculas ou minúsculas encontradas na *`string`*, conforme definido pelo modo. |

<br>

- **EXPLICAÇÃO**:

  - Testa se o modo escolhido não existe e se o $datasets está vazio. Lança exceções em caso positivo.

  - Aplica preg_quote() nas REGEX para garantir que os caracteres sejam passados corretamente.

  - Testa se houve correspondência ao REGEX definido pelo modo. Caso sim, lança uma exceção.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)