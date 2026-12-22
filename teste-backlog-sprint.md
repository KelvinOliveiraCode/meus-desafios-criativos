# Teste do Agente de Sprint no backlog do desafio

Prompt usado: [agente-priorizacao-sprints.md](./agente-priorizacao-sprints.md)

## Backlog de entrada

1. Confirmação de agendamento não chega por e-mail em alguns domínios. Estimativa: 5. Pedido por: suporte.
2. Permitir remarcar consulta em dois toques, direto na tela inicial. Estimativa: 8. Pedido por: produto.
3. Mensagem de erro genérica quando o horário é tomado por outro paciente durante a confirmação. Estimativa: 3. Pedido por: suporte.
4. Migrar o serviço de notificação para a nova fila. Depende do item 1. Estimativa: 8. Pedido por: time técnico.
5. Tela de histórico de consultas do paciente. Estimativa não informada. Pedido por: produto.
6. Reduzir o tempo de carregamento da lista de horários. Estimativa: 5. Pedido por: time técnico.

## Saída do agente

```
Sprint (capacidade 20):
| # | Item | Categoria | Pts | Justificativa (critério) |
| 1 | Confirmação de agendamento não chega por e-mail | bug | 5 | Critério 1: o paciente agenda e não recebe a confirmação, dúvida sobre a consulta existir. |
| 4 | Migrar serviço de notificação para a nova fila | divida-tecnica | 8 | Critério 3: desbloqueado pelo item 1; entra depois dele. Critério 4: reduz risco de novas falhas de notificação. |
| 3 | Mensagem de erro genérica na confirmação | bug | 3 | Critério 1: erro confunde o paciente no momento da confirmação; estimativa baixa entrega cedo (desempate). |

Total usado: 16/20

Fora da sprint:
- 6 (Reduzir tempo de carregamento): critério 4 desempata com 2, mas 16+5 = 21 estoura a capacidade de 20.
- 2 (Remarcar em dois toques): critério 5, valor claro, mas não cabe nos 4 pontos restantes (8 pts).

Precisa de refinamento:
- 5 (Tela de histórico de consultas): sem estimativa, não entra na sprint antes de ser refinado.
```

## Revisão do resultado

- Item sem estimativa: separado para refinamento, não entrou como se tivesse tamanho conhecido.
- Dependência: o item 4 apareceu depois do item 1.
- Capacidade: a soma (16) respeita os 20 pontos, e o item que estouraria ficou explicitamente fora com o motivo.
- Justificativas: todas citam um critério numerado do prompt.
