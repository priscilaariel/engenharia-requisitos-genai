# Sobre o Uso de IA neste Trabalho

**Ferramenta:** Claude (Anthropic).
**Entrada:** documento de elicitação da Unidade III.

## O que pedi, em ordem

1. Ler o documento e apontar, para cada fala, o que ela pede e para quem.
2. Sinalizar contradições e pontos sem resposta.
3. Sugerir as regras de negócio que ficavam implícitas nas falas.
4. Recomendar quais artefatos produzir.
5. Escrever uma primeira versão de cada artefato escolhido.
6. Revisar o conjunto todo procurando inconsistência entre os arquivos.

Cada passo eu conferi antes de seguir para o próximo, não pedi tudo de uma vez.

## Onde a IA ajudou de verdade

O item mais útil foi o passo 2. A pergunta "a inscrição é no evento ou na atividade" (item A da lista de pendências) não estava nas nove observações do material, ela apareceu quando pedi para a IA cruzar a fala P1 ("inscrever-se em eventos") com P5 e O5 (workshops com horário e vaga próprios). Sozinho eu provavelmente teria passado direto por isso, porque as duas falas parecem tratar da mesma coisa numa leitura corrida.

Outro ponto que só surgiu com a IA insistindo em "o que acontece se isso falhar": duas pessoas tentando pegar a última vaga ao mesmo tempo. Nenhuma fala fala nisso, mas é o cenário mais provável de dar problema real no dia da abertura de inscrições, virou RNF05 e um cenário de teste específico.

E a observação de que "certificado condicionado à presença" (item 4) não é só uma regra a mais, é uma funcionalidade inteira (registrar presença) que ninguém pediu. Isso muda escopo, e eu só percebi o tamanho do impacto quando a IA descreveu o que "registrar presença" implicaria na prática (algum tipo de credenciamento no evento).

## O que a IA sugeriu e eu não usei do jeito que veio

A primeira recomendação de artefatos incluía praticamente tudo que existe na literatura: histórias, critérios, casos de uso para o backlog inteiro, documento SRS, diagrama de classes, modelo de dados, protótipo de alta fidelidade. Reduzi bastante casos de uso ficaram só em três fluxos, e cortei diagrama de classes e modelo de dados porque a pergunta sobre evento-vs-atividade (item A) ainda não tem resposta; desenhar classes agora seria decidir isso escondido dentro de um diagrama, sem que ninguém validasse.

Os primeiros requisitos não funcionais vieram redigidos como se já fossem acordo fechado, com números de disponibilidade, por exemplo. Reescrevi deixando claro que são proposta, porque nenhuma fala do documento fala em desempenho, segurança ou disponibilidade (isso é justamente a OBS9). Também reduzi a quantidade de RNF: a primeira lista tinha bem mais itens, e boa parte era requisito genérico de "boa prática" sem ligação com nada que a Eventus pediu.

O tratamento do aparente conflito entre P5 ("workshops no mesmo dia") e O5 ("workshops simultâneos") também mudou. A leitura inicial tratava isso como dois grupos querendo coisas opostas. Reli e me pareceu que não é conflito de interesse, é diferença de nível, um fala em dia, o outro em horário. Reescrevi a REG07 nesse sentido, mas deixei marcado que é interpretação minha, precisa ser confirmada com os dois grupos.

## O que descartei

O padrão mais comum foi a IA preencher uma lacuna com um valor específico como se fosse informação dada, prazo de cancelamento, percentual de reembolso, tempo de reserva de vaga apareciam com números definidos, escritos no mesmo tom dos requisitos que de fato vêm de uma fala. Troquei tudo isso para "premissa", com o número mantido só como ponto de partida.

Também não usei a sugestão de decidir sozinho quais dados o palestrante vê do participante, que exige consentimento e, no mínimo, uma checagem jurídica, não é decisão de produto.

E cortei um conjunto de ideias sem nenhuma fala por trás: recomendação de eventos, avaliação por estrelas, chat entre participantes, aplicativo próprio. Nada disso apareceu em nenhuma entrevista, e colocar teria inflado o escopo sem necessidade demonstrada.

## Resumindo

A parte mais valiosa não foi a IA escrevendo texto, foi ela perguntando "o que falta aqui" de um jeito mais sistemático do que eu faria sozinho relendo o documento pela terceira vez. O problema é o oposto: sempre que faltava informação, a tendência natural do texto gerado era preencher com algo plausível em vez de deixar em branco marcado como pendência. Isso eu tive que caçar manualmente, artefato por artefato, e é o motivo de quase todo requisito neste repositório estar marcado como "acordado" ou "inferido", essa distinção não veio pronta, eu que tive que impor.
