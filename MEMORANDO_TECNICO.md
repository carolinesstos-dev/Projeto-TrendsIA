\## Resultados do prompt v1 (classificação de mensagens)



| Nº | Mensagem fictícia | Resposta do modelo | Formato correto | Assunto correto | Confiança declarada | Observação |

|---|---|---|---|---|---|---|

| 1 | Quero pedir a revisão das minhas notas. | \["revisão de notas"] | Sim | Sim | Alta | Caso simples, sem ambiguidade. |

| 2 | Emitir novo boleto para pagamento. | \["pagamentos"] | Sim | Sim | Alta | Caso simples, sem ambiguidade. |

| 3 | Documentação e autorização para o estágio e realizar alteração cadastral | \["documentos", "solicitações administrativas"] | Sim | Parcial | Alta | Mensagem com três pedidos; o modelo indicou dois assuntos e não o terceiro. Confiança alta apesar da ambiguidade. |



\*\*Limitações observadas nesta versão:\*\*

\- A confiança foi declarada como alta nos três casos, inclusive no caso de múltiplos assuntos.

\- O caso 3 mostra que "alteração cadastral" não se encaixa bem nas categorias definidas, o que é uma limitação da tarefa, não apenas do modelo.

\- O prompt não orientou o modelo sobre o que fazer com um pedido que não se encaixa em nenhuma categoria.

