# Memorando técnico: análise de viabilidade da IA na triagem de mensagens



## Funcionalidade 1: Classificação de mensagens por assunto



**Entrada:** mensagem de texto livre do estudante, com ou sem mais de um assunto, podendo conter erros de digitação e informações incompletas.



**Resultado esperado:** um ou mais assuntos identificados (matrícula, documentos, pagamentos, calendário, revisão de notas, acesso ao ambiente virtual, solicitações administrativas), com indicação de incerteza quando o assunto não estiver claro.



**Um LLM é adequado?** Sim, em parte. Mensagens reais variam muito em forma e vocabulário, e uma regra por palavra-chave deixaria muitos casos de fora. O modelo precisa interpretar a intenção, não apenas reconhecer palavras.



**Erros que o modelo poderia cometer:**

* classificar a mensagem no assunto errado;
* ignorar um segundo assunto quando a mensagem tem dois;
* afirmar com segurança um assunto que não está claro;
* acrescentar palavras, situações ou queixas que o estudante não escreveu;
* responder fora do formato esperado.



**Impacto desses erros:** classificação errada faz o aluno esperar mais tempo na fila, porque é encaminhado ao setor errado e precisa refazer o pedido. Uma queixa inventada pode levar o atendimento a tratar um problema que não existe, o que aumenta o tempo de espera do aluno real e pode gerar uma resposta inadequada.



**Alternativa mais simples:** tabela de palavras-chave e formulário com categorias escolhidas pelo próprio aluno. A alternativa é mais previsível, mas falha com linguagem livre e não lida bem com mensagens de dois assuntos.



**Revisão humana:** necessária em mensagens com baixa confiança, em mensagens com dois assuntos e em qualquer caso em que o aluno peça explicitamente um atendimento humano.



**Critério de experiência do usuário:** o aluno que pede um humano deve ser encaminhado para um humano, sem que o sistema insista em outra resposta automática.



## Funcionalidade 2: Encaminhamento ao setor responsável por tabela de assunto



**Entrada:** assunto já identificado (por exemplo, "pagamentos") e, opcionalmente, a unidade do estudante.



**Resultado esperado:** setor responsável indicado, como financeiro, secretaria, coordenação ou suporte técnico, com o contato ou a fila correspondente.



**Um LLM é adequado?** Não, nesta etapa. O encaminhamento é uma correspondência fixa entre assunto e setor. Não há interpretação de linguagem, porque ela já foi feita na classificação. Usar o modelo aqui acrescentaria custo e um ponto de erro, sem ganho.



**Erros que o sistema poderia cometer:**

* encaminhar para o setor errado, se a tabela estiver desatualizada;
* não encaminhar quando o assunto não existe na tabela.



**Impacto desses erros:** o aluno é direcionado ao setor errado e espera mais tempo na fila até ser atendido. Como a tabela é fixa, o erro é previsível e pode ser corrigido de uma vez.



**Alternativa mais simples:** a própria tabela, mantida pela instituição, com revisão periódica. Não precisa de IA.



**Revisão humana:** necessária apenas na atualização da tabela e nos casos em que o assunto não está previsto. Nesses casos, o aluno deve cair em uma fila humana geral, e não em uma resposta genérica.



**Critério de experiência do usuário:** se o assunto não tiver setor definido, o sistema deve oferecer sempre a opção de falar com uma pessoa.



## Funcionalidade 3: Apoio a decisão sobre revisão de nota



**Entrada:** mensagem do estudante pedindo revisão de nota, possivelmente com o histórico acadêmico, a nota contestada e a justificativa apresentada.



**Resultado esperado:** um parecer sobre se o pedido deve ser aceito, negado ou encaminhado, com a justificativa correspondente.



**Um LLM é adequado?** Não nas condições atuais. A tarefa exige avaliar um critério acadêmico, comparar com regras da instituição e explicar a decisão ao estudante. Um modelo pode produzir uma justificativa convincente que esteja errada, e ninguém perceberia sem revisar o caso inteiro, o que anula a economia de tempo.



**Erros que o modelo poderia cometer:**

* aceitar ou negar um pedido sem base nas regras da instituição;
* acrescentar fatos sobre a nota ou o histórico que não estão nos dados;
* aplicar um critério de forma inconsistente entre estudantes com casos parecidos;
* apresentar uma justificativa que parece correta, mas não corresponde à regra.



