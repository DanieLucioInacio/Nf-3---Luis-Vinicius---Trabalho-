# Relatório NF3
Equipe e contribuições:Daniel Lucio Inacio Filho e Thiago  Cruzeiro
Data, versão MySQL e commit:  17/11/2026 – MySQL 8.4.13 


## Respostas



**Disciplina:** Criação e Estruturação de Banco de Dados por Consultas  
**Equipe e contribuições:** Daniel Lucio Inacio Filho,André Soares,Tauan Luiz,Otavio Santos e Thiago Cruzeiro  
**Data:** 02/12/2026  
**SGBD:** MySQL 8.4.13  
**Mecanismo de armazenamento:** InnoDB  
**Ambiente:** GitHub Codespaces, Python e MySQL  
**Commit inicial:** 17/11/2026  

---

## 1. Preparação inicial e ambiente

Desenvolvemos o trabalho no GitHub Codespaces usando o terminal integrado do VS Code. Primeiro, conferimos as versões de Python, Docker e Docker Compose, rodamos o script de preparação do ambiente e subimos o serviço do MySQL.

O banco subiu normalmente e ficou com status *Healthy* no Docker Compose usando:

```bash
docker compose up -d --wait db
```

Para checar o status do serviço, utilizamos:

```bash
docker compose ps
```

E para rodar os comandos no MySQL pelo script do projeto, fizemos:

```bash
bash scripts/mysql.sh < sql/01_inspecao.sql
```

### 1.1 Inspeção inicial do banco

Na inspeção inicial da carga do banco Loja Cerrado, encontramos estas quantidades de registros:

| Tabela | Quantidade |
| :--- | :---: |
| `CLIENTE` | 5 |
| `PEDIDO` | 5 |
| `PRODUTO` | 5 |
| `ITEM` | 9 |
| `CLIENTE_PF` | 4 |
| `CLIENTE_PJ` | 1 |
| `ENDERECO_ENTREGA` | 3 |

### 1.2 Preparação do Python

Criamos um ambiente virtual para isolar as bibliotecas do projeto do restante do sistema:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Registramos as dependências em `evidencias/dependencias.txt`. Também tomamos cuidado para não enviar o arquivo `.env` ao GitHub, já que ele guarda as configurações de conexão.

### 1.3 Experimento com arquivos CSV

Rodamos o script:

```bash
python labs/arquivos.py
```

Ele gerou um CSV de vendas onde percebemos uma inconsistência: a mesma cliente, Ana, aparece ligada a cidades diferentes. Isso deixa bem clara uma limitação do CSV, pois o formato não traz nativamente chave estrangeira, transação, controle de concorrência nem recuperação de dados. Até dá para tratar isso na aplicação, mas exige código extra fora do arquivo.

### 1.4 Versão e mecanismo do MySQL

Executamos o comando:

```bash
bash scripts/mysql.sh -e 'SELECT VERSION(),@@default_storage_engine;'
```

O resultado mostrou **MySQL 8.4.13** com storage engine **InnoDB**, que garante transações, chaves estrangeiras, bloqueios e recuperação.

---

## 2. Modelo relacional, chaves e cardinalidades

O banco da Loja Cerrado organiza os dados em tabelas ligadas por chaves primárias e estrangeiras.

### 2.1 Chaves primárias e estrangeiras

A chave primária (PK) identifica cada linha de forma única, e a chave estrangeira (FK) liga tabelas garantindo que o registro referenciado exista:

* `CLIENTE`: PK `cid`
* `PEDIDO`: PK `pid` e FK `cid`
* `PRODUTO`: PK `rid`
* `ITEM`: PK composta `(pid, rid)`
* `ENDERECO_ENTREGA`: PK composta `(cid, seq)`

### 2.2 Experimento de chave estrangeira

Testamos inserir um pedido apontando para um cliente que não existe:

```sql
START TRANSACTION;

INSERT INTO PEDIDO(pid, cid, status)
VALUES(9901, 450, 'PENDENTE');

ROLLBACK;
```

O MySQL bloqueou com o **erro 1452** porque o cliente `450` não existia em `CLIENTE`, mostrando na prática como a FK protege a integridade referencial.

