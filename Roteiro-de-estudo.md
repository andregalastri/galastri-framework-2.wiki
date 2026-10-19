> **Aviso:** Este conteúdo foi gerado por IA e está sendo revisado e corrigido por um humano.

# Roteiro de estudo — do ambiente à manutenção

O curso segue a ordem em que as dúvidas costumam aparecer para um colaborador: primeiro fazer funcionar, depois acompanhar uma requisição, depois alterar uma responsabilidade com conhecimento dos efeitos.

## Etapa 1 — Preparar e reconhecer

Leia [Ambiente local](/andregalastri/galastri-framework-2/wiki/Ambiente-local), [Visão geral](/andregalastri/galastri-framework-2/wiki/Vis%C3%A3o-Geral) e [Estrutura de pastas](/andregalastri/galastri-framework-2/wiki/Estrutura-de-pastas). Ao terminar, você deve conseguir abrir a aplicação de exemplo, explicar por que o servidor aponta para `public` e diferenciar a aplicação do núcleo.

**Verificação:** localize `public/index.php`, o bootstrap, a configuração de rotas, o controller inicial e a view que ele utiliza.

## Etapa 2 — Seguir uma requisição

Estude inicialização, bootstrap, `Galastri`, `Router`, `Config`, `Definition` e `Controller`. Não tente memorizar todos os métodos. Acompanhe uma URL específica e registre quais valores mudam a cada etapa.

**Verificação:** explique a diferença entre o nome do endpoint na URL, o método PHP resolvido e o método adicional associado ao verbo HTTP.

## Etapa 3 — Entender os contratos de saída

Compare View, JSON, arquivo, cache e streaming. O mesmo array do controller não passa por todos esses componentes; a classe de saída escolhida define o que será consumido.

**Verificação:** crie uma resposta JSON, uma página que use `$g->print()` e um arquivo produzido pelo controller. Mostre onde cada caminho se separa.

## Etapa 4 — Estudar os módulos com estado

Passe por entrada HTTP, validação, banco de dados, autenticação e permissões. Observe quais objetos podem ser instanciados e quais classes mantêm propriedades estáticas durante a requisição.

**Verificação:** explique a ordem inversa da cadeia de validação, a execução adiada de queries até `submit()` e a necessidade de chamar `create()` depois de configurar uma autenticação.

## Etapa 5 — Praticar manutenção

Use os laboratórios, a página de diagnóstico e o roteiro de contribuição. Um bom exercício é reproduzir um caso pequeno em `teste.php`, localizar o método responsável, formular uma alteração limitada e comparar os resultados antes e depois.

**Verificação:** descreva um contrato preservado, um caso corrigido e um teste que falharia antes da mudança.

## Como aproveitar a referência de classes

Os capítulos de classe são consultas de apoio ao curso. Procure a referência quando precisar saber se um método retorna um array, modifica estado, encerra a execução ou depende de configuração já carregada.

Ao estudar um método, pergunte também o que ele **não verifica**. Por exemplo: um parâmetro de rota pode estar presente e ainda conter um valor inválido para o negócio; uma resposta JSON pode estar bem formada e ainda carregar dados que a aplicação não deveria divulgar.

## Exercícios sem respostas decoradas

1. Por que incluir apenas `vendor/autoload.php` é diferente de incluir o bootstrap completo?
2. Uma rota configurada com `httpMethod` rejeita automaticamente todos os demais verbos?
3. O retorno de `main()` sempre participa de uma chamada a outro endpoint?
4. Um `onError()` de validação vale para regras colocadas antes ou depois dele?
5. Enviar `flush()` garante que o navegador receba um pacote naquele instante?

As respostas devem vir do fluxo do código e das experiências, não de suposições sobre outros frameworks.

---

[Início](/andregalastri/galastri-framework-2/wiki/Home) · [Roteiro de estudo](/andregalastri/galastri-framework-2/wiki/Roteiro-de-estudo) · [Base desta edição](/andregalastri/galastri-framework-2/wiki/Base-desta-edicao)