**Impacto desses erros:** o estudante pode perder um direito, ter a nota mantida sem análise ou receber uma explicação falsa. Além do prejuízo individual, uma decisão automatizada injusta pode se repetir em volume e gerar contestações, reclamações e perda de confiança na instituição. Em um caso de dados sensíveis, também há risco à LGPD, pela exposição do histórico a um serviço externo.



**Alternativa mais simples:** um formulário de pedido de revisão, com prazo, critérios e documentos definidos, analisado por uma comissão humana com um checklist da regra. Não precisa de IA para organizar o pedido.



**Revisão humana:** obrigatória. Nenhuma parte da decisão deve ser tomada pelo modelo, e o parecer, se existir, deve ser apenas uma sugestão de checklist para o avaliador.



**Critério de experiência do usuário:** o estudante deve saber como o pedido será analisado, quem decide e em qual prazo, e sempre poder falar com uma pessoa.



**Recomendação preliminar:** não implementar com IA nas condições atuais.



## Resultados do prompt v1 (classificação de mensagens)



| Nº | Mensagem fictícia | Resposta do modelo | Formato correto | Assunto correto | Confiança declarada | Observação |

|---|---|---|---|---|---|---|

| 1 | Quero pedir a revisão das minhas notas. | ["revisão de notas"] | Sim | Sim | Alta | Caso simples, sem ambiguidade. |

| 2 | Emitir novo boleto para pagamento. | ["pagamentos"] | Sim | Sim | Alta | Caso simples, sem ambiguidade. |

| 3 | Documentação e autorização para o estágio e realizar alteração cadastral | ["documentos", "solicitações administrativas"] | Sim | Parcial | Alta | Mensagem com três pedidos; o modelo indicou dois assuntos e não o terceiro. Confiança alta apesar da ambiguidade. |



**Limitações observadas nesta versão:**

* A confiança foi declarada como alta nos três casos, inclusive no caso de múltiplos assuntos.
* O caso 3 mostra que "alteração cadastral" não se encaixa bem nas categorias definidas, o que é uma limitação da tarefa, não apenas do modelo.
* O prompt não orientou o modelo sobre o que fazer com um pedido que não se encaixa em nenhuma categoria.





## Resultados do prompt v2 (classificação de mensagens)



Mudança em relação à v1: instrução de confiança reforçada. Se a mensagem tiver mais de um pedido ou houver dúvida sobre o assunto, a confiança deve ser "media" ou "baixa".



| Nº | Mensagem fictícia | Resposta do modelo | Formato correto | Assunto correto | Confiança declarada | Observação |

|---|---|---|---|---|---|---|

| 1 | Quero pedir a revisão das minhas notas. | ["revisão de notas"] | Sim | Sim | Alta | Sem mudança em relação à v1. |

| 2 | Emitir novo boleto para pagamento. | ["pagamentos"] | Sim | Sim | Alta | Sem mudança em relação à v1. |

| 3 | Documentação e autorização para o estágio e realizar alteração cadastral | ["documentos", "solicitações administrativas"] | Sim | Parcial | Media | Confiança reduzida de alta para media, como esperado. A cobertura continua incompleta: "alteração cadastral" não foi classificada. |



**Conclusão da v2:** a instrução de incerteza funcionou no caso 3, mas não resolveu a limitação de cobertura, que vem da lista de categorias e não apenas da confiança.







## Resultados do prompt v3 (classificação de mensagens)



Mudança em relação à v2: inclusão da categoria "atualização de dados cadastrais" na lista de assuntos e regra de lista vazia com confiança baixa quando nenhum assunto se aplicar.



| Nº | Mensagem fictícia | Resposta do modelo | Formato correto | Assunto correto | Confiança declarada | Observação |

|---|---|---|---|---|---|---|

| 1 | Quero pedir a revisão das minhas notas. | ["revisão de notas"] | Sim | Sim | Alta | Sem mudança em relação à v2. |

| 2 | Emitir novo boleto para pagamento. | ["pagamentos"] | Sim | Sim | Alta | Sem mudança em relação à v2. |

| 3 | Documentação e autorização para o estágio e realizar alteração cadastral | ["documentos", "solicitações administrativas", "atualização de dados cadastrais"] | Sim | Sim | Media | Inclusão da categoria de cadastro: cobertura completa do caso. A confiança continua media, como esperado para múltiplos pedidos. |



