# Relatório – Trabalho NF3: Banco de Dados

> **Importante:** este relatório registra os resultados que foram realmente observados nos prints enviados durante a execução no GitHub Codespaces. Os experimentos ainda não executados estão identificados como **PENDENTES**. Não foram inventadas saídas de terminal, medições ou resultados.

## Identificação

- **Integrantes:** [preencher com os nomes da equipe]
- **Data:** [preencher]
- **SGBD:** MySQL 8.4.13
- **Mecanismo de armazenamento:** InnoDB
- **Commit:** [preencher, se solicitado]

---

## 1. Preparação do ambiente

O projeto foi aberto no GitHub Codespaces. O ambiente de banco de dados foi iniciado com Docker Compose.

### 1.1 Inicialização do MySQL

**Comando executado:**
```bash
docker compose ps
```

**Resultado observado:**

O serviço `db` apareceu em execução e com estado `healthy`, indicando que o container do MySQL estava saudável.

### 1.2 Inspeção inicial do banco

**Comando executado:**
```bash
bash scripts/mysql.sh < sql/01_inspecao.sql
```

**Resultado observado no terminal:**

| Tabela | Quantidade de registros |
|---|---:|
| CLIENTE | 5 |
| PEDIDO | 5 |
| PRODUTO | 5 |
| ITEM | 9 |
| CLIENTE_PF | 4 |
| CLIENTE_PJ | 1 |
| ENDERECO_ENTREGA | 3 |

A consulta de inspeção apresentou as quantidades acima para as tabelas do banco `loja_cerrado`.

### 1.3 Versão e mecanismo de armazenamento

**Consulta executada:**
```sql
SELECT VERSION(),@@default_storage_engine;
```

**Resultado observado no terminal:**
```text
VERSION() | @@default_storage_engine
8.4.13    | InnoDB
```

O ambiente utilizou MySQL 8.4.13 e o mecanismo de armazenamento padrão InnoDB.

### 1.4 Experimento com arquivo CSV

**Comando executado:**
```bash
python labs/arquivos.py
```

**Resultado observado:**

O programa exibiu dois registros de venda relacionados à cliente Ana, apresentando cidades diferentes: Paracatu e Catalão.

**Interpretação:** o exemplo demonstra como dados repetidos em arquivos podem apresentar inconsistências. Quando a mesma informação de cliente aparece em mais de um registro, uma atualização feita em apenas um deles pode deixar os dados divergentes.

---

## 2. Modelo relacional, chaves e relacionamentos

### 2.1 Teste de chave estrangeira (FK)

Foi iniciada uma transação e realizada uma tentativa de inserir um pedido associado ao cliente de código `450`, que não existia na tabela `CLIENTE`.

**Comandos executados:**
```sql
START TRANSACTION;

INSERT INTO PEDIDO(pid,cid,status)
VALUES(9901,450,'PENDENTE');

ROLLBACK;
```

**Resultado observado no terminal:**
```text
ERROR 1452 (23000): Cannot add or update a child row:
a foreign key constraint fails
```

O MySQL rejeitou a inserção porque o valor informado para `cid` não correspondia a um cliente existente. O comando `ROLLBACK` foi executado em seguida.

**Conclusão:** a chave estrangeira garante a integridade referencial, impedindo que um pedido faça referência a um cliente inexistente.

### 2.2 Relacionamento 1:N entre CLIENTE e PEDIDO

Foi realizado um teste inserindo dois pedidos para o cliente de código `1`. Em seguida, foram consultados os pedidos associados a esse cliente.

**Comandos executados:**
```sql
START TRANSACTION;

INSERT INTO PEDIDO(pid,cid,status)
VALUES
(9902,1,'PENDENTE'),
(9903,1,'PENDENTE');

SELECT pid,cid
FROM PEDIDO
WHERE cid=1
ORDER BY pid;
```

**Resultado observado no terminal:**
```text
pid  | cid
101  | 1
102  | 1
9902 | 1
9903 | 1
```

O resultado mostrou quatro pedidos associados ao cliente de código `1`, sendo dois registros preexistentes e dois inseridos para o experimento.

**Interpretação:** esse resultado demonstra o relacionamento 1:N (um para muitos). Um cliente pode possuir vários pedidos, enquanto cada pedido está associado a um cliente.

**Atenção à limpeza:** o roteiro orientou executar `ROLLBACK` após o teste. O print disponível confirma o resultado do `SELECT`, mas não confirma visualmente a consulta posterior ao `ROLLBACK`. Confirme no ambiente que os registros `9902` e `9903` foram desfeitos antes de considerar a limpeza concluída.

### 2.3 Chave primária composta em ENDERECO_ENTREGA

**Status: PENDENTE — experimento proposto, mas sem resultado de terminal confirmado.**

Uma chave primária composta é formada por mais de uma coluna. Quando a chave é `(cid, seq)`, a combinação das duas colunas identifica unicamente cada endereço. Assim, o mesmo valor de `seq` pode aparecer para clientes diferentes, desde que a combinação completa não se repita.

**Comandos/resultados reais:** [executar o experimento e inserir aqui a saída do terminal].

