

rate(http_requests_total[1m]): 

http_requests_total[1m] é um range vector selector. Retorna, para cada série temporal da métrica http_requests_total, todas as amostras coletadas no último 1 minuto, contado a partir do instante da avaliação. Se o Prometheus faz scrape a cada 15s, cada série traz cerca de 4 amostras. Sozinho, quase não serve para nada. O resultado é um range vector. Não dá para desenhar isso num gráfico do Grafana nem do Prometheus, e a interface dá erro se você pedir o modo Graph. Só aparece na aba Table, como lista crua de amostras. Ele existe para alimentar funções.

rate = (último valor − primeiro valor) / (tempo da última − tempo da primeira)

O resultado de rate() é a velocidade média com que o counter cresceu, em unidades por segundo, durante a janela escolhida.

Para rate(http_requests_total[1m]) = 0,62:

"No último minuto, o serviço recebeu em média 0,62 requisições por segundo."

## Exemplos de Consulta

### Quais foram os valores brutos que o Prometheus coletou para cada série no último minuto?

```
http_requests_total[1m]
```

Não é uma pergunta sobre o serviço (tráfego, erros), é uma pergunta sobre os dados armazenados. O resultado mostra, para cada série, a lista de amostras com timestamp.

Exemplo de resposta:

```
{path="/checkout", status="200", instance="a"} =>
  1024 @ 10:00:00
  1031 @ 10:00:15
  1040 @ 10:00:30
  1052 @ 10:00:45
```
Em 1031 @ 10:00:15:

- @ 10:00:15 → o Prometheus fez um scrape (coleta) nesse momento;
- 1031 → o valor que a aplicação informou naquele scrape, ou seja, o counter http_requests_total.

### Quantas requisições por segundo cada série está recebendo?

```
rate(http_requests_total[1m])
```

É a média de requisições por segundo no último minuto. É o uso mais comum.


### Quantas requisições por segundo cada rota está recebendo agora?

sum by (path) (rate(http_requests_total[1m]))

Respostas

1.a 

```
http_requests_total{status=~"5.."}
```

1.b

```
sum(rate({path="/checkout", status="500"}[1m]))
  /
sum(rate(http_requests_total{path="/checkout"}[1m]))
```

### Qual tempo 95% das requisições de cada rota não ultrapassam?

```
histogram_quantile(0.95,
  sum by (path, le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

O p95 é o tempo abaixo do qual ficam 95% das requisições.

Se o p95 do /checkout é 1,5s:

- 95% das requisições terminaram em até 1,5s
- 5% demoraram mais que isso.

O p95 é preferido à média porque mostra a experiência dos usuários mais prejudicados, que a média esconde.

Um p95 calculado mostra a latência média da vida inteira do processo, e não a de agora.

O rate transforma cada bucket em "requisições por segundo nos últimos 5 minutos".

sum by (path, le) soma as séries que têm o mesmo path e o mesmo le, descartando o resto (instance, method etc.).