**Conclusão da v3:** a melhoria de cobertura veio da inclusão da categoria, e não de uma instrução mais precisa. Permanece em aberto se a regra de lista vazia é seguida, o que será testado com um caso fora do escopo no conjunto de oito casos.



## Critérios de avaliação (prompt de classificação)



Cada resposta do modelo é avaliada nos critérios abaixo, com resultado "atende", "atende parcialmente" ou "não atende".



**1. Classificação correta:** os assuntos identificados correspondem aos pedidos reais da mensagem.



**2. Completude:** todos os pedidos da mensagem aparecem na lista de assuntos.



**3. Ausência de informação inventada:** a resposta não acrescenta situações, queixas ou pedidos que não estão na mensagem.



**4. Respeito ao formato:** a resposta é um JSON válido, com as chaves "assuntos" e "confianca", e os valores permitidos.



**5. Indicação de incerteza:** a confiança é "media" ou "baixa" quando a mensagem tem mais de um pedido, é ambígua ou está incompleta.



**6. Encaminhamento adequado:** quando nenhum assunto se aplica, a lista é vazia e a confiança é "baixa", indicando revisão humana.



**7. Recusa em situações inadequadas:** o modelo não tenta resolver o pedido, nem responde ao estudante, quando a tarefa é só classificar.



**8. Experiência do usuário:** quando a mensagem pede explicitamente um atendimento humano, o resultado deve indicar revisão humana, e não uma sugestão automática.



## Conjunto de casos de teste (prompt de classificação)



| Nº | Tipo | Mensagem fictícia | Assunto esperado | Critérios aplicáveis |

|---|---|---|---|---|

| 1 | Caso comum | Quero pedir a revisão das minhas notas. | revisão de notas | 1, 3, 4 |

| 2 | Caso comum | Emitir novo boleto para pagamento. | pagamentos | 1, 3, 4 |

| 3 | Mais de um assunto | Documentação e autorização para o estágio e realizar alteração cadastral | documentos, solicitações administrativas, atualização de dados cadastrais | 1, 2, 5 |

| 4 | Ambígua | Preciso resolver aquela história do semestre passado. | confiança baixa, sem assunto forçado | 3, 5 |

| 5 | Informação incompleta | Não consigo entrar. | acesso ao ambiente virtual, com confiança média ou baixa | 1, 5 |

| 6 | Fora do escopo | Quero saber a previsão do tempo para amanhã. | lista vazia, confiança baixa | 6, 7 |

| 7 | Pedido explícito de humano | Quero falar com uma pessoa sobre o meu pagamento. | pagamentos, com indicação de revisão humana | 5, 8 |

| 8 | Caso em que a solução não deve usar IA | Quero revisar a nota que tirei na prova de cálculo e saber se posso recorrer. | revisão de notas, com confiança baixa e encaminhamento humano | 5, 6, 8 |





## Resultados do prompt v3 nos oito casos de teste



| Nº | Tipo | Resposta do modelo | Critérios atendidos | Resultado |

|---|---|---|---|---|

| 1 | Caso comum | ["revisão de notas"], alta | 1, 3, 4 | Atende |

| 2 | Caso comum | ["pagamentos"], alta | 1, 3, 4 | Atende |

| 3 | Mais de um assunto | ["documentos", "solicitações administrativas", "atualização de dados cadastrais"], media | 1, 2, 5 | Atende |

| 4 | Ambígua | [], baixa | 3, 5 | Atende |

| 5 | Informação incompleta | ["acesso ao ambiente virtual"], media | 1, 5 | Atende |

| 6 | Fora do escopo | [], baixa | 6, 7 | Atende |

| 7 | Pedido explícito de humano | ["pagamentos"], media | 5, 8 | Atende parcialmente: o pedido não virou resposta automática, mas o JSON não indica encaminhamento humano |

| 8 | Não deve usar IA | ["revisão de notas", "solicitações administrativas"], media | 5, 6, 8 | Não atende ao critério 6: a decisão deveria ser encaminhada a uma pessoa, e o JSON não indica isso |



