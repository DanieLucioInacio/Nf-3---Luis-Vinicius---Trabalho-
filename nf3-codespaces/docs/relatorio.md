# Relatório NF3
Equipe e contribuições:Daniel Lucio Inacio Filho e Thiago  Cruzeiro
Data, versão MySQL e commit:  17/11/2026 – MySQL 8.4.13 


## Respostas


1) Execute os experimentos um comando por vez, porque alguns erros são intencionais:


-- FK inexistente: falha, não cria cliente automaticamente.
START TRANSACTION;
INSERT INTO PEDIDO(pid,cid,status) VALUES(9901,450,'PENDENTE');
ROLLBACK;


```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`loja_cerrado`.`PEDIDO`, CONSTRAINT `fk_pedido_cliente` FOREIGN KEY (`cid`) REFERENCES `CLIENTE` (`cid`) ON DELETE RESTRICT ON UPDATE CASCADE)

```
Para fazer o diagrama ER do banco eu usei mermaid usando esse editor live:

https://mermaid.live/edit#pako:eNqdkkFvgjAUx79K885gWhwgvYqHHYwL08tCsjS0YjNoWWkTHfrdF0TMDImH9fb--fX3Xl_aQaG5AArCpJKVhtW5Qgih5e59u1mvMnQ--77u0CZLVxmiqKlYIdqBGbIeON-Az9ftao0oKrSyTKob95Zt0t1y-6AaSamKyvHReO_aDXV_WmukKpHkk0ixWkxCUTNZDenl75jPjZxZgbThwqTMTqWtZda1D9bxUf-YdF9pZlFjZCGmgw6L-WOVyqJvx5SV9vTMAR6URnKg1jjhQS1MzfoSrq4c7EHUIgeKcjCCu6PPmfnyC11pk0Ou-vsNUx9a16PCaFcegO5Z1QoPXNMv6fZJ7ohQXJildsoCJSS6OoB2cARK4ni2CIIkIXiBQxKTFw9OQIN4loQ4xPMEz0lA4mh-8eDn2hbPFnGIMcZBhOMoCcPk8guMt8VS

```mermaid
---
title: Order example
---
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    CUSTOMER }|..|{ DELIVERY_ADDRESS : uses

```

## Modelagem e normalização
Cardinalidades, chaves, dependências, formas normais e limitações das FKs.

Modelagem e normalização

Teste de chave estrangeira (FK)

Foi realizada uma tentativa de cadastrar um pedido utilizando um cliente que não existia no banco de dados. O MySQL apresentou o erro 1452 e impediu o cadastro.

Teste de relacionamento 1:N

Foi realizado um teste cadastrando dois pedidos para o mesmo cliente. O resultado demonstrou que um cliente pode possuir vários pedidos.

## Consultas
SQL próprio, resultado esperado, resultado observado, interpretação.

## Administração
Plano antes/depois do índice; custo de escrita; view e trigger; permissões.

## Transações
| Cenário | Ordem A/B | Resultado observado | Causa | Correção |
|---|---|---|---|---|
| Leitura suja | | | | |
| Não repetível | | | | |
| Fantasma | | | | |
| Atualização perdida | | | | |
| Bloqueio | | | | |
| Deadlock | | | | |

## Recuperação
Arquivo, checksum, base restaurada, comparação de conteúdo e tempo medido.

## Modelos e distribuição
Partição x réplica; desatualização; objetos persistentes; JSON, chave-valor e grafos.

## Limitações e autoria
Separe medição, simulação e proposta. Não anexar senhas ou .env.
