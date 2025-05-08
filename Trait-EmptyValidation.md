![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Trait `EmptyValidation`

Localizado em `galastri/modules/validation/traits/EmptyValidation.php`.

- A `trait` **EmptyValidation** contém métodos para validar variáveis vazias.

- Optou-se pelo formato de `trait` para permitir a reutilização do código em múltiplas classes validadoras.





<br><hr><br>





## Propriedades

Esta `trait` não possui propriedades.





<br><hr><br>





## Métodos

### denyNull()

```php
public function denyNull(): self
{
    $this->validationChain[] = function () {
        if ($this->value === null) {
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o valor é estritamente `null`. Caso seja, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe de validação onde a `trait` foi importada.

<br>

- **FLAGS DO withMessage()**:

  - Nenhum valor é repassado para ser capturado por flags `%`





<br><br>________________





### denyEmpty()

```php
public function denyEmpty(): self
{
    $this->validationChain[] = function () {
        $value = trim($this->value);

        if ($value === null || $value === '' || (is_array($value) && count($value) === 0)) {
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o valor é estritamente `null`, uma *`string`* estritamente vazia ou uma *`array`* sem nenhum valor. Caso seja, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe de validação onde a `trait` foi importada.

<br>

- **FLAGS DO withMessage()**:

  - Nenhum valor é repassado para ser capturado por flags `%`





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)