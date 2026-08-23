# Histórias de Usuário

Formato: Como `<perfil>`, quero `<ação>`, para `<benefício>`. Agrupadas por fluxo, não por ordem de código, mais fácil de ler em sequência.

## Descobrir e escolher

**HU01** — Como participante, quero ver todos os eventos em um só lugar, para não precisar procurar em formulários separados. *(RF01, RF02)*

**HU02** — Como participante, quero ver a programação completa de um evento antes de me inscrever, para montar minha agenda com antecedência. *(RF03)*

## Inscrever-se

**HU03** — Como participante, quero me inscrever em um evento gratuito e receber confirmação na hora. *(RF04, RF05, RF09)*

**HU04** — Como participante, quero me inscrever em um evento pago e concluir o pagamento pelo próprio sistema, sem precisar falar com a organização. *(RF19, RF20, RF22)*

**HU05** — Como participante, quero me inscrever em vários workshops do mesmo dia e ser avisado se algum horário bater com outro que já escolhi. *(RF07, RF08)*

**HU06** — Como participante, quero acompanhar a situação de todas as minhas inscrições em um único lugar. *(RF10)*

## Lista de espera

**HU07** — Como participante, quero entrar em uma lista de espera quando o evento estiver lotado, e saber que serei avisado se surgir vaga. *(RF11, RF12, RF13)*

## Cancelar e reembolsar

**HU08** — Como participante, quero cancelar minha inscrição pelo sistema, sem escrever para a organização. *(RF14, RF17)*

**HU09** — Como participante, quero ver a política de cancelamento antes de confirmar a inscrição, para saber com o que estou me comprometendo. *(RF16)*

**HU10** — Como integrante do financeiro, quero decidir as solicitações de reembolso, para manter controle sobre o dinheiro que entra e sai. *(RF18, RF21)*

**HU11** — Como integrante do financeiro, quero confirmar pagamentos antes de liberar a inscrição, para não deixar vaga presa a um pagamento que não veio. *(RF20, RF21)*

## Organizar o evento

**HU12** — Como organizador, quero criar um evento definindo vagas, atividades, valor e política de cancelamento, para que o sistema passe a aplicar essas regras sozinho. *(RF23)*

**HU13** — Como organizador, quero que o número de vagas seja controlado automaticamente, para nunca aceitar inscrição além da capacidade. *(RF05, RF06, RF24)*

**HU14** — Como organizador, quero acompanhar quantos inscritos, vagas e pessoas em espera existem, atualizado com frequência, para decidir durante o período de inscrição. *(RF25)*

**HU15** — Como organizador, quero exportar a lista de participantes, para organizar credenciamento e logística. *(RF26)*

## Certificar

**HU16** — Como participante, quero emitir meu certificado depois do evento, sem pedir para a organização. *(RF27)*

**HU17** — Como organizador, quero registrar a presença dos participantes, para condicionar o certificado ao comparecimento.
*Esta história só existe se a resposta ao item 4 de `../analise/pontos-em-aberto.md` for "sim, precisa de presença". Se a Eventus optar por emissão automática, descarta.* *(RF28)*

## Palestrar

**HU18** — Como palestrante, quero ver a programação das minhas próprias atividades. *(RF29)*

**HU19** — Como palestrante, quero ver quem está inscrito na minha atividade, com os dados que a organização autorizar exibir. *(RF30)*

## Acesso

**HU20** — Como usuário, quero criar minha conta e acessar com segurança, para usar as funções do meu perfil. *(RF31)*

**HU21** — Como participante, quero ser avisado por e-mail quando algo mudar na minha inscrição (confirmação, convocação de fila, cancelamento, certificado disponível). *(RF32)*

---

## Prioridade e ordem sugerida de entrega

| Ordem | Histórias | O que já resolve |
|---|---|---|
| 1 | HU20, HU01, HU02, HU03, HU06 | Catálogo + inscrição gratuita — já substitui o formulário |
| 2 | HU12, HU13, HU14 | Organizador cria e controla evento — já substitui a planilha |
| 3 | HU04, HU11, HU09, HU10 | Pagamento e reembolso |
| 4 | HU08, HU05 | Cancelamento e conflito de horário |
| 5 | HU07, HU15, HU21 | Fila de espera e apoio operacional |
| 6 | HU16, HU17, HU18, HU19 | Certificado e área do palestrante |

A ordem segue o que tira mais trabalho manual primeiro. Certificado vai por último não porque seja menos importante, mas porque só é usado depois do evento, há folga real de calendário, e a história 17 depende de uma resposta que ainda não temos.
