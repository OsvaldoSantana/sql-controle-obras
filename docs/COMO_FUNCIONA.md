# Como funciona: dos registros de obra às consultas SQL

[← Voltar ao README](../README.md) · [Estrutura SQL](../00_schema.sql) · [Contribuir](../CONTRIBUTING.md)

Este guia descreve os arquivos existentes. A implementação é uma coleção de scripts SQL, sem aplicação web, API, importador ou conexão automática com sistemas de obra.

## 1. A lógica geral

O banco organiza registros de contratos, medições, atividades e produção. Uma consulta seleciona os registros relevantes, relaciona tabelas quando necessário e resume os dados em um resultado.

| Camada | Papel | Arquivo de referência |
| --- | --- | --- |
| Estrutura | Define quais informações podem ser armazenadas | [00_schema.sql](../00_schema.sql) |
| Entrada | Registros a cadastrar nas tabelas | 🟡 Base de exemplo ainda a definir |
| Consulta | Filtra, relaciona e agrega registros | Arquivos [01](../01_medicoes_por_periodo.sql), [02](../02_desvio_cronograma.sql) e [03](../03_produtividade_equipes.sql) |
| Interpretação | Confere período, unidade, regra e resultado | Este guia e os comentários de cada consulta |

O esquema não inclui uma tabela de obras. Qualquer separação por obra ou empresa precisa ser definida antes de uma adaptação operacional.

## 2. Modelo de dados

**Chave primária** é o identificador de uma linha. **Chave estrangeira** é uma referência à linha de outra tabela. Nos diagramas, os campos marcados como `PK` e `FK` representam essas duas funções.

### Contratos, medições e custos

```mermaid
erDiagram
    contratos o|--o{ medicoes : referencia
    contratos o|--o{ custos_reais : referencia
    servicos o|--o{ custos_reais : referencia
    contratos {
        integer id PK
        varchar nome_contrato
        numeric valor_contrato
    }
    medicoes {
        integer id PK
        integer contrato_id FK
        varchar periodo_referencia
        numeric valor_medido
    }
    custos_reais {
        integer id PK
        integer contrato_id FK
        integer servico_id FK
        numeric valor_lancado
    }
    servicos {
        integer id PK
        varchar descricao_servico
        varchar unidade_medida
    }
```

Em texto: um contrato pode ter várias medições e vários lançamentos de custos. Cada custo também pode referenciar um serviço. O esquema permite referências vazias nesses campos, por isso o vínculo com o registro pai é opcional no diagrama. Os campos mostrados são um recorte; a definição completa está no [SQL](../00_schema.sql).

### Equipes, produção e referências orçadas

```mermaid
erDiagram
    equipes o|--o{ apontamentos : referencia
    servicos o|--o{ apontamentos : referencia
    servicos o|--o{ orcamento_indices : referencia
    equipes {
        integer id PK
        varchar nome_equipe
        varchar frente_servico
    }
    apontamentos {
        integer id PK
        integer equipe_id FK
        integer servico_id FK
        integer funcionario_id
        date data_apontamento
        numeric quantidade_executada
    }
    servicos {
        integer id PK
        varchar descricao_servico
        varchar unidade_medida
    }
    orcamento_indices {
        integer id PK
        integer servico_id FK
        numeric indice_produtividade_orcado
        numeric custo_unitario_orcado
    }
```

Em texto: apontamentos registram quantidades e datas, podendo relacionar uma equipe e um serviço. `funcionario_id` é apenas um campo inteiro; não existe tabela de funcionários nem chave estrangeira para ele. `orcamento_indices` pode armazenar mais de uma linha por serviço, pois não há restrição de unicidade desse vínculo.

### Cronograma

A tabela `cronograma` reúne código e descrição da atividade, fase, datas previstas e reais, percentual concluído e estado. `predecessora_id` referencia outra atividade da própria tabela. As consultas atuais **não calculam caminho crítico nem usam essa relação de precedência**.

