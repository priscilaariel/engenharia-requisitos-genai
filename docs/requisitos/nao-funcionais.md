# Requisitos Não Funcionais

A elicitação registra explicitamente (OBS9) que nada disso foi levantado. Os itens abaixo são proposta de ponto de partida, não requisito fechado, a coluna "verificação" existe para forçar que cada um seja testável, não para fingir que já foi acordado.

## Desempenho

| Código | Requisito | Verificação |
|---|---|---|
| RNF01 | Catálogo carrega em até 2s para 95% das requisições em uso normal | Teste de carga |
| RNF02 | Painel do organizador reflete nova inscrição em até 5s | Medição direta |
| RNF03 | Sistema suporta 500 usuários simultâneos no pico de abertura de inscrições | Teste de estresse |

## Confiabilidade

| Código | Requisito | Verificação |
|---|---|---|
| RNF04 | Nenhuma vaga pode ficar consumida sem inscrição correspondente, mesmo com falha no meio do fluxo | Teste de injeção de falha |
| RNF05 | Duas inscrições simultâneas sobre a última vaga não podem ambas ser efetivadas | Teste de concorrência |
| RNF06 | Backup diário, restauração em até 4h | Teste de restauração |

## Segurança e privacidade

| Código | Requisito | Verificação |
|---|---|---|
| RNF07 | Tráfego sobre HTTPS/TLS 1.2+ | Varredura de configuração |
| RNF08 | Senha armazenada apenas como hash (bcrypt/Argon2) | Inspeção da base |
| RNF09 | Acesso por perfil, negação por padrão | Teste de autorização por perfil |
| RNF10 | Log de auditoria em operações financeiras e de cancelamento | Inspeção do log |
| RNF11 | Tratamento de dados pessoais conforme LGPD, coleta restrita à finalidade | Revisão jurídica |
| RNF12 | Dados exibidos ao palestrante restritos ao mínimo necessário | Teste de autorização (RF30) |

## Usabilidade

| Código | Requisito | Verificação |
|---|---|---|
| RNF13 | Interface do participante em conformidade com WCAG 2.1 AA | Auditoria de acessibilidade |
| RNF14 | Responsivo a partir de 360px | Teste em dispositivos |
| RNF15 | Inscrição gratuita concluída em até 5 passos | Teste de usabilidade |

---

**Por que só 15, e não mais**

O material de exemplo comparado tinha 22–25 RNF. Optei por manter menos: sem nenhuma fala de origem, cada item extra é palpite adicional sobre algo que a Eventus talvez nem priorize. Prefiro entregar 15 bem justificados do que 25 genéricos, os que existem cobrem os pontos onde uma falha silenciosa causaria dano real (RNF04, RNF05, vaga duplicada; RNF08 a RNF11, exposição de dado). O resto (internacionalização, múltiplos navegadores, metas de disponibilidade em percentual) fica para quando a equipe de TI, que não foi ouvida, entrar na conversa.
