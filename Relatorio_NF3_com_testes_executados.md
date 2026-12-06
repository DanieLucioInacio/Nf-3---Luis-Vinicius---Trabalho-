# Relatório NF3 – Loja Cerrado: testes e análise
> **Escopo:** testes realmente executados em SQLite nesta sessão, com esquema e dados reproduzidos do SQL do projeto. Não são evidências de execução MySQL 8.4/InnoDB. Itens que exigem servidor MySQL estão separados como pendentes.
## Identificação
- Integrantes: [preencher]
- Data: [preencher]
- Banco original do projeto: MySQL 8.4 / InnoDB (conforme relatório anterior)
- Ambiente desta bateria: SQLite via Python
## 1. Contagens iniciais
| Tabela | Registros |
|---|---:|
| CLIENTE | 5 |
| PEDIDO | 5 |
| PRODUTO | 5 |
| ITEM | 9 |
| CLIENTE_PF | 4 |
| CLIENTE_PJ | 1 |
| ENDERECO_ENTREGA | 3 |

## 2. Testes executados
| Teste | Status | Resultado |
|---|---|---|
| Contagem inicial das tabelas | PASSOU | `{'CLIENTE': 5, 'PEDIDO': 5, 'PRODUTO': 5, 'ITEM': 9, 'CLIENTE_PF': 4, 'CLIENTE_PJ': 1, 'ENDERECO_ENTREGA': 3}` |
| FK: pedido com cliente inexistente | PASSOU | `Rejeitado corretamente: FOREIGN KEY constraint failed` |
| CHECK: status fora da lista | PASSOU | `Rejeitado corretamente: CHECK constraint failed: status IN ('CONCLUIDO','PENDENTE','CANCELADO')` |
| CHECK: quantidade zero | PASSOU | `Rejeitado corretamente: CHECK constraint failed: qtd>0` |
| CHECK: sequência de endereço zero | PASSOU | `Rejeitado corretamente: CHECK constraint failed: seq>0` |
| PK composta de ENDERECO_ENTREGA | PASSOU | `Rejeitado corretamente: UNIQUE constraint failed: ENDERECO_ENTREGA.cid, ENDERECO_ENTREGA.seq` |
| PK composta de ITEM | PASSOU | `Rejeitado corretamente: UNIQUE constraint failed: ITEM.pid, ITEM.rid` |
| UNIQUE de CPF | PASSOU | `Rejeitado corretamente: UNIQUE constraint failed: CLIENTE_PF.cpf` |
| Relacionamento 1:N CLIENTE/PEDIDO | PASSOU | `[(101, 1), (102, 1)]` |
| Seleção de clientes de Catalao | PASSOU | `[(1, 'Ana'), (3, 'Carla'), (5, 'Eva')]` |
| Subtotal por pedido concluído | PASSOU | `[(101, 310), (103, 980), (104, 1130)]` |
| Faturamento total de pedidos concluídos | PASSOU | `2420` |
| HAVING: pedidos acima de R$ 500 | PASSOU | `[(102, 600), (103, 980), (104, 1130), (105, 1200)]` |
| Diferença LEFT JOIN com filtro no ON/WHERE | PASSOU | `{'filtro_no_ON': [('Ana', 101), ('Bruno', 103), ('Carla', 104), ('Diego', None), ('Eva', None)], 'filtro_no_WHERE': [('Ana', 101), ('Bruno', 103), ('Carla', 104)]}` |
| NOT IN com NULL | PASSOU | `[]` |
| Consulta parametrizada (entrada maliciosa como dado) | PASSOU | `[]` |
| VIEW v_localidades | PASSOU | `[(2, 'Paracatu')]` |
| Índice composto e EXPLAIN QUERY PLAN | PASSOU | `[(2, 0, 0, 'SEARCH PEDIDO USING COVERING INDEX ix_pedido_cid_status (cid=? AND status=?)')]` |
| ROLLBACK desfaz inserção | PASSOU | `0` |
| Backup/restauração de teste em SQLite | PASSOU | `{'PEDIDO': 5, 'ITEM': 9, 'subtotal_101': 310, 'subtotal_103': 980}` |

## 3. Consultas calculadas
- Clientes de Catalao: Ana (1), Carla (3), Eva (5).
- Pedidos concluídos: 101 = R$ 310,00; 103 = R$ 980,00; 104 = R$ 1.130,00.
- Faturamento concluído: **R$ 2.420,00**.
- LEFT JOIN com filtro no ON mantém Diego e Eva sem pedido concluído; o filtro no WHERE os elimina.
- `NOT IN` com NULL não retornou linha no teste.

## 4. Normalização
O modelo separa CLIENTE, PEDIDO, PRODUTO e ITEM. ITEM usa chave composta (pid,rid), e ENDERECO_ENTREGA usa (cid,seq). Para demonstrar formalmente 1FN, 2FN, 3FN e BCNF, ainda é necessário o enunciado da relação não normalizada, dependências funcionais e chaves candidatas do exercício. Não foi inventada uma decomposição.

## 5. Parâmetros
A consulta parametrizada recebeu `Ana' OR 1=1 --` como valor e retornou vazio, sem alterar a consulta. O teste foi em SQLite com `?`; o material MySQL Connector/Python usa `%s`.

## 6. Transações e concorrência
O ROLLBACK desfez a inserção de teste 9902. Concorrência entre duas sessões MySQL não foi executada. O fluxo indicado é baixa condicional, validação de uma linha alterada, registro do pedido e COMMIT na mesma transação; falhas devem provocar ROLLBACK.

## 7. Índice e plano
O índice SQLite `(cid,status)` foi utilizado no EXPLAIN QUERY PLAN para a consulta testada. Isso não é um plano MySQL nem uma medição de desempenho. Ainda é necessário repetir com EXPLAIN/EXPLAIN ANALYZE no MySQL.

## 8. View e privilégios
A view `v_localidades` retornou `(2, Paracatu)` para cid=2. GRANT/REVOKE não foi executado; depende de usuários no servidor MySQL.

## 9. Backup/restauração
Backup SQLite restaurado com 5 pedidos, 9 itens, subtotal do pedido 101 = R$310 e pedido 103 = R$980. Não substitui o script mysqldump/restore do repositório.

## 10. Senhas
Argon2id/salt foi explicado conforme o material, mas a biblioteca não foi executada nesta bateria.

## 11. Questão final
Alternativa correta: **C** – baixa condicional dentro de transação, exige uma linha alterada, registra pedido e confirma; em falha, desfaz.

## 12. Pendências MySQL
- Repetir testes no MySQL 8.4/InnoDB e capturar prints.
- Concorrência com duas sessões simultâneas.
- EXPLAIN/EXPLAIN ANALYZE antes/depois do índice.
- GRANT/REVOKE e teste de acesso à view/tabela.
- Backup/restore com scripts do projeto.
- Argon2id com biblioteca real.
- Normalização formal com dependências e decomposição.
- Preencher integrantes/data/commit e verificar limpeza dos IDs temporários.

## Conclusão
A validação SQLite confirmou regras de integridade, consultas, agregações, parâmetros, view, índice e backup/restauração na reprodução do esquema. O faturamento concluído calculado foi R$ 2.420,00. A entrega ainda precisa de evidências específicas do MySQL para os testes listados.
