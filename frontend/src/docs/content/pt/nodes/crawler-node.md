# Crawler

O nó **Crawler** realiza scraping de páginas web utilizando o FlareSolverr, com extração opcional de HTML por meio de seletores CSS. Utilize-o para web scraping e extração de conteúdo.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.html`, `$nodeLabel.url`, `$nodeLabel.status` e `$nodeLabel.extracted` no modo `extract` |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial do FlareSolverr em [Credenciais](../tabs/credentials-tab.md) |
| `crawlerUrl` | expression | URL a ser extraída (suporta expressões) |
| `crawlerWaitSeconds` | number | Segundos de espera antes do scraping (padrão: 0) |
| `crawlerMaxTimeout` | number | Tempo limite máximo em ms (padrão: 60000) |
| `crawlerMode` | string | `"basic"` devolve o HTML da página; `"extract"` também executa `crawlerSelectors` (predefinição: `"basic"`) |
| `crawlerSelectors` | array | Apenas no modo `extract`. Cada: `{ name, selector, attributes? }`; um seletor sem `name` é ignorado |

## Exemplo

```json
{
  "type": "crawler",
  "data": {
    "label": "scrapePage",
    "credentialId": "flaresolverr-credential-uuid",
    "crawlerUrl": "$userInput.body.url",
    "crawlerWaitSeconds": 2,
    "crawlerMode": "extract",
    "crawlerSelectors": [
      { "name": "title", "selector": "h1" },
      { "name": "links", "selector": "a.post-link", "attributes": ["href"] }
    ]
  }
}
```

`$scrapePage.extracted.title` é uma lista com um objeto `{"text": ...}` por cada elemento correspondente, e cada item de `$scrapePage.extracted.links` também inclui o seu `href`. `$scrapePage.html` contém o HTML da página em ambos os modos.

## Segurança de egress

- A URL do FlareSolverr armazenada na credencial deve utilizar `http://` ou `https://` e não pode resolver para um endereço link-local ou de metadados de nuvem. O conjunto recusado é `169.254.0.0/16`, `fe80::/10`, os endereços de metadados IPv6 da Alibaba Cloud e da AWS, e as formas de transição IPv6 que podem carregar um deles. Trata-se de uma lista de endpoints conhecidos, não de uma garantia sobre todos os provedores.
- Endereços de loopback e privados são permitidos intencionalmente, para que a configuração documentada `http://localhost:8191` e os nomes de serviço do compose, como `http://flaresolverr:8191`, continuem funcionando. A consequência é que este campo também pode ser apontado para qualquer outro serviço que o backend consiga alcançar nesses endereços, e a resposta retorna na saída do nó. O compartilhamento de credenciais não contém isso: qualquer usuário autenticado pode criar a sua própria credencial do FlareSolverr, portanto reter uma existente não altera nada. Os controles que de fato se aplicam são confiar nas pessoas que podem criar workflows e regras de rede que limitem o que o backend consegue alcançar.
- O Heym fixa o endereço resolvido antes de conectar, de modo que uma resposta DNS não pode mover a requisição para um endereço de metadados após a verificação. Proxies de ambiente são desativados enquanto a proteção está ativa, e redirecionamentos não são seguidos.
- A página que o FlareSolverr então busca para você é um salto separado que o próprio FlareSolverr resolve. O Heym não a inspeciona, portanto restringir onde o contêiner do FlareSolverr pode se conectar é responsabilidade da sua política de rede.
- Implantações auto-hospedadas confiáveis podem remover a regra de metadados com `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Mantenha o padrão em implantações hospedadas ou multi-inquilino.

## Relacionados

- [Tipos de nó](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Nó Playwright](./playwright-node.md) – Alternativa de automação de navegador
- [Aba Credenciais](../tabs/credentials-tab.md) – Adicionar credencial do FlareSolverr
