![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Trait `ListValidation`

Localizado em `galastri/modules/validation/traits/ListValidation.php`.

- A `trait` **ListValidation** contém métodos para validar lista de dados.

- Optou-se pelo formato de `trait` para permitir a reutilização do código em múltiplas classes validadoras.





<br><hr><br>





## Propriedades

Esta `trait` não possui propriedades.





<br><hr><br>





## Métodos

### restrictList()

```php
public function restrictList(int|string ...$valueList): self
{
    $this->validationChain[] = function () use ($valueList) {
        $value = $this->value;
        $valueList = Tools::arrayFlatten($valueList);

        if (!in_array($value, $valueList, true)) {
            $this->messageFlagValues = [$value, implode(', ', $valueList)];
            $this->throwError();
        }
    };

    return $this;
}
```

<br>

Testa se o valor faz parte de uma lista de valores permitidos. Caso não seja, uma exceção é lançada.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$valueList` | `array` | A lista de valores permitidos. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe de validação onde a `trait` foi importada.

<br>

- **FLAGS DO withMessage()**:

  - Este método lança uma exceção em caso de erro, cuja mensagem pode ser configurada pelo método `withMessage()`.

  - É(são) repassado(s) o(s) seguinte(s) valor(es) que pode(m) ser capturado(s) por flags `%` via `withMessage()`

    | Flag por posição | Descrição |
    | --- | --- |
    | `%1` | O valor testado. |
    | `%2` | A lista de valores permitidos. |





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)