# Diagramas e Telas

Diagramas em Mermaid (renderizam direto no GitHub) e telas de baixa fidelidade em text, o objetivo é validar fluxo e conteúdo com a Eventus, não discutir cor ou fonte.

## Ciclo de vida de uma inscrição

```mermaid
stateDiagram-v2
    [*] --> EmEspera: sem vaga
    [*] --> Reservada: evento pago, iniciou pagamento
    [*] --> Confirmada: evento gratuito

    EmEspera --> Reservada: convocado da fila
    EmEspera --> [*]: saiu da fila

    Reservada --> Confirmada: pagamento confirmado
    Reservada --> Expirada: prazo esgotado
    Expirada --> [*]

    Confirmada --> Cancelada: dentro do prazo
    Confirmada --> Concluida: evento terminou
    Cancelada --> EmAnaliseReembolso: paga e elegivel
    EmAnaliseReembolso --> Reembolsada
    EmAnaliseReembolso --> Indeferida
    Concluida --> Certificada: presenca registrada
```

Cancelada não volta a Confirmada, quem quiser participar de novo faz outra inscrição. Isso não veio de nenhuma fala, apareceu ao desenhar o diagrama.

## Fluxo: inscrição em evento pago (CU01)

```mermaid
flowchart TD
    A[Escolhe atividade] --> B{Ha vaga?}
    B -- Nao --> W[Oferece fila de espera]
    B -- Sim --> C{Conflito de horario?}
    C -- Sim --> R1[Recusa e indica o conflito]
    C -- Nao --> D{Evento pago?}
    D -- Nao --> H[Efetiva inscricao]
    D -- Sim --> E[Reserva vaga por 30min]
    E --> F[Comprovante provisorio]
    F --> G{Pagou dentro do prazo?}
    G -- Nao --> X[Cancela reserva]
    G -- Sim --> H
    H --> I[Comprovante definitivo]
    X --> W
```

## Fluxo: lista de espera (CU02)

```mermaid
flowchart TD
    A[Vaga liberada] --> B{Fila tem gente?}
    B -- Nao --> P[Volta ao catalogo]
    B -- Sim --> C[Convoca o primeiro]
    C --> D[Reserva 24h, avisa]
    D --> E{Respondeu?}
    E -- Confirmou --> F[Efetiva e reordena a fila]
    E -- Recusou/Silencio --> G[Remove da fila]
    G --> B
```

## Telas (baixa fidelidade)

### Catálogo

```
EVENTUS                        [Minhas inscrições] [conta]
Buscar: [___________]  (Data) (Tipo) (Gratuito/Pago)

Congresso Eventus 2026            12 vagas
20-22/05 - Presencial - R$ 350     [Ver detalhes]

Workshop Produção Digital         ESGOTADO
04/06 - Online - Gratuito         [Entrar na fila]
```

### Programação do evento

```
< CONGRESSO EVENTUS 2026

21/05
[x] 09h-11h  Abertura                  (livre)
[ ] 14h-16h  Workshop A: IA generativa  8 vagas
[x] 15h-17h  Workshop B                CONFLITA com A
[ ] 17h-18h  Mesa-redonda              30 vagas

Cancelamento: até 48h antes, reembolso de 80%
                              [Continuar >]
```
O X de conflito é a pergunta "bloquear ou avisar" (item 7 da lista de pendências) em forma visual.

### Confirmação com reserva

```
RESUMO
Congresso ......... R$ 350
Workshop A ......... incluso
Total .............. R$ 350

Vaga reservada por 29:47

[ ] Li a política de cancelamento
                    [Ir para pagamento]
```
O cronômetro é a resposta ao item 6 das pendências materializada na tela. Se a Eventus decidir reservar só depois do pagamento confirmado, esse elemento some.

### Minhas inscrições

```
[Todas] [Confirmadas] [Pendentes] [Em espera]

Congresso Eventus 2026        Confirmada
  [Comprovante] [Cancelar]

Workshop Produção Digital     Aguardando pagamento
  [Pagar agora] [Cancelar]

Seminário de Inovação         Em espera (3o lugar)
  [Sair da fila]

Congresso Eventus 2025        Concluído
  [Emitir certificado]
```

### Painel do organizador

```
CONGRESSO EVENTUS 2026

Inscritos: 188   Vagas: 12   Em espera: 24   Pendentes: 7

Workshop A   [====================    ] 32/40
Workshop B   [========================] 40/40 LOTADO
Mesa-redonda [==========              ] 22/60

[Ver participantes] [Exportar] [Editar evento]
```
As colunas "em espera" e "pendentes" não foram pedidas na fala O4, mas sem elas o organizador vê "12 vagas livres" sem saber que 7 já estão reservadas e 24 pessoas esperam. O número sozinho engana.

### Área do palestrante

```
WORKSHOP A: IA GENERATIVA - 21/05, 14h-16h
32 participantes

Nome              Instituição
Ana Ribeiro       UFG
Carlos Mendes     Eventus
...

Dados de contato não exibidos (LGPD)
```