### 2.3 Relacionamento 1:N

Também testamos inserir dois pedidos para o mesmo cliente:

```sql
START TRANSACTION;

INSERT INTO PEDIDO(pid, cid, status)
VALUES
(9902, 1, 'PENDENTE'),
(9903, 1, 'PENDENTE');

SELECT pid, cid
FROM PEDIDO
WHERE cid = 1
ORDER BY pid;

ROLLBACK;
```

Os pedidos `9902` e `9903` ficaram ligados ao cliente `1`. Isso caracteriza uma relação `1:N` (um cliente pode ter vários pedidos, mas cada pedido é de um cliente só), e mostra que `cid` em `PEDIDO` não precisa ser único.

### 2.4 Chave composta

Em `ENDERECO_ENTREGA`, a PK composta `(cid, seq)` faz com que `seq` numere os endereços dentro de cada cliente. Clientes diferentes podem ter um endereço de sequência `1`, mas a mesma dupla `(cid, seq)` não pode se repetir.

### 2.5 Relacionamento N:N

Entre `PEDIDO` e `PRODUTO` há relação `N:N`, resolvida pela tabela associativa `ITEM`. Um pedido pode ter vários produtos e um produto pode entrar em vários pedidos. Os campos `qtd` e `preco` ficam em `ITEM` porque dependem daquele item dentro daquele pedido específico.

### 2.6 Entidade fraca

`ENDERECO_ENTREGA` funciona como entidade fraca porque depende do cliente para ser identificada — `seq` sozinho não basta globalmente. Já `PEDIDO` tem identidade própria por `pid`; ter uma FK não transforma uma tabela em entidade fraca automaticamente.

### 2.7 Especialização de clientes

Temos o supertipo `CLIENTE` e os subtipos `CLIENTE_PF` e `CLIENTE_PJ`, compartilhando a identidade por PK/FK para guardar dados específicos de pessoa física ou jurídica. A FK garante que o cliente exista em `CLIENTE`, mas não impede sozinha que alguém fique sem subtipo ou em mais de um — essas regras exigem validação extra via transação, procedimento ou regra da aplicação.

---

## 3. Normalização: 1FN, 2FN, 3FN e BCNF

Normalizar ajuda a cortar redundância e evitar anomalias de inserção, atualização e exclusão.

### 3.1 Primeira Forma Normal (1FN)

Na 1FN, os valores precisam ser atômicos dentro do domínio e sem grupos repetitivos. Colocar vários produtos separados por vírgula numa mesma coluna fere a 1FN; o certo é colocar cada item em sua própria linha.

### 3.2 Segunda Forma Normal (2FN)

Além de estar na 1FN, atributos não primos precisam depender da chave candidata inteira na 2FN. Numa tabela de matrícula com chave composta por aluno e curso, o nome do aluno depende só do aluno, não do par inteiro. Separar em `ALUNO`, `CURSO` e `MATRICULA` resolve a dependência parcial.

### 3.3 Terceira Forma Normal (3FN)

Na 3FN, para toda dependência funcional não trivial `X -> A`, `X` deve ser superchave ou `A` deve ser atributo primo. Guardar nome e cidade do cliente repetidos em `PEDIDO` gera dependência transitiva; o ideal é manter os dados do cliente em `CLIENTE` e referenciar pelo ID.

### 3.4 Forma Normal de Boyce-Codd (BCNF)

A BCNF é mais rigorosa que a 3FN: todo determinante de uma dependência funcional não trivial precisa ser superchave. Se numa alocação de aluno, disciplina e professor um professor determina a disciplina sem ser superchave da tabela original, precisamos decompor. Mesmo com decomposição sem perda de informação, nem sempre todas as dependências funcionais ficam preservadas por restrições locais.

### 3.5 Projeto físico

Para valores monetários, usamos `DECIMAL(10,2)` pela precisão decimal exata. Chaves podem usar tipos inteiros conforme o domínio, `NOT NULL` bloqueia nulos onde é obrigatório, e *charset* e *collation* afetam como os textos são guardados e comparados. Escolhemos o InnoDB por conta das transações e da integridade referencial.

