# Organizar o acervo de um curso — modelos

Modelos para a seção "Organizar um acervo novo" do `SKILL.md`. Adapte os nomes das unidades ao curso
(`curso.estrutura`: módulo, trilha, semana, capítulo). Nada aqui é obrigatório; o que importa é que a estrutura
seja **a mesma em todas as aulas** e que o escopo oficial seja um só.

## Árvore sugerida

```
<pasta do curso>/
├── [INDICE] Arquivos e transcrições.md      # leia uma vez; explica a estrutura
├── [INDICE] Aulas do curso.csv              # uma linha por aula
├── 00 - Documentos Gerais/                  # escopo, dossiês e relatórios
├── 00 - Introducao/
├── 01 - <Unidade 1>/
│   ├── 00 - Apresentacao da unidade.pdf
│   ├── [INDICE] Unidade 01 - <nome>.md      # lista as aulas com a duração de cada uma
│   └── Aula 01 - <título vigente>/
│       ├── 01 - Transcricao.vtt             # com timestamps
│       ├── 01 - Transcricao limpa.txt       # texto corrido: use para ler e resumir
│       └── 01 - Metadados.json              # título vigente, título anterior, duração, gravação
└── NN - <Unidade N>/
```

Evite `:` e barras nos nomes de pasta; mantenha acentos só se o seu sistema de arquivos e suas ferramentas aceitarem.

## Colunas do índice de aulas (CSV)

| Coluna | Conteúdo |
| --- | --- |
| `codigo` | código estável da aula (ex.: `M04-A06`; `M00` para introdução) |
| `titulo` | título vigente |
| `titulo_anterior` | títulos antigos, para achar a aula pelo nome velho |
| `unidade` | número e nome da unidade |
| `pasta` | caminho relativo da pasta da aula |
| `vtt`, `txt`, `metadados` | caminhos dos arquivos |
| `duracao` | duração da gravação (hh:mm:ss) |
| `gravacao` | data ou "planejada" |
| `estado` | gravada, planejada, truncada, retranscrita |

## Documentos de apoio, em ordem de precedência

| # | Documento | Responde |
| --- | --- | --- |
| 1 | Escopo oficial | currículo canônico: unidades, aulas, objetivo por unidade, descrição por aula; separa o gravado do planejado |
| 2 | Dossiê do curso | tese central, lógica curricular, mapa do curso |
| 3 | Plataforma de marca | essência, promessa, posicionamento, público |
| 4 | Dossiê de voz e personas | voz do professor, persona do curso, personas auditadas |
| 5 | Relatório de carga horária | duração total, média, tabela por unidade, aulas problemáticas |
| 6 | Análise das transcrições | qualidade da transcrição aula por aula; retranscrições feitas |
| 7 | Referências por aula | livros, ferramentas e links citados em cada aula |
| 8 | Sinergia fala × slide | o que foi falado versus o que estava no slide |

Nem todo curso terá todos. Os que faltam viram lacunas declaradas, não motivo para inventar.

## Materiais de apoio

Mantenha, no índice geral, onde estão: slides em PDF (legíveis por qualquer ferramenta) e slides editáveis
(formatos nativos de nuvem podem não ser legíveis localmente: use o PDF ou peça exportação), vídeos finalizados,
gravações brutas (por unidade), roteiros e o plano de artigos derivados do curso. Camada prática ainda não
gravada: registre a pasta vazia como "planejada", não como ausência de conteúdo.

## Checagens antes de dar o acervo por organizado

- Cada aula tem os três arquivos (ou o estado dela diz por quê não).
- A soma das aulas do índice bate com o escopo oficial.
- Aulas com transcrição muito menor que a duração estão marcadas como `truncada`.
- Existe um único escopo oficial; homônimos foram resolvidos e registrados.
- O plano de movimentação foi aprovado e o descarte foi reversível.
