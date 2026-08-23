# Sistema de Gestão de Eventos — Eventus

Atividade prática da Unidade III (Análise e Especificação de Requisitos com IA Generativa), curso AKCIT/CEIA/UFG.

A Eventus organiza congressos, workshops e eventos corporativos e hoje controla tudo com formulário e planilha. O problema não é falta de ferramenta, é que planilha funciona para um evento e para de funcionar quando o número de eventos cresce, porque não impõe regra nenhuma sozinha.

## Como está organizado

```
fonte/
  documento-elicitacao.md      material original, com falas numeradas

requisitos/
  funcionais.md                 32 requisitos, cada um com origem indicada
  nao-funcionais.md             15 propostas, nada disso foi elicitado
  regras-de-negocio.md          10 regras + restrições implícitas

analise/
  pontos-em-aberto.md           14 pendências (9 do documento + 5 da análise)

especificacao/
  historias-de-usuario.md       21 histórias, com ordem de entrega sugerida
  criterios-de-aceitacao.md     30 cenários dado/quando/então
  casos-de-uso.md                3 fluxos (os únicos que precisavam)
  diagramas-e-telas.md          diagramas Mermaid + telas de baixa fidelidade

sobre-o-uso-de-ia.md            registro do que foi pedido, aceito e descartado
```

## Por que esses artefatos e não outros

Nenhuma escolha de artefato foi feita "porque é o padrão do curso". O motivo prático: com 14 pendências ainda abertas (5 delas travando decisões de fundo, ver `analise-critica/pontos-em-aberto.md`), qualquer artefato pesado demais vira retrabalho na primeira resposta que chegar da Eventus.

- **História de usuário** porque cada fala da elicitação já vem em primeira pessoa, traduzir direto preserva o motivo por trás do pedido, que é o que orienta prioridade.
- **Critérios dado/quando/então** porque boa parte das falas usa termo vago ("rapidamente", "em tempo real", "alguns casos") e esse formato obriga a substituir por algo que dá para testar.
- **Só três casos de uso**, os que envolvem mais de um ator e mais caminho alternativo do que caminho simples. Nos demais, história e critério já bastam, caso de uso ali seria reescrever a mesma coisa em formato mais longo.
- **Diagramas em Mermaid**, porque são baratos, ficam versionados como texto e renderizam direto no GitHub. O diagrama de estados, inclusive, mostrou algo que nenhuma fala falava: quatro estados terminais diferentes para uma inscrição.
- **Telas de baixa fidelidade**, porque várias das pendências são, na prática, decisão de interface, o cronômetro na tela de confirmação é a pergunta sobre reserva de vaga (item 6) virando algo visível e concreto, mais fácil de responder do que uma pergunta abstrata.

Não fiz: documento de especificação completo, diagrama de classes ou modelo de dados, e protótipo de alta fidelidade.

## Números

- 14 falas na elicitação, 9 pendências já registradas no documento original
- 5 pendências novas identificadas na análise, 14 ao todo, 5 delas bloqueantes
- 32 requisitos funcionais (21 com fala direta, 11 inferidos e marcados como tal)
- 15 requisitos não funcionais, todos propostos (nenhum foi pedido)
- 10 regras de negócio
- 21 histórias de usuário, 30 cenários de aceitação, 3 casos de uso

## Uso de IA

Detalhado em `sobre-o-uso-de-ia.md`. Resumo: usei o Claude em seis passos, cada um conferido antes do próximo. O maior ganho foi ela insistir em "o que falta aqui". Foi assim que apareceu a pendência mais importante do projeto (se a inscrição é do evento ou da atividade), que não estava nas nove observações do documento original. O maior risco foi o oposto: a tendência de preencher lacuna com valor plausível em vez de deixar marcado como pendência. Isso não veio corrigido, tive que revisar os artefatos e marcar o que é acordado e o que é suposição minha.

## Referências

ISO/IEC/IEEE 29148. CLEGG, D.; BARKER, R. *Case Method Fast-Track*, 1994. KANO, N. et al., 1984. Material AKCIT/CEIA/UFG.