| Tabela | Unidade de registro pretendida pela estrutura | Utilização nas consultas atuais |
| --- | --- | --- |
| `contratos` | Um contrato | Medições e saldo contratual |
| `medicoes` | Um registro de medição | Totais mensais e acumulados |
| `cronograma` | Uma atividade | Desvios e alertas de prazo |
| `equipes` | Uma equipe | Identificação da equipe na produção |
| `servicos` | Um serviço e sua unidade | Identificação do serviço produzido |
| `apontamentos` | Um registro de produção | Quantidades, funcionários distintos e datas |
| `orcamento_indices` | Uma referência orçada de serviço | Comparação semanal de produtividade |
| `custos_reais` | Um lançamento de custo | Tabela criada, ainda não consultada pelos exemplos atuais |

## 3. Leitura das nove consultas

### Arquivo 01 — Medições

| Consulta | Operação | Resultado e limite principal |
| --- | --- | --- |
| 1. Medições do mês | Relaciona medições e contratos; filtra `2026-03`; soma valores e quantidades | Total por nome do contrato, fornecedor e período; unidades não são separadas |
| 2. Acumulado por contrato | Soma valores de todas as medições e divide pelo valor do contrato | Percentual financeiro medido e saldo; só inclui contratos com medição |
| 3. Contratos sem medição | Usa relação opcional com medições de `2026-03` e seleciona ausência de registro | Contratos ativos sem medição nesse período; a ausência não comprova atraso |

**Como ler o percentual:** valor acumulado medido ÷ valor do contrato × 100. O nome `percentual_executado` usado no SQL representa essa proporção financeira; o código não converte o resultado em avanço físico ponderado.

### Arquivo 02 — Cronograma

| Consulta | Operação | Resultado e limite principal |
| --- | --- | --- |
| 1. Desvio por atividade | Subtrai datas previstas de datas reais; usa `CURRENT_DATE` na ausência de data real | Desvio positivo indica data posterior à prevista; considera atividades em andamento e concluídas |
| 2. Aderência por fase | Conta atividades no prazo e divide pelo total da fase | Percentual por contagem de atividades, sem pesos de custo ou duração |
| 3. Alertas dos próximos sete dias | Filtra atividades em andamento, término entre hoje e sete dias e avanço menor que 80% | Sinalização por critérios fixos de avanço e dias restantes, sem cálculo de caminho crítico |

A criticidade da primeira consulta usa o **desvio de término**: maior que 15 dias → `CRITICO`; maior que 7 → `ATENCAO`; maior que zero → `LEVE`; demais casos → `NO PRAZO`. São regras existentes no exemplo, não limites universais de engenharia.

### Arquivo 03 — Produtividade

| Consulta | Operação | Resultado e limite principal |
| --- | --- | --- |
| 1. Produção diária | Soma quantidades por equipe, serviço e dia; conta funcionários distintos | Quantidade por pessoa identificada; não há duração em horas no esquema |
| 2. Comparação semanal | Agrupa a semana e calcula `AVG(quantidade_executada)`; compara com o índice orçado | Média por registro, embora o alias seja `media_producao_dia` |
| 3. Ranking no período | Filtra março/2026; soma quantidades por equipe e divide por dias distintos | Ranking de volume somado, sem separar serviço, unidade ou efetivo |

## 4. Limites e cuidados concretos

> [!WARNING]
> Os nomes das colunas de saída precisam ser interpretados junto das expressões SQL. Em particular, uma média de registros não é necessariamente uma média diária, e a soma de quantidades de unidades diferentes não produz um indicador comparável.