### 2.4 Restrições CHECK e especialização PF/PJ

**Status: PENDENTE.**

Registrar aqui os comandos executados, as mensagens do MySQL e a interpretação dos testes de restrições CHECK e das tabelas de especialização de clientes pessoa física (PF) e pessoa jurídica (PJ).

---

## 3. Normalização

A normalização organiza as tabelas para reduzir redundâncias e evitar anomalias de inserção, atualização e exclusão.

- **1FN:** exige valores atômicos e ausência de grupos repetidos.
- **2FN:** exige 1FN e que os atributos não-chave dependam da chave inteira, sem dependências parciais de uma chave composta.
- **3FN:** exige 2FN e evita dependências transitivas inadequadas entre atributos não-chave.
- **BCNF:** exige que todo determinante de uma dependência funcional não trivial seja uma superchave.

**Experimentos específicos do projeto:** PENDENTES. Inserir os exemplos e resultados reais definidos no roteiro.

---

## 4. DDL, DML, filtros e ordenação

DDL é usado para definir ou alterar estruturas do banco, como tabelas. DML é usado para consultar e modificar os dados, como em `SELECT`, `INSERT`, `UPDATE` e `DELETE`.

**Consultas, saídas do terminal e respostas específicas do roteiro:** PENDENTES.

---

## 5. JOIN, GROUP BY, HAVING e subconsultas

- `JOIN` combina registros de tabelas relacionadas.
- `GROUP BY` agrupa registros para permitir cálculos agregados.
- `HAVING` filtra grupos após a agregação.
- Subconsultas são consultas utilizadas dentro de outra instrução SQL.

**Consultas, saídas do terminal e respostas específicas do roteiro:** PENDENTES.

---

## 6. SQL com Python, CTE, UNION e procedimentos

Uma CTE é uma expressão de tabela comum, declarada com `WITH`, que nomeia um resultado temporário para uso dentro de uma consulta. `UNION` combina resultados compatíveis e elimina duplicatas por padrão; `UNION ALL` mantém duplicatas. Python pode se conectar ao banco por meio de uma biblioteca apropriada e executar comandos SQL.

**Código, consultas e resultados de terminal do projeto:** PENDENTES.

---

## 7. Views, triggers e privilégios

Uma `VIEW` apresenta o resultado de uma consulta como uma tabela virtual. Uma `TRIGGER` executa uma ação em resposta a um evento definido no banco. Privilégios controlam quais operações cada usuário pode realizar.

**Experimentos, mensagens do terminal e resultados específicos do projeto:** PENDENTES.

---

## 8. Transações ACID e concorrência

ACID representa:

- **Atomicidade:** a transação é concluída integralmente ou não é aplicada.
- **Consistência:** a transação deve preservar as regras e restrições do banco.
- **Isolamento:** transações concorrentes devem respeitar o nível de isolamento configurado.
- **Durabilidade:** alterações confirmadas devem persistir.

`COMMIT` confirma as alterações de uma transação. `ROLLBACK` desfaz alterações ainda não confirmadas.

**Experimentos de concorrência e resultados do terminal:** PENDENTES.

---

## 9. Índices e funcionamento interno

Índices podem acelerar consultas, filtros e ordenações, mas ocupam espaço e podem aumentar o custo de operações de escrita. O benefício depende da estrutura dos dados e das consultas executadas.

**Comandos EXPLAIN, medições e resultados:** PENDENTES. Não inserir tempos ou planos de execução que não tenham sido medidos.

---

## 10. Backup e recuperação

Backups permitem recuperar dados após falhas ou perdas. A restauração deve ser testada para confirmar que os dados podem ser recuperados.

**Comandos de backup/restauração e resultados observados:** PENDENTES.

---

## 11–15. Demais atividades do roteiro

**PENDENTES — completar conforme os enunciados integrais do professor.**

Registrar para cada atividade:
1. objetivo do experimento;
2. comandos executados;
3. saída real do terminal;
4. interpretação do resultado;
5. conclusão relacionada ao conteúdo estudado.

---

## Conclusão parcial

Os experimentos confirmados demonstraram que a chave estrangeira impede a inclusão de um pedido associado a um cliente inexistente e que um cliente pode possuir vários pedidos, caracterizando o relacionamento 1:N. Também foi confirmado que o ambiente utilizou MySQL 8.4.13 com InnoDB. As demais conclusões devem ser adicionadas após a execução e conferência dos experimentos restantes.

## Evidências disponíveis

- Print da inicialização do container MySQL com estado saudável.
- Print da inspeção inicial e das quantidades de registros.
- Print da versão MySQL 8.4.13 e do mecanismo InnoDB.
- Print do experimento CSV com registros da cliente Ana em cidades diferentes.
- Print do erro 1452 no teste de chave estrangeira.
- Print do resultado do relacionamento 1:N, com os pedidos `101`, `102`, `9902` e `9903` para o cliente `1`.

**Observação final:** antes da entrega, substituir os campos pendentes pelos resultados reais, preencher os integrantes e a data, conferir o roteiro integral e revisar se o professor exige capturas de tela adicionais.
