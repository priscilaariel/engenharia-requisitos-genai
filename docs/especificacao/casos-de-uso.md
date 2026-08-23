# Casos de Uso

Só os três fluxos com mais de um ator envolvido e mais caminhos alternativos do que o caminho simples. Para o resto, a história de usuário com seus critérios já cobre bem, escrever caso de uso ali seria redigir de novo a mesma coisa em formato mais longo.

## CU01 — Inscrever-se em atividade paga

**Ator principal:** participante. **Atores secundários:** provedor de pagamento, financeiro.
**Pré-condição:** participante autenticado, inscrições abertas, ainda não inscrito nessa atividade.

**Fluxo principal**
1. Participante escolhe a atividade no catálogo.
2. Sistema mostra valor, vagas e política de cancelamento.
3. Participante confirma a intenção.
4. Sistema checa se há vaga.
5. Sistema checa conflito de horário com as inscrições já feitas.
6. Sistema reserva a vaga e marca a inscrição como pendente de pagamento.
7. Sistema envia para o provedor de pagamento.
8. Provedor confirma.
9. Sistema efetiva a inscrição.
10. Sistema emite comprovante definitivo e notifica.

**Alternativos**
- Passo 4, sem vaga: oferece entrada na fila (CU02) e encerra.
- Passo 5, conflito: recusa, aponta a atividade conflitante, encerra.
- Passo 6, evento gratuito: pula direto para o passo 9.
- Passo 8, recusado: mantém pendente enquanto a reserva durar, permite tentar de novo.
- Passo 8, confirmação manual (boleto/transferência): financeiro confirma manualmente, segue no passo 9.

**Exceções**
- Reserva expira sem pagamento: cancela, devolve a vaga (à fila, se houver, senão ao catálogo), notifica.
- Provedor de pagamento fora do ar: mantém pendente, avisa, não deixa a reserva cair antes do prazo.
- Duas reservas concorrentes sobre a última vaga: só uma vinga.

## CU02 — Processar lista de espera

**Ator principal:** sistema (disparado por evento). **Atores secundários:** participante.
**Pré-condição:** fila com pelo menos um participante.

**Fluxo principal**
1. Uma vaga é liberada (cancelamento ou expiração de reserva).
2. Sistema pega o primeiro da fila.
3. Sistema reserva a vaga para ele, por prazo definido.
4. Sistema avisa a convocação e o prazo.
5. Participante confirma dentro do prazo.
6. Sistema efetiva a inscrição (retomando o CU01 a partir do passo 6, se for evento pago) e o remove da fila.

**Alternativos**
- Passo 5, recusa explícita: remove da fila, volta ao passo 2.
- Passo 2, fila vazia: vaga volta ao catálogo geral.

**Exceções**
- Prazo expira sem resposta: libera, volta ao passo 2.
- Evento é encerrado ou cancelado antes da resposta: invalida a convocação e avisa.
- Falha no envio do aviso: se o prazo já estiver contando a partir da tentativa de envio, e o e-mail falhar, o participante perde a vaga sem nunca ter recebido o convite, por isso o prazo deve contar a partir do envio confirmado, não da tentativa.

## CU03 — Cancelar inscrição paga com pedido de reembolso

**Ator principal:** participante. **Atores secundários:** financeiro, sistema (fila).
**Pré-condição:** inscrição confirmada, evento permite cancelamento, prazo ainda válido.

**Fluxo principal**
1. Participante abre a inscrição em "minhas inscrições".
2. Sistema mostra a política de cancelamento aplicável.
3. Participante confirma o cancelamento.
4. Sistema cancela e libera a vaga.
5. Sistema aciona o CU02, se houver fila.
6. Sendo pago e elegível, sistema abre solicitação de reembolso.
7. Financeiro analisa e aprova.
8. Sistema registra o reembolso e avisa.

**Alternativos**
- Passo 6, inscrição gratuita: encerra depois do passo 5.
- Passo 6, não elegível conforme a política: informa e encerra sem abrir solicitação.
- Passo 7, recusado: exige justificativa, avisa o motivo.

**Exceções**
- Prazo já expirado: recusa o cancelamento, informa a data-limite.
- Evento não permite cancelamento: opção nem aparece.

---

## Por que só estes três

| Fluxo | Atores | Motivo do corte |
|---|---|---|
| Inscrição paga | 3 | Envolve sistema externo (pagamento) e várias exceções |
| Lista de espera | 2 | Depende de temporizador e reordenação, difícil de descrever só com critérios soltos |
| Cancelamento com reembolso | 3 | Cruza dois departamentos (organizador/financeiro) numa sequência |

Consultar catálogo, criar evento, emitir certificado, todos têm um ator só e um caminho principal claro. Neles, história + critérios já bastam.
