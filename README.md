# acervo-do-curso

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Conteúdo editorial**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Organiza, consulta, cita e resume o acervo de qualquer curso ou formação (escopo oficial, transcrições por aula, índice, slides, carga horária, personas) a partir dos arquivos, nunca de memória, com as ressalvas que evitam erro: camada não gravada, transcrição truncada, homônimo que não é a fonte.

**Quando usar.** Use para "organiza o acervo do curso", "o que a aula X fala sobre", "resume a unidade", "pega a transcrição", "o curso cobre Y?", "quais aulas tratam de Z", "carga horária", "personas do curso".

**Quando não usar.** NÃO use para escrever o artigo (`redacao-editorial`), regra de marca (`identidade-de-marca`) nem arquivos soltos fora de um curso (`organizacao-do-acervo`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Aponte a pasta do curso (escopo, transcrições por aula, índice, slides).
2. Pergunte pelo que precisa: tema, aula, carga horária ou personas.
3. A skill responde só a partir dos arquivos e avisa de transcrição truncada ou camada não gravada.
4. Use a resposta como insumo para outra skill (artigo, material de apoio); ela não escreve o texto final.

## Exemplo

**Pedido ao agente:**

> Quais aulas do curso de nutrição esportiva falam de hidratação e qual a carga horária dessa unidade?

**O que você recebe:**

Tabela com as aulas que tratam do tema (número, título, trecho da transcrição que sustenta), carga horária somada da unidade conforme o escopo oficial e ressalvas: aula 7 sem transcrição completa, termo 'hidratação' usado em outro sentido na aula 12.

## O que vem no repositório

```
SKILL.md
references/
  contexto-do-projeto.md
  interface.md
  laboratorio-utm.md
  organizar-acervo.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `publico.principal` | quem compra/usa, em uma frase |
| `oferta.produtos` | lista curta com nome e para quem |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.regras_do_projeto` | arquivo de regras/guardrails do projeto, se houver |
| `curso.nome` | ver `references/contexto-do-projeto.md` da skill |
| `curso.estrutura` | ver `references/contexto-do-projeto.md` da skill |
| `curso.escopo_oficial` | ver `references/contexto-do-projeto.md` da skill |
| `curso.indice_de_aulas` | ver `references/contexto-do-projeto.md` da skill |
| `curso.transcricoes_dir` | ver `references/contexto-do-projeto.md` da skill |
| `curso.camadas` | ver `references/contexto-do-projeto.md` da skill |
| `curso.carga_horaria` | ver `references/contexto-do-projeto.md` da skill |
| `curso.dossies` | ver `references/contexto-do-projeto.md` da skill |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-acervo-do-curso
cd skill-acervo-do-curso
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `acervo-do-curso` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`organizacao-do-acervo`](https://github.com/clubmartech/skill-organizacao-do-acervo)
- [`pesquisa-de-mercado`](https://github.com/clubmartech/skill-pesquisa-de-mercado)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`sintese-de-pesquisa`](https://github.com/clubmartech/skill-sintese-de-pesquisa)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
