![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Json`

Localizado em `galastri/core/output/Json.php`.

- A classe **Json** é responsável retornar os dados processados pela *controller* em formato JSON.





<br><hr><br>





## Constantes

Esta classe não possui constantes.





<br><hr><br>





## Propriedades

Esta classe não possui propriedades.





<br><hr><br>





## Métodos

### __construct()

```php
private function __construct() {}
```

<br>

A classe **Json** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### run()

```php
public static function run(): void
{
    header('Content-Type: application/json');
    echo json_encode(Galastri::getControllerResponse(), JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
}
```

<br>

Retorna os dados retornados pela *controller* em formato JSON.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Este método não retorna dados.





<br><br>________________





### requiresController()

```php
public static function requiresController(): bool
{
    return true;
}
```

<br>

Define se o formato de saída requer ou não um *controller*. Isso é usado pela classe **Galastri** para verificar se o usuário definiu se um *controller* é obrigatório para o funcionamento do formato de saída. Neste caso aqui, o formato de saída *json* exige uma *controller*.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna sempre *true*.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)
