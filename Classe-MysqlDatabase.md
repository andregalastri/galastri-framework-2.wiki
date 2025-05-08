![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Classe `MysqlDatabase`

Localizado em `galastri/modules/database/MysqlDatabase.php`.

- O módulo **MysqlDatabase** contém os métodos referente para conexão com o banco de dados MySQL.





<br><hr><br>









## Traits

```php
use traits\CoreDatabase {
    traits\CoreDatabase::setPort as private parentSetPort;
}
```

<br>

| Nome | Descrição |
| --- | --- |
| **`$CoreDatabase`** | Importa os métodos básicos para o funcionamento da classe de conexão com banco de dados.<br><br> O método *setPort()* da trait **CoreDatabase** precisa ser modificado, por isso, ele é renomeado para *parentSetPort()* e um novo método *setPort()* é criado para ser chamado em seu lugar. |





<br><hr><br>





## Constantes

```php
const DRIVER = 'mysql';
```

<br>

| Nome | Descrição |
| --- | --- |
| `DRIVER` | O nome do *driver* do banco de dados que se quer conectar. |





<br><hr><br>




## Propriedades

```php
private array $requiredConfigKeys = ['host', 'port', 'username', 'password', 'database'];
private array $requiredProperties = ['host', 'username', 'database'];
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

    $this->setHost($config['host']);
    $this->setPort($config['port']);
    $this->setDatabase($config['database']);
    $this->setUsername($config['username']);
    $this->setPassword($config['password']);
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





### setPort()

```php
public function setPort(string $port): self
{
    $this->port = empty($port) ? '' : 'port='.$port;
    return $this;
}
```

<br>

Armazena a porta de conexão com o banco de dados.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$port` | `string` | A poarte de conexão. |

<br>

- **RETORNO**:

  Retorna o próprio objeto da classe **MysqlDatabase**.

<br>

- **EXPLICAÇÃO**:

  - A *trait* **CoreDatabase** já possui um método `setPort()` genérico, mas no *driver* de conexão `mysql`, quando uma porta é definida é necessário que se inclua o termo `port=`.

  - Por conta disso, o método `setPort()` genérico foi renomeado para `parentSetPort()` e sua visibilidade tornou-se `private`, para que o usuário utilize o `setPort()` correto.





<br><br>________________





### connect()

```php
public function connect(): self
{
    $this->establishConnection(
        new \PDO (
            self::DRIVER.':host='.$this->host.';'.$this->port.' dbname='.$this->database,
            $this->username,
            $this->password,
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