# Relatório NF3
Equipe e contribuições:Daniel Lucio Inacio Filho e Thiago  Cruzeiro
Data, versão MySQL e commit:  17/11/2026 – MySQL 8.4.13 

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
