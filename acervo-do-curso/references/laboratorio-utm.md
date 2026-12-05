# Laboratório: O rastro da campanha

Material autoral de prática, com dados fictícios. Use no curso se alguma unidade cobrir UTMs e atribuição, como atividade em aula ou tarefa para casa. Não é uma unidade publicada: adapte à plataforma e ao formato do curso.

**Objetivo verificável:** ao final, reconstruir uma URL de campanha com o padrão dado, isolar o efeito da quebra de origem e justificar o que os dados permitem concluir.

## Missão e dados

A equipe de marketing da empresa fictícia enviou o mesmo destino por dois canais. O painel separou a campanha em grafias diferentes e uma visita chegou sem origem.

Destino: `https://example.com/curso?ref=atlas`. Padrão desta prática: campanha `atlas-30`; newsletter com `utm_source=boletim&utm_medium=email`; publicação paga com `utm_source=linkedin&utm_medium=paid-social`. Use o padrão deste exercício, sem tratá-lo como convenção universal da plataforma.

| ID | Canal informado | Parâmetros coletados | Conversões fictícias |
|---|---|---|---:|
| A | newsletter | `utm_source=boletim&utm_medium=email&utm_campaign=atlas-30` | 2 |
| B | newsletter | `utm_source=boletim&utm_medium=email&utm_campaign=Atlas_30` | 1 |
| C | publicação paga | `utm_medium=paid-social&utm_campaign=atlas-30` | 1 |
| D | publicação paga | `utm_source=linkedin&utm_medium=paid-social&utm_campaign=atlas-30` | 0 |

## Progressão e critérios

1. **Reconstruir os links.** Entregar duas URLs. Preserve `ref=atlas`, escreva as três UTMs e use as combinações acima. A ordem da query não importa.
2. **Auditar as quebras.** Marque B como grafia inconsistente e C como origem ausente. Diga por que não é possível preencher a origem histórica de C usando só o dado coletado.
3. **Defender e verificar.** Proponha uma prevenção e uma prova: validar as duas URLs antes de distribuir, rodar um clique sintético em ambiente de teste e conferir os parâmetros recebidos. Explique o que isso prova (configuração do teste) e o que não prova (recuperação retroativa, conversão ou atribuição da visita real).

**Rubrica:** 2 pontos links válidos (1 cada), 2 diagnóstico (1 cada), 1 prevenção verificável, 1 limite da evidência. Aceite: 5/6 **e** nenhuma origem histórica inventada. A resposta-modelo conserva o parâmetro `ref` e usa a origem informada por canal somente para links novos.

**Adaptação para plataforma interativa (opcional):** cada etapa pode ser uma interação com um personagem, uma fase de um jogo ou um passo de um quiz guiado; a recompensa só é liberada quando os critérios anteriores passam. Use o artefato de URL como passe da segunda etapa e a justificativa como passe da última. Dê feedback específico ao erro e permita corrigir sem reiniciar. Não conceda pontos por preencher retroativamente o dado de C.
