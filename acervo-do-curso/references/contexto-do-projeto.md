# Contexto do projeto — acervo do curso

Camada de configuração desta skill. O `SKILL.md` descreve o método para qualquer curso; aqui fica o que é do
seu acervo. Preencha no `CONTEXTO-DO-PROJETO.md` (ou em `CONTEXTO_PROJETO`); o que faltar, o agente pergunta
na hora e oferece gravar.

## Campos usados

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
| --- | --- | --- | --- |
| `marca.nome` | nome da escola ou autor, para citar | Escola Exemplo | recomendado |
| `publico.principal` | quem é o aluno, para escolher aulas por persona | profissionais de saúde que querem atender online | recomendado |
| `oferta.produtos` | o curso em si e suas edições | Curso Fundamentos, turma 2026 | sim |
| `operacao.repositorio_ativos` | pasta onde o acervo mora (ver `ATIVOS_DIR`) | `ativos/curso/` | sim |
| `operacao.regras_do_projeto` | regras de leitura, escrita e descarte do acervo | arquivo de guardrails | não |
| `curso.nome` | nome do curso na citação | Fundamentos de Nutrição Esportiva | sim |
| `curso.estrutura` | nome e quantidade das unidades e das aulas, com o título de cada unidade | 8 módulos, 52 aulas; M1 Introdução (4)… | sim (a skill pode ajudar a montar) |
| `curso.escopo_oficial` | caminho do currículo canônico | `curso/Escopo/[ESCOPO] Curso.md` | sim; sem ele, é a primeira lacuna |
| `curso.indice_de_aulas` | caminho do índice (CSV ou Markdown) | `curso/[INDICE] Aulas.csv` | recomendado |
| `curso.transcricoes_dir` | pasta com transcrições por aula | `curso/Transcricoes/` | sim, para consultar |
| `curso.camadas` | camadas do curso e o que já foi gravado (ex.: conceitual gravada, prática por gravar) | conceitual: gravada; prática: planejada | recomendado |
| `curso.carga_horaria` | duração total e por unidade, ou caminho do relatório | 33h16 ou caminho | não |
| `curso.dossies` | caminhos de dossiê do curso, plataforma de marca, voz e personas | lista de caminhos | não |

Campos novos, criados para esta skill (grupo `curso`): `curso.nome`, `curso.estrutura`, `curso.escopo_oficial`,
`curso.indice_de_aulas`, `curso.transcricoes_dir`, `curso.camadas`, `curso.carga_horaria`, `curso.dossies`.

## Sem o campo

- Sem `curso.escopo_oficial`: declare que não há currículo canônico, responda só com o que as transcrições
  mostram (marcando a ressalva de camada) e ofereça montar o escopo pelo método de organização.
- Sem `curso.transcricoes_dir` ou índice: pergunte onde estão; sem eles, não resuma aula nenhuma.
- Sem `curso.camadas`: pergunte se há conteúdo ainda não gravado antes de afirmar que o curso "não cobre" algo.
- Sem `curso.estrutura`: reconstrua pela leitura do índice ou das pastas e confirme com o usuário antes de gravar.

## Tabela de fontes em ordem de precedência (preencher uma vez)

| # | Documento | Caminho | O que responde |
| --- | --- | --- | --- |
| 1 | Escopo oficial | [a preencher] | currículo canônico |
| 2 | Dossiê do curso | [a preencher] | tese central e mapa |
| 3 | Plataforma de marca | [a preencher] | essência, promessa, posicionamento |
| 4 | Voz e personas | [a preencher] | voz do professor e personas |
| 5 | Carga horária | [a preencher] | durações e aulas problemáticas |
| 6 | Análise das transcrições | [a preencher] | qualidade e retranscrições |
| 7 | Referências por aula | [a preencher] | livros, ferramentas e links citados |
| 8 | Sinergia fala × slide | [a preencher] | falado versus slide |

Registre também: colisões de nome já resolvidas (qual arquivo vale), aulas com transcrição truncada, pastas
de estrutura antiga que ficaram vazias e onde estão slides, vídeos e gravações brutas.
