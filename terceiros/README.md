# Skills de terceiros

Skills de outros autores, copiadas para cá e ligadas em `~/.claude/skills` pelo `install.sh`, para valerem em todos os
projetos. As skills próprias do claude-stack ficam em `skills/` e continuam sendo o fluxo principal; estas são apoio.

- `skills/`: ligadas em `~/.claude/skills`.
- `agents/`: ligados em `~/.claude/agents`.
- `desligadas/`: copiadas, mas não ligadas. Para ligar uma, mova a pasta para `skills/` e rode `./install.sh`; para
  desligar, mova para cá e rode de novo, que o instalador tira o link.

## Regra de convivência

1. **O claude-stack manda.** Quando uma skill daqui disser algo diferente das "Regras do claude-stack" (não enviar
   código a terceiros, não instalar sem perguntar, sem push sem pedido, commit sem assinatura de IA) ou do `CLAUDE.md`
   do projeto, valem as regras do claude-stack e do projeto.
2. **O fluxo é o do claude-stack**: `/ideia`, `/plano`, implementar, `/testar`, `/revisar`, `/seguranca`, `/entregar`.
   As skills daqui entram dentro de uma etapa, como técnica; não substituem a etapa.
3. **Artefatos em `docs/claude-stack/`** do projeto, mesmo quando a skill sugerir outro lugar (por exemplo
   `docs/superpowers/`).

## Onde cada uma encaixa

| Etapa do claude-stack | Skills de apoio | Para quê |
|---|---|---|
| `/ideia` | `brainstorming` | Explorar alternativas antes do design doc |
| `/plano` | `writing-plans`, `ui-ux-pro-max`, `ponytail` | Quebrar o plano em passos pequenos; decidir estilo, cor, tipografia e UX quando há interface; cortar o que ninguém pediu |
| Implementar (Fase 2 do `/criar`) | `test-driven-development`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `ponytail`, `ui-ux-pro-max`, `cavecrew` | Teste antes do código; executar o plano passo a passo, sozinho ou com subagentes; isolar o trabalho; a menor mudança que resolve; interface; subagentes de resposta curta |
| `/investigar` | `systematic-debugging` | Método de causa raiz, com rastreamento e espera por condição |
| `/testar` | `verification-before-completion` | Só dizer que passou depois de rodar e ver a saída |
| `/revisar` | `requesting-code-review`, `receiving-code-review`, `ponytail-review` | Pedir e receber revisão com rigor; achar código que não precisava existir |
| `/seguranca` | **`security-audit`** (a principal), `ponytail-audit` | Auditoria de segurança com reconhecimento, caça guiada por cobertura e verificação independente de cada achado; segunda leitura do repositório |
| `/cacar-bugs` | `ponytail-audit`, `ponytail-debt`, `security-audit` | Auditoria da área da vez; lista dos atalhos marcados com `shortcut:`; critério de achado de segurança |
| `/entregar` | `finishing-a-development-branch` | Fechar a branch. O push continua só com pedido explícito |
| Conversa | `caveman`, `ultracave`, `megacave`, `caveman-compress` | Respostas curtas; comprimir um arquivo de memória |
| Manutenção do próprio claude-stack | `writing-skills`, `diagnosing-superpowers`, `ponytail-help`, `ponytail-gain` | Escrever e testar skills; entender uma sessão que saiu errada; cartões de ajuda |

## Origem

| Conjunto | Versão | Commit | Licença | Repositório |
|---|---|---|---|---|
| `ui-ux-pro-max` | 2.15.0 | 6ae86f6 | MIT | github.com/nextlevelbuilder/ui-ux-pro-max-skill |
| `ponytail` e `ponytail-*` (6) | 5.3.3 | 96608e0 | MIT | github.com/DietrichGebert/ponytail |
| `last30days` (desligada) | 3.39.0 | f087650 | MIT | github.com/mvanhorn/last30days-skill |
| `scrapling` (desligada) | 0.5.1 | bb223f2 | BSD-3-Clause | github.com/D4Vinci/Scrapling |
| `caveman`, `ultracave`, `megacave`, `caveman-compress`, `cavecrew` e os 3 agentes `cavecrew-*` | 4.1.0 | b4ee71d | Apache-2.0 | github.com/JuliusBrussee/caveman |
| superpowers (14 ligadas, 1 desligada) | 7.0.2 | 22f0b46 | MIT | github.com/obra/superpowers |
| `security-audit` | sem número de versão | c1c8a8c | MIT | github.com/cloudflare/security-audit-skill |

Copiadas em 2026-11-14, dos repositórios, sem rodar instalador (`npx`, `/plugin`) e sem os hooks dos plugins.

## O que foi alterado ou deixado de fora

- **Hooks do ponytail, do caveman e do superpowers: fora.** Rodam a cada sessão ou turno. Sem eles, `/ponytail` e
  `/caveman` só ligam quando chamados.
- **`using-superpowers`: desligada.** É o texto que o hook do superpowers injeta em toda sessão: manda chamar uma skill
  antes de qualquer resposta e fazer `brainstorming` antes de planejar. Global, competiria com o fluxo do claude-stack
  e com projetos que pedem para não perguntar.
- **`last30days`: desligada, por risco.** Não foi encontrado nada malicioso, mas são cerca de 83 mil linhas de código
  que só passaram por varredura, não por leitura. Esse código inclui leitores do banco de cookies do Chrome, do Firefox
  e do Safari, lê chaves do ambiente, do Keychain e do `pass`, manda o tema pesquisado a vários serviços e o assistente
  de primeira execução instala pacotes por `npx`. Fica em `desligadas/` até alguém ler o código.
- **`scrapling`: desligada, a pedido.** A skill é só documentação, mas depende de `pip install "scrapling[all]"`, pacote
  que não foi auditado, e baixa um navegador. Fica em `desligadas/`.
- **`caveman-stats`: fora.** Depende do hook.
- **`security-audit`**: copiada sem alteração.
- **`ui-ux-pro-max`**: no `SKILL.md`, o caminho do script virou `${CLAUDE_SKILL_DIR}` e `python` virou `python3`; a
  pasta de testes saiu.
- **`last30days`**: sem a pasta de mídia (14 MB) e sem os scripts de desenvolvimento que o `.skillignore` dele lista.
- As skills do superpowers se citam como `superpowers:<nome>`, prefixo que só existe na instalação por plugin. Aqui o
  nome vale sem o prefixo.

## Verificação feita na cópia

`security-audit`: `SKILL.md` e `README.md` lidos por inteiro; os dois validadores em Node só usam `fs`, `path` e
`util` (sem rede e sem processos); os 65 testes dela passaram aqui. Os outros 13 textos de método foram varridos.

Leitura de todos os `SKILL.md` e agentes de ui-ux-pro-max, ponytail, last30days, scrapling e caveman, e de
`using-superpowers`, `diagnosing-superpowers` e do hook do superpowers. Varredura do restante (código Python,
JavaScript e shell, e os demais textos) por trechos ofuscados, execução dinâmica, leitura de arquivos sensíveis, envio
do ambiente e destinos de rede. Nada malicioso encontrado. Os pontos de atenção estão em
[../SEGURANCA.md](../SEGURANCA.md).

## Atualizar

Não há atualização automática. Para trazer uma versão nova: clone o repositório numa pasta temporária, compare com a
cópia daqui (`diff -r`), leia o que mudou em scripts e `SKILL.md`, copie, refaça os ajustes da seção acima e atualize a
tabela de origem. Nunca rode o instalador do repositório de origem.
