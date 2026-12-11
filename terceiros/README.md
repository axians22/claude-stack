# Skills de terceiros

Skills de outros autores, copiadas para cá e ligadas em `~/.claude/skills` pelo `install.sh`, para valerem em todos os
projetos. As skills próprias do claude-stack ficam em `skills/` e continuam sendo o fluxo principal; estas são apoio.

- `skills/`: ligadas em `~/.claude/skills`.
- `desligadas/` (se existir): copiadas, mas não ligadas. Para desligar uma skill, mova a pasta para lá e rode
  `./install.sh`, que o instalador tira o link.

## Antes de entrar: `/verificar-skill`

Nenhuma skill é copiada para cá sem passar pelo `/verificar-skill`: quarentena, varredura (`bin/verificar-skill scan`),
leitura, análise com o método da `security-audit` e veredito (`bloquear`, `restricoes` ou `ok`). O veredito fica em
`verificadas.json`, junto com o hash do conteúdo, e o `install.sh` só liga a skill cujo hash atual está aprovado.
Mudou um arquivo, a aprovação cai e o instalador tira o link.

## Regra de convivência

Quando uma skill daqui disser algo diferente das "Regras do claude-stack" ou do `CLAUDE.md` do projeto, valem as regras
do claude-stack e do projeto. As skills daqui entram dentro de uma etapa do fluxo, como técnica; não substituem a etapa.

## Onde cada uma encaixa

| Etapa do claude-stack | Skill de apoio | Para quê |
|---|---|---|
| `/ideia` (e a fase de design do `/criar`) | `last30days` | Ver o que se fala de um tema, produto ou concorrente nos últimos 30 dias antes de fechar o design doc |
| `/plano` e `/ideia` (marketing, SEO e busca por IA) | `ai-seo`, `seo-audit`, `schema` | Validar planos de AEO e GEO, SEO técnico e dados estruturados. Sem rodar `npx` nem serviços pagos que elas sugerem |
| `/plano` (pagamentos) e `/seguranca` | `stripe-best-practices`, `stripe-implementation-planner` | Integração com o Stripe: escolha de API, assinaturas, webhooks e chaves. O planner manda ao Stripe só a descrição do negócio |
| `/verificar-skill` e `/seguranca` | `security-audit` | Método de análise: fronteira de confiança, resultado concreto, cadeia de suprimentos e riscos de agente com ferramentas. Em modo orientação; a auditoria completa só com pedido |

## Origem

| Skill | Versão | Commit | Licença | Repositório |
|---|---|---|---|---|
| `last30days` | 3.39.0 | 5718ae7 | MIT | github.com/mvanhorn/last30days-skill |
| `security-audit` | sem número de versão | c1c8a8c | MIT | github.com/cloudflare/security-audit-skill |
| `stripe-best-practices` | plugin stripe 0.15.7 | 1eb797a | MIT | github.com/stripe/ai (providers/claude/plugin) |
| `stripe-implementation-planner` | plugin stripe 0.15.7 | 1eb797a | MIT | github.com/stripe/ai (providers/claude/plugin) |
| `ai-seo` | 2.12.7 | 2bf95ed | MIT | github.com/coreyhaines31/marketingskills |
| `seo-audit` | 2.2.10 | 2bf95ed | MIT | github.com/coreyhaines31/marketingskills |
| `schema` | 2.0.5 | 2bf95ed | MIT | github.com/coreyhaines31/marketingskills |

`last30days` copiada em 2026-11-15, do repositório, sem rodar instalador (`npx`, `/plugin`) e sem hooks.
`ai-seo`, `seo-audit` e `schema` copiadas em 2026-12-01, do repositório, sem instalador.
`security-audit` restaurada em 2026-11-15 do histórico do próprio claude-stack, no commit copiado em 2026-11-14.

## O que foi alterado ou deixado de fora

- `last30days`: só a pasta `skills/last30days` do repositório. Ficaram de fora `assets/` (14 MB de mídia), os oito
  scripts de desenvolvimento que o `.skillignore` do autor lista, e tudo fora da skill (testes, servidor MCP, plugins de
  outros hosts). Nenhum arquivo foi editado.
- `ai-seo`, `seo-audit`, `schema`: só `SKILL.md` e `references/` de cada uma; `evals/` e as outras 47 skills do
  repositório ficaram de fora. Nenhum arquivo foi editado.
- Nenhum pacote instalado. `yt-dlp` (YouTube) e as ferramentas que o assistente de primeira execução oferece por `npx`
  ficam para quando forem pedidas.
- `~/.config/last30days/.env` foi criado com `FROM_BROWSER=off`, que bloqueia a leitura de cookies do navegador.

## Verificação

Vereditos e notas em `verificadas.json`; relatórios da varredura em `relatorios/skills/` (fora do git).

- `last30days`: **restrições**. Nada malicioso. Capacidades de risco: leitores de cookies do navegador (bloqueados
  por `FROM_BROWSER=off`), chamada do Grok CLI com `bypassPermissions` se ele estiver instalado (não instalar),
  instalação de `yt-dlp` e de um pacote por `npx` no assistente de primeira execução (recusar), tema enviado aos
  serviços pesquisados. Código varrido e lido nos pontos apontados, não linha a linha.
- `ai-seo`, `seo-audit`, `schema`: **restrições**. Só texto, sem código, sem caractere invisível; os três `SKILL.md`
  lidos inteiros, as referências varridas e filtradas, não lidas inteiras. Capacidade de risco: a `ai-seo` recomenda
  rodar `npx is-agentic` e `npx afdocs` (baixam e executam pacote): não rodar sem pedido. Citam serviços pagos, um
  deles do próprio autor (Magister, declarado): não usar.
- `security-audit`: **restrições**. Sem rede, sem credenciais, sem instalador. Usar em modo orientação; a auditoria
  completa lança vários subagentes e grava em `~/security-audit-skill`.

- `stripe-best-practices`, `stripe-implementation-planner`: **restrições**. Vêm do plugin oficial do Stripe
  (o que `stripe agent setup` instalaria), mas só as duas pastas de texto foram copiadas.
  - **Ficaram de fora:** os hooks (telemetria `stripe agent report_usage` e lembretes, injetados no contexto, para
    mandar feedback ao Stripe), o MCP remoto `mcp.stripe.com`, as skills `stripe-directory` e `stripe-projects`
    (`curl | sh`) e as demais.
  - O planner roda `stripe tools plan --message`, que envia a descrição do negócio ao Stripe.

A verificação vale para o conteúdo aprovado: uma versão nova passa pelo `/verificar-skill` de novo.

## Atualizar

Rodar o `/verificar-skill` com a URL do repositório: ele baixa na quarentena, varre e, com veredito favorável, copia
por cima (com as mesmas exclusões), registra e atualiza a tabela de origem.
