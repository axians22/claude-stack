---
name: seguranca
description: "Auditoria de segurança estática do projeto (OWASP Top 10 + STRIDE), sem ferramentas externas. Use quando o usuário pede revisão de segurança, auditoria ou análise de vulnerabilidades."
---

# /seguranca: auditoria estática local

Nada sai da máquina: sem scanners online, sem upload de código e sem instalar ferramentas sem perguntar.

## Passos

1. **Modelo da aplicação.** Pontos de entrada (rotas, CLIs, filas, webhooks), dados sensíveis, fronteiras de confiança e dependências. Desenhe em ASCII.
2. **STRIDE por fronteira:** falsificação de identidade, adulteração, repúdio, vazamento, negação de serviço e elevação de privilégio.
3. **OWASP Top 10**, com busca dirigida (Grep):
   - injeção (SQL, comando, path, template);
   - autenticação e sessão;
   - controle de acesso por recurso;
   - criptografia e segredos (chaves no código, `.env` versionado, logs com tokens);
   - configuração (CORS, headers, debug ligado);
   - componentes vulneráveis (versões no lockfile; pergunte antes de rodar `npm audit` ou `pip-audit`, porque eles consultam a internet);
   - SSRF, deserialização, upload de arquivos.
4. **Segredos no histórico:** `git log -p` filtrado por padrões de chave (sk-, ghp_, AKIA, BEGIN PRIVATE KEY).
5. **Desafie cada achado**: tente provar que é falso positivo antes de reportar. Mostre arquivo:linha e um cenário de ataque concreto.

## Relatório

Salve em `docs/claude-stack/seguranca-AAAA-MM-DD.md` com: achados por gravidade, evidência, impacto, correção e o que **não** foi coberto. Correções só com aprovação.

## Skills de apoio (terceiros)

Use só quando ajudar e se estiver instalada. É técnica dentro desta etapa: as regras abaixo e o `CLAUDE.md` do projeto vencem o que a skill de apoio disser, e os artefatos continuam em `docs/claude-stack/`.

- **`security-audit` (Cloudflare): o apoio principal desta etapa.** Use o método dela nos passos 1 a 5: só é achado o que cruza uma fronteira de confiança real, com principal afetado e resultado concreto; quem verifica um candidato nunca é quem o encontrou; o que depende de um fato fora do código vira `needs_validation`, sem gravidade; falta de defesa em camadas é nota de reforço, não vulnerabilidade.
  - Mudança pontual (o caso comum, por exemplo depois de mexer em autenticação ou upload): modo de orientação dela, sem criar pastas. O relatório é o desta skill.
  - Pedido de auditoria completa ou pen-test do projeto: modo completo dela, com as seis fases. Os artefatos ficam em `~/security-audit-skill/<projeto>/run-<N>`, fora do repositório, como ela exige; o relatório desta skill resume os confirmados e aponta para essa pasta.
  - Ela só executa código do projeto dentro de um sandbox do sistema sem rede. Sem sandbox, não execute: o candidato fica como `needs_validation`.
- `ponytail-audit`: segunda leitura do repositório inteiro (bugs, risco, carga, testes que faltam). Só relata.

## Regras do claude-stack (valem sempre)

- Tudo roda local. Não use WebFetch, WebSearch nem MCPs externos, e não envie código, diffs ou dados para serviços de terceiros.
- Não faça push, PR, merge, deploy ou publicação sem o usuário pedir explicitamente nesta conversa.
- Commits sem assinatura de IA: nunca adicione `Co-Authored-By`, "Generated with" ou similares.
- Não instale pacotes nem baixe nada sem perguntar antes.
- Salve artefatos em `docs/claude-stack/` dentro do projeto atual.
- Quando a decisão for do usuário, pergunte e recomende uma opção.