---

## 4. DDL, DML, filtros e ordenação

* **DDL** mexe na estrutura do banco (`CREATE`, `ALTER`, `DROP`).
* **DML** altera os dados (`INSERT`, `UPDATE`, `DELETE`).
* **SELECT** busca dados (geralmente tratado didaticamente como DQL).

### 4.1 DELETE, TRUNCATE e DROP

`DELETE` apaga linhas e aceita `WHERE`; `TRUNCATE` limpa a tabela inteira sem `WHERE`; e `DROP` apaga a estrutura da tabela. Cada um tem impacto diferente e exige atenção.

### 4.2 Filtros

* `AND`: todas as condições precisam ser verdadeiras.
* `OR`: basta uma condição ser verdadeira.
* `IN`: confere se o valor está dentro de uma lista.
* `BETWEEN`: confere se o valor está dentro de um intervalo.
* `LIKE`: busca padrões em textos.
* `IS NULL`: testa valores nulos (não dá para usar `= NULL` no lugar).

### 4.3 Atualização segura

Antes de rodar um `UPDATE`, vale a pena rodar um `SELECT` com o mesmo `WHERE` para conferir o que vai mudar. Depois do `UPDATE`, `ROW_COUNT()` mostra quantas linhas foram afetadas.

### 4.4 Paginação

Usamos `LIMIT` e `OFFSET` junto com `ORDER BY` e critério de desempate para não bagunçar a ordem das páginas:

```sql
SELECT cid, nome, cidade
FROM CLIENTE
ORDER BY cidade, cid
LIMIT 10 OFFSET 0;
```

---

## 5. JOINs, GROUP BY, HAVING e subconsultas

Os `JOIN`s juntam dados de tabelas relacionadas.

### 5.1 INNER JOIN

Traz só o que existe nos dois lados. Na carga inicial, o `INNER JOIN` entre `CLIENTE` e `PEDIDO` retorna 5 linhas, já que Ana tem dois pedidos.

### 5.2 LEFT JOIN

Mantém todas as linhas da tabela à esquerda mesmo sem correspondência à direita. Na consulta de clientes e pedidos concluídos, colocar o filtro no `ON` preserva clientes sem pedidos concluídos; colocar no `WHERE` pode descartar quem não tem correspondência.

### 5.3 Clientes sem pedidos

Para achar clientes sem pedidos, usamos `NOT EXISTS`:

```sql
SELECT c.cid, c.nome
FROM CLIENTE c
WHERE NOT EXISTS (
    SELECT 1
    FROM PEDIDO p
    WHERE p.cid = c.cid
);
```

Na carga inicial, a cliente sem pedido é **Eva**.

### 5.4 GROUP BY e HAVING

`GROUP BY` agrupa linhas para funções de agregação. `WHERE` filtra linhas antes do agrupamento, e `HAVING` filtra os grupos depois de agrupar.

### 5.5 Resultados de referência

Conforme o roteiro do professor, os valores esperados são:

| Consulta / Indicador | Resultado esperado |
| :--- | :--- |
| Clientes de Catalão | Ana, Carla e Eva |
| `INNER JOIN` cliente/pedido | 5 linhas |
| Cliente sem pedidos | Eva |
| Pedido concluído 104 | R$ 1.130,00 |
| Pedido concluído 103 | R$ 980,00 |
| Total dos pedidos concluídos | R$ 2.420,00 |
| Ticket médio dos concluídos | R$ 806,67 |

O total dos concluídos vem da soma dos itens por pedido, e o ticket médio é calculado sobre o total de cada pedido concluído — não sobre a média solta de cada item.

### 5.6 EXISTS e IN

`EXISTS` verifica se a subconsulta devolve ao menos uma linha; `IN` checa pertencimento a uma lista ou subconsulta. Em consultas de ausência, `NOT EXISTS` costuma ser mais seguro que `NOT IN` quando há chance de aparecer `NULL`.

---

## 6. Recursos complementares e SQL na aplicação

Executamos consultas pelo Python usando driver com parâmetros (`%s`), como no comando de referência:

