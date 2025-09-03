![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `Database`

Localizado em `galastri/modules/Database.php`.

- O módulo **Database** é uma classe *factory* que instancia drivers de bancos de dados como MySQL e SQLite.

- Os drivers atualmente são:

  - **MySqlDatabase**
  - **SqliteDatabase**

<br>
<br>

> **IMPORTANTE**
> 
> **Esta classe não deve conter nenhuma lógica complexa, sendo que isto é função da classe do driver. Repasse de parâmetros, quando necessário, é aceito, mas é importante manter esta classe o mais limpa possível.**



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

A classe **Database** é uma classe estática, portanto, seu método ***__construct()*** é vazio e possui a visibilidade *private*.





<br><br>________________





### mysql()

```php
public static function createMysql(?string $dbConfigName = null): MySqlDatabase
{
    return new MySqlDatabase($dbConfigName);
}
```

<br>

Cria uma instância da classe **MySqlDatabase**, usada para conectar-se à bancos de dados MySQL.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$dbConfigName` | `null` `string` | O nome da chave que contém a configuração de conexão. |

<br>

- **RETORNO**:

  Retorna um objeto da classe **MySqlDatabase**.





<br><br>________________





### sqlite()

```php
public static function createSqlite(?string $dbConfigName = null): SqliteDatabase
{
    return new SqliteDatabase($dbConfigName);
}
```

<br>

Cria uma instância da classe **SqliteDatabase**, usada para conectar-se à bancos de dados MySQL.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$dbConfigName` | `null` `string` | O nome da chave que contém a configuração de conexão. |

<br>

- **RETORNO**:

  Retorna um objeto da classe **SqliteDatabase**.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)