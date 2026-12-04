# P1: Análise de viabilidade para um caso real



Projeto do P1 do Programa de Capacitação em Desenvolvimento de Agentes de IA (Softex e Trends IA).



## Resumo do caso



Uma instituição de ensino digital recebe milhares de mensagens mensais de estudantes sobre matrícula, documentos, pagamentos, calendário, revisão de notas, acesso ao ambiente virtual e solicitações administrativas. A direção propôs usar IA para classificar mensagens, encaminhar, produzir rascunhos, enviar respostas simples e apoiar decisões sobre notas e benefícios.



## Objetivo



Verificar onde a IA deve, ou não deve, ser usada, com testes de prompts sobre mensagens fictícias, e registrar uma recomendação por funcionalidade.



## Estrutura dos arquivos



- `MEMORANDO_TECNICO.md` (raiz): análise das funcionalidades, testes, critérios, resultados das versões de prompt, riscos, recomendação final e condições para reconsiderar. É o artefato principal deste projeto.

- `P1/README.md`: este arquivo.



Os arquivos de código do repositório (`main.py`, `config.py`, `llm_client.py`, `tests/`) pertencem ao P0 e não são parte da análise do P1. Eles foram usados apenas como base para os testes de prompt de classificação.



## Ferramentas utilizadas



- Gemini (modelo `gemini-3.6-flash`), acessado pela API, para executar os prompts de classificação.

- Claude, como apoio na elaboração da análise, dos prompts e na revisão do memorando. Todo o conteúdo foi revisado e testado antes de ser aceito.



## Como reproduzir os testes de prompt



1. Abra o `MEMORANDO_TECNICO.md`, na seção "Prompt protótipo v1", "v2" e "v3".

2. Copie o prompt, trocando `{mensagem}` por cada uma das mensagens fictícias da seção "Conjunto de casos de teste".

3. Execute no Gemini ou em outra interface de IA, e compare a resposta com os critérios da seção "Critérios de avaliação".



Os resultados registrados no memorando foram obtidos dessa forma, com mensagens fictícias.



## Link para o memorando



[MEMORANDO_TECNICO.md](../MEMORANDO_TECNICO.md)



## Vídeo de demonstração



Vídeo de demonstração (não listado, até 5 minutos): https://youtu.be/YNRgw3YCA4k



## Autor



Caroline Sousa dos Santos