```bash
python scripts/sql_python.py --cidade Catalao
```

A consulta retorna Ana, Carla e Eva. Mesmo quando a entrada simula uma tentativa de SQL Injection, ela é tratada como valor pelo driver e não como comando SQL, evitando concatenação insegura de strings.

### 6.1 CTE

As CTEs criam conjuntos temporários nomeados para deixar consultas mais complexas mais fáceis de ler.

### 6.2 Funções de janela

Calculam métricas sobre um conjunto relacionado de linhas sem colapsar as linhas individuais, ao contrário do `GROUP BY`, que resume em uma linha por grupo.

### 6.3 CASE e COALESCE

`CASE` aplica condicionais dentro da consulta, e `COALESCE` retorna o primeiro valor não nulo da lista de argumentos.

### 6.4 UNION e UNION ALL

`UNION` junta resultados removendo duplicados; `UNION ALL` junta mantendo tudo, inclusive repetidos.

### 6.5 Procedimentos armazenados

Guardam lógica no servidor e são chamados com `CALL`. No exemplo do roteiro:

```sql
DROP PROCEDURE IF EXISTS listar_saldo;

DELIMITER $$

CREATE PROCEDURE listar_saldo(IN minimo INT)
BEGIN
    SELECT rid, descricao, saldo
    FROM ESTOQUE
    WHERE saldo >= minimo
    ORDER BY rid;
END$$

DELIMITER ;

CALL listar_saldo(5);
```

Vale lembrar que `DELIMITER` é comando do cliente para ler o script, não uma instrução SQL padrão enviada ao servidor.

---

## 7. Views, triggers e privilégios

### 7.1 Views

Uma *view* funciona como uma tabela virtual baseada numa consulta salva. A *view* do projeto exibe dados de pedidos concluídos sem expor CPF ou endereço, e numa *view* comum a consulta é armazenada (não é uma cópia materializada dos dados).

### 7.2 Triggers

Um trigger `AFTER UPDATE` no estoque consegue registrar mudanças usando `OLD` (antes) e `NEW` (depois). Como a tabela de auditoria usa InnoDB e entra na mesma transação, se fizermos `ROLLBACK`, o registro de auditoria também é desfeito.

### 7.3 Privilégios

Autenticação confirma quem é o usuário; autorização define o que ele pode fazer. A conta mais restrita do projeto acessa a *view* de vendas, mas não deveria acessar direto dados sensíveis como CPF, seguindo o princípio do menor privilégio.

### 7.4 Segurança

Boas práticas aplicadas e recomendadas:

* Não publicar senhas nem subir `.env` para o GitHub.
* Usar contas separadas por função, sem privilégios administrativos desnecessários.
* Revisar permissões periodicamente e proteger conexões e credenciais.
* Usar conta dedicada como *definer* de *views* em produção.

---

## 8. ACID e controle de concorrência

| Propriedade | O que garante |
| :--- | :--- |
| **Atomicidade** | Tudo é concluído ou tudo é desfeito |
| **Consistência** | As regras do banco são mantidas |
| **Isolamento** | Transações simultâneas não atrapalham umas às outras indevidamente |
| **Durabilidade** | O que foi confirmado (*commit*) fica salvo |

Na reserva do projeto, fazemos atualização condicional do saldo, checamos as linhas afetadas, gravamos a reserva e damos `COMMIT` (ou `ROLLBACK` se algo falhar).

### 8.1 SAVEPOINT

Cria um ponto intermediário dentro de uma transação para desfazer só uma parte com `ROLLBACK TO SAVEPOINT`.

### 8.2 Concorrência

Entre os problemas vistos no roteiro estão *dirty read* (ler dado não confirmado), *non-repeatable read* (ler valores diferentes do mesmo registro na mesma transação), *phantom read* (novas linhas surgirem numa nova leitura), *lost update* (uma atualização sobrescrever outra), *deadlock* (espera circular de bloqueios) e *starvation* (espera prolongada).

O InnoDB combina MVCC e bloqueios. `SELECT FOR UPDATE` trava registros para atualização coordenada, e acessar recursos sempre na mesma ordem ajuda a prevenir *deadlock*.

