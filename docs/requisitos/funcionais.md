# Requisitos Funcionais

Cada linha aponta a fala de origem (ver `../fonte/documento-elicitacao.md`). Quando não há fala correspondente, o requisito está marcado como **inferido**, nesse caso ele só entra na lista se puder ser justificado por uma regra de negócio já aceita, nunca por conta própria.

Prioridade: `1` alta, `2` média, `3` baixa (equivalente livre ao MoSCoW, sem usar a nomenclatura Must/Should/Could para variar do material de referência mais direto que a turma já viu).

## Catálogo e programação

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF01 | Listar todos os eventos com inscrição aberta, com data, valor e vagas restantes | P1 | 1 |
| RF02 | Filtrar eventos por data, tipo, gratuidade e disponibilidade | P1 (inferido) | 2 |
| RF03 | Mostrar a programação do evento com suas atividades e horários | P5, O5 | 1 |

## Inscrição

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF04 | Permitir inscrição do participante autenticado em evento/atividade | P1, P5 | 1 |
| RF05 | Reduzir automaticamente a vaga disponível a cada inscrição confirmada | O1 | 1 |
| RF06 | Bloquear inscrição além do limite de vagas | O1 | 1 |
| RF07 | Permitir múltiplas inscrições no mesmo dia sem sobreposição de horário | P5 | 1 |
| RF08 | Recusar inscrição em atividades com horário sobreposto, indicando qual atividade conflita | O5 | 1 |
| RF09 | Emitir comprovante assim que a inscrição é registrada | P2 | 1 |
| RF10 | Permitir consulta ao histórico de inscrições do próprio participante | P3 (inferido) | 2 |

## Lista de espera

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF11 | Permitir entrada em lista de espera quando o evento estiver lotado | O2 | 2 |
| RF12 | Convocar automaticamente o próximo da fila quando surgir vaga | O2 (inferido) | 2 |
| RF13 | Expirar a convocação não respondida em prazo definido, passando ao próximo | O2 (inferido) | 2 |

## Cancelamento e reembolso

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF14 | Permitir cancelamento pelo próprio participante, sem contato com a organização | P3 | 1 |
| RF15 | Bloquear a opção de cancelar quando o evento não permitir | O3 | 1 |
| RF16 | Mostrar a política de cancelamento/reembolso antes da confirmação da inscrição | F2 (inferido) | 1 |
| RF17 | Devolver a vaga cancelada ao total disponível (ou à fila de espera) | O1, O2 | 1 |
| RF18 | Registrar solicitação de reembolso ao cancelar inscrição paga | F2 | 1 |

## Pagamento

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF19 | Diferenciar fluxo de inscrição gratuita e paga | F1 | 1 |
| RF20 | Manter inscrição paga como "pendente" até confirmação de pagamento | F3 | 1 |
| RF21 | Permitir que o financeiro confirme ou estorne pagamentos | F3, F2 | 1 |
| RF22 | Reservar a vaga durante o processamento do pagamento, liberando-a se expirar | F3 (inferido) | 2 |

## Organização do evento

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF23 | Permitir criar/editar evento com datas, vagas, valor e política de cancelamento | O1, O3, F1 | 1 |
| RF24 | Impedir reduzir vagas abaixo do total já confirmado | inferido | 2 |
| RF25 | Exibir painel com inscritos, vagas restantes e fila de espera, atualizado periodicamente | O4 | 1 |
| RF26 | Permitir consultar e exportar a lista de participantes | O4 (inferido) | 2 |

## Certificado

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF27 | Permitir emissão de certificado após o encerramento do evento | P4 | 1 |
| RF28 | Registrar presença nas atividades | OBS4 (inferido) | 2 |

> RF28 só existe condicionalmente, ver `../analise/pontos-em-aberto.md`, item 4.

## Palestrante

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF29 | Permitir ao palestrante consultar a própria programação | PL1 | 2 |
| RF30 | Permitir ao palestrante consultar participantes da própria atividade, com dados restritos | PL1 | 2 |

## Acesso

| Código | Requisito | Origem | Prior. |
|---|---|---|---|
| RF31 | Autenticação com perfis distintos por tipo de usuário | inferido | 1 |
| RF32 | Notificar o participante nos eventos-chave da inscrição (confirmação, pagamento, fila, cancelamento, certificado) | P2 (inferido) | 2 |

---

**Total: 32 requisitos.** Onze deles (RF02, RF10, RF12, RF13, RF16, RF22, RF24, RF26, RF28, RF31, RF32) não têm fala direta, são inferência sustentada em regra de negócio ou em necessidade operacional óbvia. Os outros 21 citam pelo menos uma fala de origem. Todos os inferidos aparecem marcados "(inferido)" na tabela; nenhum está escondido dentro de um requisito com origem legítima.