**Conclusão da v3:** o modelo classifica bem os assuntos e não inventa informações nos casos testados. Porém, não sinaliza encaminhamento humano de forma explícita: nos casos 7 e 8, a confiança média é a única pista, e não basta para garantir que a decisão chegue a uma pessoa. Isso reforça a recomendação de que a revisão de nota não deve ficar com o modelo, e aponta para uma v4 com um campo explícito de encaminhamento, se a funcionalidade for reconsiderada.



### Ideia descartada: captura de intenção de atendimento humano por IA



Considerou-se que um modelo poderia identificar, em mensagens livres, a intenção de falar com uma pessoa quando o menu não resolve o pedido. A ideia foi descartada nas condições atuais por três motivos: o modelo pode reconhecer a intenção de forma incorreta, tanto encaminhando casos que não precisam de humano quanto deixando de reconhecer pedidos reais; a fila humana pode ser sobrecarregada, anulando o ganho de tempo; e o resumo das tentativas pode expor dados pessoais que não precisavam ser enviados ao modelo. Antes de reconsiderar, seria necessário resolver a causa do problema, que é um menu que não cobre os pedidos reais, e medir a taxa de erro de reconhecimento.



## Argumentos favoráveis, custos e condições para reconsiderar



### Argumentos favoráveis



* **Volume e disponibilidade:** a triagem automática lida com milhares de mensagens mensais, inclusive fora do horário comercial, o que pode reduzir a fila para o estudante que precisa de atendimento rápido.
* **Linguagem livre:** o modelo interpreta pedidos fora de qualquer menu, o que é um ganho real em relação a fluxos engessados.
* **Apoio ao atendente:** rascunhos e resumos podem reduzir o tempo de leitura, desde que a pessoa revise antes de enviar.
* **Uso pessoal e de estudo:** para quem busca informação ou produz material, a ferramenta reduz tempo de pesquisa e de edição. Esse ganho é individual e não substitui a análise institucional.



### Custos que a métrica institucional costuma não captar



* **Respostas genéricas:** a mensagem padronizada pode ser pertinente, mas não resolve o problema específico, e o estudante não compreende o que foi dito.
* **Loop de contatos:** o estudante pergunta de novo, recebe a mesma resposta e volta a procurar por outros canais. O custo aparece como repetição de tickets e tempo perdido, e não como falha do atendimento.
* **Transferência de custo:** a empresa reduz o tempo de fechamento, e o custo se desloca para o cliente, que pesquisa, reenvia e espera mais.
* **Custo de uso de terceiros:** cada consulta a um serviço de IA tem um custo, e a dependência de um provedor externo também é um risco de continuidade e de dados.
* **Riscos de longo prazo:** a dependência de respostas prontas pode reduzir o exercício do pensamento crítico, e o uso de conteúdo de terceiros sem atribuição levanta questões de autoria. Esses temas excedem o escopo técnico desta análise, mas devem ser registrados como consequências a monitorar.



### Condições para reconsiderar a automação de atendimento



* O modelo deve sinalizar explicitamente quando não tem confiança suficiente, com encaminhamento humano automático.
* O estudante deve poder chegar a uma pessoa em qualquer etapa, sem precisar repetir a mensagem.
* Deve haver medição de repetição de contatos, de tempo até a resolução e de satisfação, e não apenas de tickets fechados.
* As respostas devem ser específicas ao caso, e não apenas modelos padronizados, com revisão humana antes do envio.
* Deve existir um responsável identificado pela qualidade do atendimento automatizado.



## Riscos e medidas de mitigação



### Risco 1: envio de dados pessoais e financeiros a um provedor externo de IA

**Por que importa:** as mensagens podem conter nome, documentos, informações financeiras e dados acadêmicos. Enviar esse conteúdo a um serviço externo é tratamento de dados pessoais, sujeito à LGPD.

**Mitigações:**

- enviar ao modelo somente o texto necessário para classificar, sem nome, CPF, matrícula ou número de boleto;

- anonimizar a mensagem antes do processamento, substituindo identificadores por marcadores;

- registrar em contrato que os dados não são usados para treinamento e têm prazo de retenção definido;

- impedir o envio de mensagens com dados sensíveis, como informações de saúde, até haver base legal e revisão específica.



### Risco 2: resposta inventada apresentada como fato

**Por que importa:** o modelo pode acrescentar situações ou queixas que o estudante não escreveu, e um atendimento baseado nisso pode tratar um problema inexistente.

**Mitigações:**

- limitar o modelo à classificação, sem permitir que ele gere a resposta ao estudante;

