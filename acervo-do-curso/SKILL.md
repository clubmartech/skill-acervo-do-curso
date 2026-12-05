---
name: acervo-do-curso
description: >-
  Organiza, consulta, cita e resume o acervo de qualquer curso ou formação (escopo oficial, transcrições por aula, índice, slides, carga horária, personas) a partir dos arquivos, nunca de memória, com as ressalvas que evitam erro: camada não gravada, transcrição truncada, homônimo que não é a fonte. Use para "organiza o acervo do curso", "o que a aula X fala sobre", "resume a unidade", "pega a transcrição", "o curso cobre Y?", "quais aulas tratam de Z", "carga horária", "personas do curso". NÃO use para escrever o artigo (`redacao-editorial`), regra de marca (`identidade-de-marca`) nem arquivos soltos fora de um curso (`organizacao-do-acervo`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

## Antes de começar: contexto do projeto

Esta skill se adapta ao seu negócio pelo arquivo de contexto do projeto (`CONTEXTO-DO-PROJETO.md` na raiz
do projeto, ou o caminho em `CONTEXTO_PROJETO`). Campos que ela usa: `marca.nome`, `publico.principal`,
`oferta.produtos`, `operacao.repositorio_ativos`, `operacao.regras_do_projeto`, mais os campos do bloco
`curso.*` (nome, estrutura, escopo oficial, índice de aulas, pasta das transcrições, camadas,
carga horária). A lista completa e o comportamento sem cada campo estão em `references/contexto-do-projeto.md`.
Se o arquivo não existir ou faltar um campo necessário, pergunte ao usuário só o que faltar para a tarefa
atual e ofereça gravar no arquivo. Nunca invente valores.

# Acervo do curso — como organizar, onde está e como ler

O curso (ou a formação, mentoria, trilha, programa de treinamento) costuma ser o produto; quase todo conteúdo
da marca deriva dele. Quase toda pergunta sobre "o que o curso ensina" se responde abrindo o arquivo certo,
na ordem de precedência certa. Esta skill serve a qualquer curso: o nome das unidades (módulo, trilha, semana,
capítulo), a quantidade e os caminhos vêm do contexto do projeto (`curso.estrutura`), não do texto da skill.

## Ordem de precedência das fontes

1. **Escopo oficial** (currículo canônico: unidades, aulas, objetivo por unidade, descrição por aula), que vence tudo.
2. Dossiês (tese do curso, plataforma de marca, voz e personas).
3. Carga horária e análises de qualidade da transcrição.
4. Referências por aula e sinergia fala × slide.

Se um arquivo homônimo do escopo existir fora da pasta canônica, ele **não** é o escopo. Se o projeto ainda
não tem escopo oficial, essa é a primeira lacuna a declarar (e a primeira peça a organizar, ver abaixo).

## Organizar um acervo novo (ou bagunçado)

Use quando o curso ainda não tem estrutura estável. Em ordem, sem mover nem apagar nada antes de aprovar o plano:

1. **Inventário.** Liste o que existe: vídeos, transcrições, slides, roteiros, PDFs, planilhas, gravações brutas.
   Anote o que é fonte (gravado/escrito pelo autor) e o que é derivado (resumo, artigo, análise).
2. **Escopo oficial.** Se não houver, monte um único documento com unidades, aulas (título vigente e anterior),
   objetivo por unidade e descrição por aula, marcando o que é **gravado** e o que é **planejado**.
3. **Código estável por aula.** Um código que não muda quando o título muda (ex.: `M04-A06`, `U2-L3`,
   `sem03-aula02`); título vigente e título anterior ficam em colunas, para achar aula antiga pelo nome velho.
4. **Pasta por unidade e por aula**, com a mesma estrutura em todas: transcrição com timestamp (VTT/SRT),
   transcrição limpa em texto corrido (a que se lê e resume), metadados (título vigente, título anterior,
   duração, data de gravação) e, se houver, slides e materiais da aula.
5. **Índice geral em tabela** (CSV ou Markdown): código, título vigente, título anterior, unidade, pasta,
   arquivos da aula, duração, estado (gravada, planejada, truncada, retranscrita). Um índice por unidade
   com a duração de cada aula ajuda os resumos.
6. **Taxonomia de documentos** `[TIPO] Assunto` (`ESCOPO`, `DOSSIE`, `RELATORIO`, `GUIA`, `INDICE`, `PERFIL`),
   sem versão nem data no nome; a data e o histórico vão dentro do arquivo.
7. **Relatórios de qualidade**: carga horária por unidade, transcrições curtas ou truncadas, retranscrições
   feitas. Registrar o que já foi feito evita refazer.
8. **Colisão de nome.** Procure arquivos com o mesmo nome do escopo em outros lugares; mantenha um só, e
   registre no índice qual é o canônico e para onde foi o outro (descarte reversível, nunca apagar em definitivo).

Detalhes e modelos de índice: `references/organizar-acervo.md`.

## Como achar uma aula

1. **Por tema:** `grep` no índice de aulas (coluna de título, e a de título anterior) ou no índice da unidade
   provável. Só depois `grep -ril` nos textos limpos: os títulos resolvem a maioria dos casos sem varrer todas as aulas.
2. **Por número:** pasta da unidade → pasta da aula, ou o código estável no índice.
3. **Para citar:** "Unidade N, Aula NN — título" + caminho do texto. Trecho com timestamp quando a precisão
   importar (use o arquivo com timestamp).

Para ler e resumir, use o **texto limpo**; o arquivo com timestamp é para localizar o trecho.

## Ressalvas que mudam a conclusão

1. **Camada não gravada.** Se o curso tem uma camada conceitual gravada e uma prática por gravar (`curso.camadas`),
   ausência de um termo nas transcrições **não** prova que o curso não cobre. Toda análise de lacuna declara em
   que camada vale.
2. **Transcrição é fala, não texto publicável.** A voz da aula (interjeições, "a gente", "beleza?") é a do
   professor; o blog e o material escrito têm outra voz. Ao transformar aula em artigo, reescreva, não transcreva.
3. **Transcrição truncada** (aula com transcrição muito menor que a duração) não autoriza "a aula não fala disso":
   avise que a fonte está incompleta. Compare a duração do metadado com o tamanho do texto.
4. **Retranscrição já feita** se registra; não proponha refazer sem ler o relatório de qualidade.
5. **Estrutura antiga.** Pastas vazias ou de uma estrutura anterior são resíduo; o escopo oficial diz quantas
   unidades existem. Cuidado com contagens que incluem ou excluem a introdução.
6. Não atribua ao professor afirmação que não esteja na transcrição ou no escopo. Se não está no acervo, diga que não está.

## Tarefas típicas

- **"Resume a unidade N":** índice da unidade + objetivo no escopo + leitura dos textos limpos. Entregue por aula, com duração.
- **"O curso cobre X?":** escopo primeiro, depois títulos, depois textos. Responda com unidade/aula e a ressalva 1.
- **"Artigo a partir da aula":** confira duplicidade no site e no plano de artigos do projeto; depois `redacao-editorial`.
- **"Quais aulas para a persona Y":** use a matriz do dossiê de personas; não invente a matriz. Sem dossiê, diga que não existe.
- **"Organiza o acervo":** siga "Organizar um acervo novo"; entregue o plano e o índice como rascunho antes de mover qualquer arquivo.

## Referências

| Se a pergunta é… | Abra |
| --- | --- |
| campos do contexto, tabela de fontes em ordem de precedência a preencher e comportamento sem cada campo | [`references/contexto-do-projeto.md`](references/contexto-do-projeto.md) |
| modelo de pastas, índice, metadados e taxonomia de documentos | [`references/organizar-acervo.md`](references/organizar-acervo.md) |
| prática de UTM e atribuição para usar como atividade de aula | [`references/laboratorio-utm.md`](references/laboratorio-utm.md) |

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Escrever o artigo, verbete ou notícia | [`redacao-editorial`](../redacao-editorial/SKILL.md) |
| Voz, personas e valores da marca | [`identidade-de-marca`](../identidade-de-marca/SKILL.md) |
| Sintetizar muitas transcrições com rastro por afirmação | [`sintese-de-pesquisa`](../sintese-de-pesquisa/SKILL.md) |
| Organizar arquivos que não são de um curso | [`organizacao-do-acervo`](../organizacao-do-acervo/SKILL.md) |
| Saber qual skill de domínio cobre o tema de uma unidade | [`roteador-de-skills`](../roteador-de-skills/SKILL.md) |

## Guard-rails

Ler, citar e resumir: livre. O acervo do curso é somente leitura por padrão: escrever nele, mover ou renomear só com pedido explícito sobre arquivo ou pasta específicos, com plano aprovado e descarte reversível. Respeite as regras do projeto (`operacao.regras_do_projeto`), se houver.
