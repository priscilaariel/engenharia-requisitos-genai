# Critérios de Aceitação

Formato Dado / Quando / Então. Organizados por história (ver `historias-de-usuario.md`). Itens com ⚠ dependem de uma premissa registrada em `../analise/pontos-em-aberto.md`, o número do item está indicado.

## HU03 — Inscrição em evento gratuito

- Dado que o evento tem vaga e o participante está autenticado, quando ele confirma a inscrição, então o sistema efetiva, reduz uma vaga e mostra a confirmação.
- Dado que a inscrição foi efetivada, quando o processo termina, então um comprovante em PDF fica disponível.
- Dado que o evento está sem vaga, quando o participante acessa a página, então a opção de inscrição é trocada por "entrar na lista de espera".
- Dado que restava apenas uma vaga, quando dois participantes confirmam ao mesmo tempo, então apenas um consegue a vaga e o outro recebe a mensagem de esgotamento. *(cobre RNF05, cenário de concorrência que nenhuma fala previu)*

## HU04 — Inscrição em evento pago ⚠ premissa item 6

- Dado que o evento pago tem vaga, quando o participante inicia o pagamento, então o sistema reserva a vaga por 30 minutos e marca a inscrição como "aguardando pagamento".
- Dado que existe uma inscrição pendente, quando o pagamento é confirmado, então a inscrição passa a "confirmada" e o comprovante definitivo é emitido.
- Dado que existe uma reserva ativa, quando o prazo de 30 minutos passa sem confirmação, então a reserva é cancelada e a vaga volta a ficar disponível.
- Dado que há fila de espera no evento, quando uma reserva expira, então a vaga vai primeiro para quem está na fila, antes de voltar ao catálogo geral.

## HU05 — Múltiplas atividades no mesmo dia ⚠ premissa item 7

- Dado que o participante já está inscrito numa atividade das 14h às 16h, quando tenta se inscrever em outra das 15h às 17h, então o sistema recusa e informa qual atividade está em conflito.
- Dado que o participante está inscrito numa atividade das 9h às 11h, quando se inscreve em outra das 14h às 16h no mesmo dia, então a inscrição é aceita normalmente.

## HU07 — Lista de espera ⚠ premissa item 3

- Dado que o evento está sem vaga e a fila está habilitada, quando o participante pede para entrar, então o sistema registra e mostra a posição dele na fila.
- Dado que uma vaga foi liberada, quando o sistema processa a fila, então o primeiro colocado é avisado e a vaga fica reservada para ele por 24h.
- Dado que o participante foi convocado, quando ele confirma dentro do prazo, então a inscrição é efetivada e ele sai da fila.
- Dado que o participante foi convocado, quando o prazo passa sem resposta, então a vaga é oferecida ao próximo da fila.

## HU08 e HU09 — Cancelamento ⚠ premissa item 1

- Dado que a inscrição está confirmada, o evento permite cancelamento e o prazo ainda não passou, quando o participante cancela, então a inscrição é encerrada, a vaga é liberada e a confirmação é enviada.
- Dado que o evento não permite cancelamento, quando o participante abre sua inscrição, então a opção de cancelar não aparece, e a política é mostrada no lugar.
- Dado que o prazo de cancelamento já passou, quando o participante tenta cancelar, então o sistema recusa e informa a data-limite que já passou.
- Dado que o participante chega à tela de confirmação de um evento pago, quando ele vê o resumo, então a política de cancelamento e reembolso aparece antes do botão de confirmar.

## HU10 e HU11 — Pagamento e reembolso ⚠ premissa item 2

- Dado que há pagamentos pendentes de confirmação, quando o financeiro abre o painel, então a lista aparece com participante, evento e valor.
- Dado que uma inscrição paga foi cancelada dentro do prazo, quando o cancelamento é processado, então uma solicitação de reembolso é criada com status "em análise".
- Dado que existe uma solicitação em análise, quando o financeiro aprova, então o reembolso é registrado e o participante é avisado.
- Dado que existe uma solicitação em análise, quando o financeiro recusa, então o sistema exige uma justificativa antes de fechar o caso.

## HU12, HU13 e HU14 — Organização do evento

- Dado que o organizador está autenticado, quando cria um evento com datas, vagas e política de cancelamento, então o evento fica registrado e disponível.
- Dado que um evento tem 40 inscritos confirmados, quando o organizador tenta reduzir as vagas para 30, então o sistema recusa e informa o total já confirmado.
- Dado que há inscrições sendo feitas, quando uma nova é confirmada, então o painel do organizador reflete o novo total em poucos segundos.

## HU16 — Certificado ⚠ premissa item 4

- Dado que o evento terminou e a presença foi registrada, quando o participante pede o certificado, então o sistema gera um PDF com código de verificação.
- Dado que o evento ainda não terminou, quando o participante acessa a área de certificados, então o sistema informa que ainda não está disponível.
- Dado que o evento terminou mas não há registro de presença, quando o participante pede o certificado, então o sistema explica a pendência e orienta contato com a organização.

## HU19 — Palestrante consulta participantes ⚠ premissa item 8

- Dado que o palestrante está autenticado e tem atividade cadastrada, quando ele abre a lista de inscritos, então vê nome e instituição, sem dado de contato.
- Dado que o palestrante tenta acessar participantes de uma atividade que não é dele, quando faz a requisição, então o acesso é negado.

---

Ao todo são 30 cenários, 13 deles são de exceção ou caminho alternativo. Isso não é sinal de excesso de zelo: na maior parte das funcionalidades aqui, a regra existe justamente para impedir algo (estourar vaga, cancelar fora do prazo, confirmar sem pagamento). O caminho sem problema é o caso simples; o trabalho real está no que o sistema recusa.
