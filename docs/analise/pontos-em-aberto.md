# Pontos em Aberto

As nove observações do documento original (OBS1–OBS9) mais o que apareceu durante a análise. Cada item diz a quem perguntar e qual foi a premissa usada nos artefatos de especificação até a resposta chegar.

## Do documento original

**1. Prazo de cancelamento (OBS1).**
Pergunta: fixo para todos os eventos, ou configurável por evento? Contado a partir de quando?
Premissa usada: configurável, padrão 48h antes do evento.
Afeta: RF14, RF15, REG04.

**2. Critérios de reembolso (OBS2).**
Pergunta: existe reembolso parcial por faixa de prazo? A aprovação é automática ou manual?
Premissa usada: sempre manual, decidido pelo financeiro.
Afeta: RF18, RF21, REG05.

**3. Mecânica da lista de espera (OBS3).**
Pergunta: convocação automática? Prazo de resposta? O que acontece se não responder?
Premissa usada: automática, 24h de prazo, silêncio = passa ao próximo.
Afeta: RF11–RF13.

**4. Certificado automático ou por presença (OBS4).**
Pergunta: basta estar inscrito, ou precisa ter comparecido? Se precisa, como a presença é registrada?
Isto é o item mais delicado da lista. Se a resposta for "precisa de presença", o sistema ganha uma funcionalidade inteira que não estava pedid, algum tipo de credenciamento no dia do evento. Isso muda escopo e prazo, não é só um detalhe de regra.
Premissa usada nos artefatos: condicionado à presença (RF28 existe por conta disso), mas com aviso claro de que essa é a hipótese mais cara das duas.
Afeta: RF27, RF28, REG08.

**5. Canal de notificação (OBS5).**
Pergunta: e-mail? SMS? Só dentro do sistema?
Premissa usada: e-mail.
Afeta: RF32.

**6. Momento da reserva de vaga (OBS6).**
Pergunta: a vaga é tirada do total assim que o participante começa a pagar, ou só quando o pagamento é confirmado?
Esta é a decisão que mais afeta a experiência dos dois lados: reservar cedo prejudica quem está na fila vendo uma vaga "ocupada" por alguém que pode nem pagar; reservar tarde prejudica quem pagou e perdeu a vaga durante o processamento. Não tem opção neutra.
Premissa usada: reserva no início do pagamento, válida por 30 minutos.
Afeta: RF20, RF22, REG03.

**7. Horário conflitante (OBS7).**
Pergunta: bloqueia, avisa e deixa prosseguir, ou substitui a inscrição anterior?
Premissa usada: bloqueia (RF08).

**8. Dados visíveis ao palestrante (OBS8).**
Pergunta: nome só, ou nome + contato? Pode exportar?
Isso é decisão de LGPD, não escolha de layout, não dá para resolver sem envolver quem responde legalmente pela Eventus.
Premissa usada: nome e instituição, sem contato, sem exportação.
Afeta: RF30, RNF12.

**9. Requisitos não funcionais (OBS9).**
Já comentado em `../requisitos/nao-funcionais.md`.

## O que apareceu durante a análise, sem estar nas observações originais

**A. A inscrição é no evento ou na atividade?**
P1 fala em se inscrever "no evento". P5 e O5 falam em workshops com horário e vaga próprios. As duas coisas não são a mesma entidade, e o documento nunca esclarece isso.
Por que importa mais que os outros nove pontos: essa resposta define o modelo de dados inteiro. Se a vaga é controlada no nível do evento, uma estrutura; se é no nível da atividade, outra. Não dá para modelar sem saber.
Premissa usada: inscrição no evento, com seleção de atividades, e contagem de vaga nos dois níveis.

**B. "Tempo real" (O4) não é mensurável.**
Virou RNF02 (5 segundos) só para ter algo testável. A pergunta real é mais simples do que parece: o organizador precisa ver o número atualizar sozinho na tela, ou basta que o número esteja certo quando ele recarrega a página? A segunda opção custa muito menos.

**C. Comprovante em evento pago.**
P2 pede comprovante "logo após a inscrição". REG03 diz que inscrição paga só confirma depois do pagamento. As duas coisas juntas exigem dois tipos de comprovante, um provisório (inscrição registrada, pagamento pendente) e um definitivo (após confirmação). Nenhuma fala previu essa distinção; ela nasce do choque entre duas falas diferentes.

**D. Autenticação e perfis não foram mencionados.**
Nenhuma fala fala em login, cadastro ou senha, e tudo depende disso. Assumi que existe cadastro próprio (RF31), mas login social ou integração com base corporativa da Eventus (para eventos internos) não têm nenhuma pista no documento.

**E. O que acontece se a Eventus cancelar o evento inteiro?**
Não perguntado. Com inscrições pagas em lote, é cenário financeiramente relevante, vale colocar na próxima rodada de entrevista.

## Resumo

| Prioridade | Itens |
|---|---|
| Bloqueia a especificação | 1, 2, 6, 8, A |
| Afeta escopo | 3, 4, 5, 7, C, D |
| Detalhe | O4/B, E |

Nove pontos no documento original, cinco novos na análise, quatorze ao todo. O item A (evento vs. atividade) é o que eu recomendaria resolver primeiro, porque trava literalmente tudo o que depende de contar vaga.
