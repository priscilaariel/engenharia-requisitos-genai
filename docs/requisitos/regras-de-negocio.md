# Regras de Negócio

Regra de negócio ≠ requisito funcional. O requisito diz o que o sistema faz; a regra diz o limite que a Eventus impõe, independente de tela. Separar os dois evita reescrever a mesma restrição em três funcionalidades diferentes.

| Código | Regra | Origem | Onde se aplica |
|---|---|---|---|
| REG01 | Inscrições confirmadas nunca excedem o total de vagas do evento/atividade | O1 | RF05, RF06, RF17, RF24 |
| REG02 | Evento é gratuito ou pago, definido na criação | F1 | RF19, RF23 |
| REG03 | Inscrição paga só é confirmada após pagamento confirmado | F3 | RF20, RF21, RF22 |
| REG04 | Cancelamento só é permitido se a política do evento o admitir | O3 | RF14, RF15, RF23 |
| REG05 | Reembolso não é automático, depende da política do evento e do prazo do cancelamento | F2 | RF16, RF18, RF21 |
| REG06 | Fila de espera atendida por ordem de chegada | O2 | RF11, RF12, RF13 |
| REG07 | Duas atividades com horário sobreposto não podem ter o mesmo participante inscrito nas duas; mesmo dia, sem sobreposição, é permitido | P5 + O5 | RF07, RF08 |
| REG08 | Certificado só pode ser emitido depois do encerramento do evento | P4 | RF27, RF28 |
| REG09 | Toda inscrição confirmada gera comprovante | P2 | RF09, RF32 |
| REG10 | Perfil de acesso limita o que cada tipo de usuário vê (palestrante só vê participantes das próprias atividades; financeiro só vê dados de pagamento) | PL1 | RF30, RF31 |

## Sobre a REG07

P5 fala em "vários workshops no mesmo dia"; O5 fala em "workshops no mesmo horário ocorrem simultaneamente". À primeira vista parecem pedidos opostos, mas não são, um fala de dia, o outro de horário. A regra que escrevi acomoda os dois: pode se inscrever em quantas atividades quiser no mesmo dia, desde que não sobreponham horário. Isso é uma leitura minha, não uma frase literal de ninguém, e precisa ser confirmada com os dois grupos antes de virar regra definitiva.

## Restrições implícitas que nenhuma fala menciona

Nenhum stakeholder disse isso, mas o sistema quebra sem elas:

- Vaga não fica negativa (consequência direta de REG01, mas só aparece sob concorrência).
- `vagas_totais = confirmadas + reservadas + livres` em qualquer momento.
- Uma inscrição cancelada não volta a "confirmada", nova participação exige nova inscrição.
