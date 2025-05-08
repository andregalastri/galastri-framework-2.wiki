![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Validation`

Localizado em `galastri/modules/Validation.php`.

- O módulo **Validation** é uma classe *factory* que instancia validadores específicos para diferentes tipos de dados, como *strings*, números e datas.

- Os validadores atualmente são:

  - **StringValidation**
  - **NumericValidation**
  - **DateTimeValidation**

<br>
<br>

> **IMPORTANTE**
> 
> **Esta classe não deve conter nenhuma lógica complexa, sendo que isto é função da classe de validação. Repasse de parâmetros, quando necessário, é aceito, mas é importante manter esta classe o mais limpa possível.**



<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

```php
public static bool $displayError = false;
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$displayError`** |  `bool` | Quando `false`, a exibição das mensagens de erro de validação segue a configuração de rota `displayErrors`. Quando `true`, o ErrorHandler ignora essa configuração e sempre exibe a mensagem de erro. |





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **Validation** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### string()

```php
public static function string(): StringValidation
{
    return new StringValidation();
}
```

<br>

Cria uma instância da classe **StringValidation**, usada para validar *strings*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros

<br>

- **RETORNO**:

  Retorna um objeto da classe **StringValidation**.





<br><br>________________





### number()

```php
public static function number(): NumericValidation
{
    return new NumericValidation();
}
```

<br>

Cria uma instância da classe **NumericValidation**, usada para validar números.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros

<br>

- **RETORNO**:

  Retorna um objeto da classe **NumericValidation**.





<br><br>________________





### dateTime()

```php
public static function dateTime(): DateTimeValidation
{
    return new DateTimeValidation();
}
```

<br>

Cria uma instância da classe **DateTimeValidation**, usada para validar data/hora.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros

<br>

- **RETORNO**:

  Retorna um objeto da classe **DateTimeValidation**.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)