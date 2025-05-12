![Logo do Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-header.png)





# Trait `BrowserCache`

Localizado em `galastri/core/output/traits/BrowserCache.php`.

- A `trait` **BrowserCache** contém métodos para verificar o armazenamento de conteúdos no cache do navegador.

- Optou-se pelo formato de `trait` para permitir a reutilização do código em múltiplas classes.





<br><hr><br>





## Propriedades

Esta `trait` não possui propriedades.





<br><hr><br>





## Métodos

### checkBrowserCache()

```php
private static function checkBrowserCache(string $currentContent): bool
{
    $browserCache = Config::get('browserCache');

    if (is_array($browserCache) && !empty($browserCache)) {
        $cacheDuration = $browserCache[0] ?? 0;
        $cacheControl = $browserCache[1] ?? 'public';

        if (!is_int($cacheDuration) || $cacheDuration < 0) {
            throw new Exception(
                Message::get('CACHE_INVALID_DURATION')
            );
        }

        if (!is_string($cacheControl)) {
            throw new Exception(
                Message::get('CACHE_INVALID_CACHE_CONTROL')
            );
        }

        $etag = md5($currentContent);
        $now = time();

        header('Cache-Control: ' . $cacheControl . ', max-age=' . $cacheDuration, true);
        header('Expires: ' . gmdate('D, d M Y H:i:s', $now + $cacheDuration) . ' GMT', true);
        header('ETag: "' . $etag . '"', true);
        
        header_remove('Last-Modified');

        $ifNoneMatch = $_SERVER['HTTP_IF_NONE_MATCH'] ?? '';
        $clientEtag = trim(stripslashes($ifNoneMatch), '"');

        if ($clientEtag === $etag) {
            header('HTTP/1.1 304 Not Modified');
            return true;
        }
    }

    return false;
}
```

<br>

Verifica se a configuração de rota `browserCache` foi configurada. Caso tenha, faz a validação se o conteúdo a ser mostrado teve alterações em relação ao conteúdo no cache do navegador do usuário, priorizando o conteúdo em cache ao invés de se baixar novamente o conteúdo.

<br>

- **PARÂMETROS**:

  | Parâmetro | Tipo | Descrição |
  | --- | --- | --- |
  | `$currentContent` | `string` | O conteúdo resultado de uma requisição em formato de *string*, que será comparado ao conteúdo em cache do navegador do usuário. |

<br>

- **RETORNO**:

  Retorna `true`, caso o conteúdo seja igual ao do cache do navegador ou `false`, caso o conteúdo seja diferente.

<br>

- **EXPLICAÇÃO**:

  - Verifica se a configuração `browserCache` está ativa.

  - Armazena o índice [0] como sendo a duração do cache e o índice [1] como sendo as opções de *Cache-Control*.

  - Gera um *ETag* em criptografia **md5** do conteúdo, transformando-o em uma *string* curta que representa o conteúdo. Este valor será comparado mais adiante com a *ETag* do navegador do usuario.

  - Gera os cabeçalhos contendo as definições do *Cache-Control*, o prazo de expiração e a *ETag*.

    - Também é removido o cabeçalho *Last-Modified*, que pode causar conflitos com as verificações de atividade do cache.

  - Armazena a *ETag* recebida do usuário (que é enviada automaticamente na requisição) através da chave `HTTP_IF_NONE_MATCH`.

  - Compara a ETag do usuário com a ETag do conteúdo gerado. Se forem iguais, então significa que o conteúdo armazenado em cache é válido e deverá ter prioridade no lugar de baixar um novo conteúdo.





<br><br><br>





![Rodapé da página Galastri Framework](https://raw.githubusercontent.com/wiki/andregalastri/galastri-framework-2/_img-footer.png)