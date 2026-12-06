# Resultados

## Grupo

 - Ítalo Lemos
 - Arthur Antunes
 - Jefferson Clebson
 - Renato Lira

## Passo 1

Inicialmente, executamos a rota /checkout algumas vezes e o tempo de resposta retornado para cada uma das chamada foi acima de 2 segundos. Muito devagar.

![tempo de resposta /checkout](./screenshots/0.png)

## Passo 2

Através do Prometheus, vimos que uma das rotas retornava erro e que ela era a própria rota de checkout. A consulta abaixo mostra isso especificamente:

![/checkout retornando 500](./screenshots/2a.png)

A taxa de erro dessa rota pode ser encontrada através dessa consulta:

![taxa de erro de /checkout](./screenshots/2b.png)

O percentil de todas as rotas pode ser encontrado através da consulta abaixo. Através desses resultados, fica claro que a taxa lenta é a da rota de checkout. As outras podem ser consideradas normais.

![p95 das rotas](./screenshots/2c.png)

## Passo 3

Através dessa consulta no Grafana, vimos que os tipos de erros que aparecem são os seguintes listados na tabela:

![tipos de erro](./screenshots/3a.png)

E a que acontece com maior frequência é a "falha ao buscar recomendações", porém esse erro é da rota de produtos e o que afeta o cliente são os erros da rota de checkout. A própria rota /produtos mostra uma lista padrão caso ela não responda a tempo.

Esses são alguns exemplos de logs da rota /checkout:

![exemplos de logs](./screenshots/3b.png)

## Passo 4

A métrica `db_conexoes_em_uso` tem o valor igual a 2 sempre que é consultada e isso quer dizer que as conexões estão sempre ocupadas com clientes tentando fazer checkout. Logo, haverão sempre 6 clientes esperando na fila e apenas parte deles vai ser atendida sem que o timeout ocorra. Como pode ser visto nos screenshots abaixo, o valor da métrica `db_conexoes_em_uso` é sempre igual ao valor da variável `pool_size` mostrado nos logs do Grafana.

![screenshot do grafana](./screenshots/4a.png)

![screenshot do prometheus](./screenshots/4b.png)

Agora que entendemos isso podemos abrir o `compose.yaml`, arquivo no qual o valor do pool do banco é configurado e também onde pode ser alterado.

![screenshot do compose.yaml](./screenshots/4c.png)

## Passo 5

Levando em consideração a investigação, decidimos mudar o valor da variável `DB_POOL_SIZE` do `componse.yaml` para 12. Esse valor garante que haverá uma folga considerável mesmo que o número máximo de usuários concorrentes seja antigido. Esse valor é uma palpite, um valor mais adequado poderia ser encontrado ao executar uma categoria de testes de performance chamada de teste de concorrência.

![atualização do db pool](./screenshots/5a.png)

Essa mundança corrigiu o problema como mostram as consultas abaixo:

1. Taxa de erro foi a zero. Essa consulta mostra que nenhum erro foi retornado 5 minutos após a correção e o quanto a taxa da rota de checkout melhorou:

![taxa de requisicoes apos correcao](./screenshots/5b.png)

2. O p95 da rota de checkout caiu de aproximadamente 4.18 para 1.46:

![p95 apos correcao](./screenshots/5c.png)

3. O valor da métrica `db_conexoes_em_uso` agora varia como mostra essas três consultas:

![metrica db_conexoes_em_uso apos correcao](./screenshots/5d.png)
![metrica db_conexoes_em_uso apos correcao](./screenshots/5e.png)
![metrica db_conexoes_em_uso apos correcao](./screenshots/5f.png)

4. E esse print do Grafana mostra que o erro relacionado ao pool do banco de dados parou de ser retornado logo após subirmos o container com a correção:

![log grafana apos correcao](./screenshots/5g.png)

Os outros erros continuam aparecendo pois não tem relação com o problema que foi corrigido. Além disso não afetam o usuário diretamente como fazia o da rota de checkout.