| Ponto identificado | Efeito possível | O que conferir antes de adaptar |
| --- | --- | --- |
| **Períodos fixos** em `01` e `03` | Consultar um mês diferente do desejado | Alterar conscientemente os literais `2026-03`, `2026-03-01` e `2026-03-31` |
| **Data atual** em `02` | A mesma base pode produzir resultado diferente em outro dia | Registrar a data de referência ao comparar resultados |
| **Datas reais vazias** em `02` | O cálculo usa hoje mesmo que o registro esteja incompleto | Conferir a qualidade e o significado dos campos de data |
| **Valor de contrato zero** em `01`, consulta 2 | Divisão por zero | Definir regra de negócio e conferir os valores antes de executar essa análise |
| **Agrupamentos por nomes** | Registros diferentes com os mesmos campos de agrupamento podem ser reunidos | Avaliar se a identificação deve incluir os IDs |
| **Média semanal por registro** em `03`, consulta 2 | Vários apontamentos no mesmo dia mudam a média | Definir se a medida esperada é por registro, dia, pessoa ou hora |
| **Índices repetidos por serviço** | O `JOIN` pode repetir apontamentos ou produzir mais de um resultado de comparação | Definir qual índice deve valer para cada serviço e período |
| **Quantidades sem unidade separada** em `01`, consulta 1, e `03`, consulta 3 | Somar m², m³ ou outros serviços gera total sem interpretação única | Comparar apenas grandezas compatíveis |
| **Funcionário não informado** em `03`, consulta 1 | `COUNT(DISTINCT funcionario_id)` ignora valores vazios | Conferir o preenchimento e a regra de contagem do efetivo |

### Exemplo didático: média por registro e média por dia

Este exemplo é apenas uma explicação; não é uma base de teste fornecida pelo projeto.

| Dia | Apontamentos de quantidade |
| --- | --- |
| Dia 1 | 5 e 5 |
| Dia 2 | 20 |

A expressão atual `AVG(quantidade_executada)` resulta em **10 por registro**: `(5 + 5 + 20) ÷ 3`. Se a intenção fosse calcular a média dos totais diários, o resultado seria **15 por dia**: `(10 + 20) ÷ 2`. A escolha depende da definição do indicador.

## 5. Decisões observáveis e definições pendentes

| Aspecto | O que está materializado | O que não se pode concluir |
| --- | --- | --- |
| Banco | Sintaxe PostgreSQL nos arquivos | Versão mínima suportada |
| Organização | Esquema separado de consultas por tema | Existência de migrações ou mecanismo de carga |
| Regras | Períodos, limites e agregações explícitos no SQL | Aprovação dessas regras para qualquer obra |
| Dados | Tabelas com tipos, chaves e algumas restrições | Base fictícia canônica ou dados operacionais validados |
| Evolução | Intenção original de consultas de custos e KPIs | Prazo, prioridade ou implementação dos arquivos `04` e `05` |

Este registro descreve decisões observadas na implementação. Não atribui justificativas históricas que não estejam documentadas.

## 6. Glossário

| Termo | Explicação |
| --- | --- |
| **Schema/esquema** | Estrutura das tabelas e dos seus campos; aqui é definida por `00_schema.sql`. |
| **JOIN** | Combinação de registros de tabelas por uma condição, como o identificador do contrato. |
| **INNER JOIN** | Mantém apenas registros com correspondência na relação. |
| **LEFT JOIN** | Mantém os registros da tabela à esquerda mesmo sem correspondência. |
| **GROUP BY** | Define quais características formam cada grupo de resultado. |
| **SUM / AVG** | Soma / média dos valores dos registros de um grupo. |
| **NULL** | Valor não informado; não equivale necessariamente a zero. |
| **NULLIF** | Retorna valor vazio quando os dois argumentos são iguais; usado em algumas divisões do arquivo `03`. |
| **Granularidade** | O que uma linha representa: registro de produção, serviço, pessoa, dia ou outra combinação. |
| **Medição financeira** | Valor reconhecido em medições, conforme os registros de entrada; não é automaticamente pagamento ou avanço físico. |

Para executar os arquivos, volte ao [início guiado](../README.md#3-comece-por-aqui). Para propor uma correção, siga o [guia de contribuição](../CONTRIBUTING.md).