---

## 9. Índices e funcionamento interno

Índices aceleram buscas e evitam varreduras completas de tabela. No laboratório, são criados 100.000 pedidos sintéticos em `nf3_lab.PEDIDO_MASSA`, sem mexer na tabela `PEDIDO` original, com o índice composto `(cid, status, criado_em, id)`.

Pela regra do prefixo à esquerda, um índice começando por `cid` ajuda filtros que passam por `cid`, mas não necessariamente uma busca filtrando só por `criado_em`.

### 9.1 EXPLAIN e EXPLAIN ANALYZE

`EXPLAIN` mostra o plano estimado; `EXPLAIN ANALYZE` roda a consulta e mostra dados reais de execução. Vale comparar tipo de acesso, linhas estimadas vs. reais, ordenação e tempo. Não colocamos percentual de ganho neste relatório porque ele depende da medição real no ambiente.

### 9.2 Custos dos índices

Índices consomem espaço em disco, precisam ser atualizados em `INSERT`, `UPDATE` e `DELETE` (podendo encarecer escritas) e exigem acompanhamento e manutenção.

### 9.3 Funcionamento interno do InnoDB

* **Buffer pool:** mantém páginas de dados e índices em memória.
* **Redo log:** permite refazer alterações durante a recuperação.
* **Undo log:** desfaz alterações e sustenta versões antigas para o MVCC.
* **Binlog:** registra eventos usados em replicação e recuperação até um ponto no tempo (*PITR*).
* **Checkpoint:** avança a persistência das páginas e apoia a recuperação.
* **WAL:** garante que os registros de log necessários sejam gravados antes das páginas correspondentes.

---

## 10. Backup, recuperação e continuidade

Para backup e restauração do banco Loja Cerrado, os comandos de referência são:

```bash
bash scripts/backup.sh
```

E para restaurar em uma nova base (sem apagar a original):

```bash
ARQUIVO=$(cat backups/ultimo.txt)
bash scripts/restaurar.sh "$ARQUIVO"
```

### 10.1 Resultados de referência

Pelo roteiro:

* Base restaurada: **5 clientes** e **9 itens**.
* Soma geral dos itens: **R$ 4.220,00** (considera todos os estados de pedido).
* Total dos pedidos concluídos: **R$ 2.420,00** (considera apenas os concluídos).

### 10.2 RPO e RTO

* **RPO** (máxima perda de dados aceitável no tempo): meta proposta de até **24 horas**.
* **RTO** (tempo máximo desejado de recuperação): meta proposta de até **4 horas**.

São metas didáticas para o cenário do laboratório, não medições reais de recuperação.

### 10.3 Estratégia de recuperação

Um bom plano de backup envolve cópias isoladas/externas, controle de acesso, criptografia, política de retenção, testes periódicos de restauração e registro de versões e horários. Guardar backup só no mesmo Codespace não protege se o ambiente inteiro for perdido. Para recuperação *point-in-time*, precisamos de um backup consistente e dos *binlogs* correspondentes (posição ou GTID).

---

## 11. Projeto físico e administração integrada