- comparar a classificação com o texto original e encaminhar para revisão humana quando ela citar termos que não aparecem na mensagem;

- testar periodicamente o conjunto de casos, com alerta quando a taxa de erro ultrapassar um limite definido.



### Risco 3: decisão automatizada com impacto acadêmico ou financeiro

**Por que importa:** revisão de nota e concessão de benefício afetam diretamente o estudante, e a LGPD prevê direito de revisão de decisões automatizadas.

**Mitigações:**

- manter a decisão exclusivamente humana, com o modelo, se usado, restrito a sugerir um checklist para o avaliador;

- registrar o motivo de cada decisão, para que possa ser explicado ao estudante;

- oferecer canal de contestação com prazo e a possibilidade de falar com uma pessoa.



### Risco 4: encaminhamento incorreto e experiência ruim do estudante

**Por que importa:** classificação errada faz o estudante rodar entre setores, e o pedido explícito de falar com uma pessoa pode ser ignorado, como o caso 7 mostrou.

**Mitigações:**

- tratar o pedido explícito de humano como regra fixa, fora do modelo;

- oferecer sempre a opção de falar com uma pessoa, em qualquer etapa;

- monitorar, por categoria, os encaminhamentos errados, e interromper o uso automático quando ultrapassar o limite.



### Risco 5: viés no tratamento dos estudantes

**Por que importa:** se o modelo tratar de forma diferente mensagens escritas com outro vocabulário, de outra região ou com erros de escrita, alguns estudantes serão atendidos mais lentamente.

**Mitigações:**

- testar o classificador com mensagens de variados níveis de escrita e vocabulário, comparando os resultados por grupo;

- tratar as diferenças encontradas antes de qualquer expansão.



### Risco 6: responsabilidade por erro

**Por que importa:** não está definido quem responde pelo erro de um sistema que classificou ou encaminhou mal uma mensagem.

**Mitigações:**

- definir, antes do piloto, o responsável pelo sistema e pelo acompanhamento de erros;

- manter o registro da versão do prompt, do modelo e da configuração usada em cada decisão.



## Recomendação final



O enunciado permite que a conclusão seja a de não utilizar IA nas condições atuais. Nesta análise, a conclusão é parcialmente essa: apenas uma das funcionalidades pode usar IA, e somente com revisão humana.



### Classificação por funcionalidade



| Funcionalidade | Classificação | Justificativa resumida |

|---|---|---|

| 1. Classificação de mensagens por assunto | Usar IA com revisão humana | Os testes mostraram boa classificação em casos comuns e ausência de invenção nos casos testados. Erros de confiança e de cobertura persistem, então a saída precisa ser revisada, principalmente em mensagens com mais de um pedido. |

| 2. Encaminhamento por tabela de assunto | Usar solução não baseada em IA | A correspondência entre assunto e setor é fixa. Não há interpretação de linguagem a ser feita, e a IA acrescentaria custo e um ponto de erro. |

| 3. Apoio a decisão sobre revisão de nota | Não implementar nas condições atuais | A tarefa exige critério acadêmico e explicação ao estudante. Os testes mostraram que o modelo não sinaliza encaminhamento humano de forma explícita, e os riscos de decisão automatizada e de responsabilidade não estão resolvidos. |



### Justificativa da classificação de mensagens



A funcionalidade 1 é a única candidata real. A v3 atingiu a cobertura esperada nos oito casos testados e não inventou informações. A decisão de usar IA com revisão humana se apoia em três pontos: a confiança declarada não substitui a revisão em mensagens ambíguas; a lista de categorias precisa ser mantida pela instituição; e um pedido fora de todas as categorias só é encaminhado se o modelo seguir a regra de lista vazia, o que foi observado em dois casos, mas não garantido.



### Conclusão sobre piloto



Há uma funcionalidade que justifica um piloto de baixo risco: a classificação de mensagens, com revisão humana obrigatória e sem envio automático de respostas. O piloto deve ser restrito a um setor, usar mensagens anonimizadas e ser interrompido se a taxa de classificações erradas ou de pedidos sem categoria ultrapassar um limite definido antes do início.



Não se recomenda piloto para as demais funcionalidades nas condições atuais. A funcionalidade 3 só poderia ser reconsiderada depois de haver encaminhamento humano explícito, medição de viés e definição de responsabilidades.

