![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `SqliteDatabase`

Localizado em `galastri/modules/database/SqliteDatabase.php`.

- O módulo **SqliteDatabase** contém os métodos referente para conexão com o banco de dados Sqlite.





<br><hr><br>









## Traits

```php
use traits\CoreDatabase;
```

<br>

| Nome | Descrição |
| --- | --- |
| **`$CoreDatabase`** | Importa os métodos básicos para o funcionamento da classe de conexão com banco de dados. |





<br><hr><br>





## Constantes

```php
const DRIVER = 'sqlite';
```

<br>

| Nome | Descrição |
| --- | --- |
| `DRIVER` | O nome do *driver* do banco de dados que se quer conectar. |





<br><hr><br>




## Propriedades

```php
private array $requiredConfigKeys = ['location'];
private array $requiredProperties = ['location'];
```

<br>

| Nome | Tipo | Descrição |
| --- | --- | --- |
| **`$requiredConfigKeys`** |  `array` | Define quais propriedades devem estar no arquivo de configuração. |
| **`$requiredProperties`** |  `array` | Define quais propriedades são obrigatórias para conexão com o banco de dados. |




<br><hr><br>





## Métodos

### __construct()

```php
public function __construct(?string $dbConfigName = null)
{
    $config = $this->resolveDatabaseConfig($dbConfigName);

    if (empty($config)) {
        return;
    }

    $this->setLocation($config['location']);
    $this->setOptions($config['options'] ?? []);
}
```

<br>

Verifica se as propriedades foram definidas e, estando corretas, armazena seus valores.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$dbConfigName` | `null` `string` | O chave que identifica a configuração no `/app/config/database.php`. |





<br><br>________________





### connect()

```php
public function connect(): self
{
    $this->establishConnection(
        new \PDO(
            self::DRIVER.':'.$this->location,
            null,
            null,
            $this->options
        )
    );

    return $this;
}
```

<br>

Estabelece a conexão com o banco de dados.

<br>

- **PARÂMETROS**:

  Este método não possui parâmetros.

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **MysqlDatabase**.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)