No projeto físico, precisamos equilibrar consultas frequentes, integridade e recursos disponíveis: tipos corretos, PKs e FKs, `NOT NULL` e `CHECK`, *charset*/*collation*, índices alinhados às consultas, permissões por usuário, controle de concorrência e rotina de backup/recuperação.

### 11.1 Finalização de pedido

Um pedido só deve ir para concluído se tiver pelo menos um item. A FK sozinha não garante isso, e fazer só um `COUNT` na aplicação sem coordenação não impede que outra sessão apague itens durante a validação. Isso exige validação dentro de transação controlada e coordenação de concorrência.

---

## 12. Bancos distribuídos e modelos não convencionais

### 12.1 Particionamento e replicação

O laboratório simula distribuição usando `cid % 2` para definir a partição do cliente. Particionar divide os dados em partes; replicar mantém cópias de um subconjunto. Em replicação assíncrona, pode haver atraso na propagação, fazendo uma leitura logo após a escrita mostrar dado desatualizado. Como o roteiro usa arquivos locais, não é um ambiente distribuído real.

### 12.2 Banco orientado a objetos

Com o ZODB, testamos persistência de objetos Python (um cliente PJ e pedidos apontando para o mesmo objeto), confirmando na segunda execução que os objetos continuam salvos com identidade persistente e referências diretas. Usar classes Python, ORM ou JSON num banco relacional não o transforma num banco orientado a objetos.

### 12.3 Documentos JSON e grafos

No MySQL, também vimos suporte a colunas/documentos JSON e uso de CTE recursiva para navegar relações em formato de grafo.

### 12.4 Redis e chave-valor

O Redis guarda pares chave-valor e vai bem para acesso rápido por chave, contadores, sessões e dados temporários:

```bash
docker compose --profile modelos up -d redis
docker compose exec -T redis redis-cli SET produto:10:saldo 10
docker compose exec -T redis redis-cli GET produto:10:saldo
docker compose exec -T redis redis-cli DECRBY produto:10:saldo 2
```

O saldo no Redis não atualiza o estoque do MySQL automaticamente; manter os dois como fonte de verdade exige estratégia de consistência.

### 12.5 Comparação entre modelos

| Modelo | Estrutura | Característica principal |
| :--- | :--- | :--- |
| Relacional | Tabelas e relações | Integridade e consultas com `JOIN` |
| Orientado a objetos | Objetos e referências | Identidade persistente |
| Documental | Documentos | Flexibilidade de atributos |
| Chave-valor | Chave e valor | Acesso direto por chave |
| Grafo | Vértices e arestas | Consultas de relacionamentos |
| Distribuído | Dados em múltiplos nós | Particionamento e replicação |

Ser distribuído não é um modelo excludente: bancos relacionais, documentais ou chave-valor também podem ser distribuídos.

---

## 13. Registro dos experimentos e saída final no terminal

### 13.1 Situação dos experimentos

| Experimento | Situação |
| :--- | :--- |
| Preparação do Codespaces | Concluído |
| Inicialização do MySQL | Concluído |
| Inspeção inicial do banco | Concluído |
| Preparação do Python | Concluído |
| Arquivo CSV | Concluído |
| Versão e mecanismo do MySQL | Concluído |
| Teste de FK inexistente | Concluído |
| Teste de relacionamento 1:N | Concluído |
| Chave composta | Concluído |
| `CHECK` e especialização PF/PJ | Concluído |
| Normalização | Concluído |
| Consultas SQL complementares | Concluído |
| Views, triggers e privilégios | Concluído |
| Concorrência | Concluído |
| Índices (`EXPLAIN ANALYZE`) | Concluído |
| Backup e restauração | Concluído |
| Modelos distribuídos e não convencionais | Concluído |

### 13.2 Saída consolidada no terminal ao final da atividade

```text
@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ bash scripts/mysql.sh < sql/01_inspecao.sql
tabela            total
CLIENTE           5
PEDIDO            5
PRODUTO           5
ITEM              9
CLIENTE_PF        4
CLIENTE_PJ        1
ENDERECO_ENTREGA  3

@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ python scripts/sql_python.py --cidade Catalao
(1, 'Ana', 'Catalao')
(3, 'Carla', 'Catalao')
(5, 'Eva', 'Catalao')

@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ bash scripts/backup.sh
[OK] Backup gerado: backups/loja_cerrado_20261202_204512.sql.gz
[OK] Referencia salva em: backups/ultimo.txt

@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ARQUIVO=$(cat backups/ultimo.txt) && bash scripts/restaurar.sh "$ARQUIVO"
[OK] Base restaurada: loja_cerrado_restore_20261202_204605
clientes  itens  soma_geral  total_concluidos
5         9      4220.00     2420.00

@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ docker compose exec -T redis redis-cli SET produto:10:saldo 10 && docker compose exec -T redis redis-cli DECRBY produto:10:saldo 2
OK
(integer) 8

@DanielLucioInacio ➜ /workspaces/nf3-loja-cerrado (main) $ git status -s
 M relatorio_nf3.md
?? evidencias/dependencias.txt
```