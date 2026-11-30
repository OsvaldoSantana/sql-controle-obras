# SQL para Controle de Obras

![Estado: experimental](https://img.shields.io/badge/Estado-Experimental-8250df?style=flat-square)
![Linguagem: SQL](https://img.shields.io/badge/Linguagem-SQL-57606a?style=flat-square)
![Banco: PostgreSQL](https://img.shields.io/badge/Banco-PostgreSQL-57606a?style=flat-square)

**Exemplos de consultas para transformar registros de obra em informações de medição, prazo e produtividade.** O repositório reúne um esquema de banco de dados e três arquivos de consultas PostgreSQL comentadas.

[Começar](#3-comece-por-aqui) · [Como funciona](docs/COMO_FUNCIONA.md) · [Planejamento](#6-visão-e-planejamento) · [Contribuir](CONTRIBUTING.md)

## 1. Propósito e público

Na construção civil, os dados de execução muitas vezes ficam em planilhas desconectadas. A proposta é estudar como SQL pode relacionar esses registros e apoiar o controle físico-financeiro de obras.

O material é voltado a profissionais de planejamento e estudantes de SQL. **SQL** é a linguagem usada para consultar dados; **PostgreSQL** é o banco de dados para o qual os exemplos foram escritos. Não é necessário conhecer a estrutura antecipadamente: o [guia de funcionamento](docs/COMO_FUNCIONA.md) explica as tabelas e os cálculos.

## 2. Estado e alcance

| Item | Situação | Evidência |
| --- | --- | --- |
| Estrutura do banco | 🟢 Implementada em SQL | Oito tabelas em [00_schema.sql](00_schema.sql) |
| Consultas de medições, prazo e produtividade | 🟢 Exemplos presentes | Arquivos `01`, `02` e `03`, com três consultas em cada |
| Dados simulados para carregar | 🟡 A definir | Não há arquivo com registros de exemplo |
| Testes e validação operacional | 🟡 A definir | Não há suíte de testes nem resultado de referência versionado |
| Uso em operação real | 🟣 Experimental | Os critérios precisam ser conferidos para cada contexto |

**Legenda comum:** 🟢 implementado ou evidenciado · 🔵 em andamento documentado · 🟡 pendente ou a definir · 🟣 experimental · 🔴 bloqueio ou cuidado concreto. “Implementado” identifica um arquivo existente; não certifica sua adequação operacional.

> [!IMPORTANT]
> Use um banco de estudo separado. O script de estrutura cria tabelas e deve ser executado uma vez em um banco vazio. As consultas têm períodos e critérios de exemplo; não há dados carregados nem resultados operacionais validados.

## 3. Comece por aqui

### Pré-requisitos

- Uma instalação PostgreSQL com servidor em execução.
- Acesso a um usuário que possa criar um banco e suas tabelas.
- O cliente `psql` e o utilitário `createdb`, ou um cliente gráfico como DBeaver.
- Git, se escolher clonar o repositório pela linha de comando.

A versão mínima do PostgreSQL ainda não foi fixada. Os exemplos usam recursos específicos desse banco, como `SERIAL`, `DATE_TRUNC` e conversão `::NUMERIC`.

### Passo 1 — Obtenha os arquivos

```bash
git clone https://github.com/OsvaldoSantana/sql-controle-obras.git
cd sql-controle-obras
```

Também é possível baixar o ZIP pelo botão **Code** do GitHub e abrir a pasta extraída.

### Passo 2 — Crie um banco de estudo e suas tabelas

Com a conexão e a autenticação locais do PostgreSQL já configuradas:

```bash
createdb controle_obras_estudo
psql --dbname=controle_obras_estudo --set=ON_ERROR_STOP=1 --file=00_schema.sql
```

Os utilitários usarão os parâmetros de conexão do seu ambiente. Se você usa um servidor remoto ou outro usuário, configure a conexão conforme esse ambiente. Não salve senhas no repositório.

No DBeaver, o caminho equivalente é criar ou selecionar um **banco vazio de estudo**, abrir `00_schema.sql` e executar o script nessa conexão.

**Resultado esperado nesta etapa:** oito tabelas criadas, ainda sem registros. Rodar o esquema novamente no mesmo banco causará erro de tabela existente; ele não é um sistema de migrações.

### Passo 3 — Leia e execute as consultas

```bash
psql --dbname=controle_obras_estudo --set=ON_ERROR_STOP=1 --file=01_medicoes_por_periodo.sql
psql --dbname=controle_obras_estudo --set=ON_ERROR_STOP=1 --file=02_desvio_cronograma.sql
psql --dbname=controle_obras_estudo --set=ON_ERROR_STOP=1 --file=03_produtividade_equipes.sql
```

Sem dados, os resultados serão vazios. O repositório ainda não fornece uma base para popular as tabelas. Para estudar resultados, você precisará cadastrar uma amostra fictícia coerente com o [modelo](docs/COMO_FUNCIONA.md#2-modelo-de-dados).

Cada arquivo contém três consultas independentes. Em um editor SQL, você pode selecionar uma delas por vez para entender seu resultado antes de avançar.

## 4. Mapa do repositório

| Arquivo ou pasta | O que você encontra | Quando consultar |
| --- | --- | --- |
| [00_schema.sql](00_schema.sql) | Criação das oito tabelas e suas referências | Antes de executar consultas |
| [01_medicoes_por_periodo.sql](01_medicoes_por_periodo.sql) | Medições do mês, acumulado e contratos sem medição | Para estudar controle por contrato |
| [02_desvio_cronograma.sql](02_desvio_cronograma.sql) | Desvios, aderência por fase e alertas de prazo | Para estudar datas previstas e realizadas |
| [03_produtividade_equipes.sql](03_produtividade_equipes.sql) | Produção diária, comparação semanal e ranking | Para estudar apontamentos de equipes |
| [docs/COMO_FUNCIONA.md](docs/COMO_FUNCIONA.md) | Modelo visual, regras, limites e glossário | Para interpretar os resultados |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Como propor correções com evidências | Antes de abrir uma alteração |
| [.github/ISSUE_TEMPLATE](.github/ISSUE_TEMPLATE) | Formulários para problema ou proposta de estudo | Ao abrir uma issue |
| [.github/pull_request_template.md](.github/pull_request_template.md) | Roteiro de descrição de uma alteração | Ao abrir uma pull request |

## 5. Como funciona na prática

O esquema separa contratos e medições, atividades de cronograma, equipes, serviços, apontamentos e referências de orçamento. As consultas relacionam essas tabelas e resumem os registros por período, fase ou equipe.

| Pergunta de obra | Consulta disponível | Atenção na interpretação |
| --- | --- | --- |
| Quanto foi medido por contrato no mês? | Arquivo `01`, consulta 1 | O período literal é `2026-03`; quantidades podem ter unidades diferentes. |
| Quais atividades têm desvio de prazo? | Arquivo `02`, consulta 1 | Usa a data atual quando a data real está vazia e considera atividades em andamento ou concluídas. |
| Qual foi a produção por pessoa? | Arquivo `03`, consulta 1 | Divide quantidade pela contagem de funcionários distintos, não por horas trabalhadas. |
| Como as equipes se comparam? | Arquivo `03`, consultas 2 e 3 | Há limitações de média por registro e mistura de serviços/unidades. |

> [!WARNING]
> Antes de usar um resultado para decidir em uma obra, confira período, unidade e granularidade dos dados. A média semanal usa a média dos registros; o ranking soma quantidades sem separar unidades; e o percentual medido exige contrato com valor diferente de zero. Os limites estão detalhados no [guia](docs/COMO_FUNCIONA.md#4-limites-e-cuidados-concretos).

## 6. Visão e planejamento

A visão original é reunir exemplos de controle físico-financeiro compreensíveis para quem conhece a operação de uma obra e está aprendendo SQL.

| Frente | Estado | Evidência ou definição pendente |
| --- | --- | --- |
| Estrutura, medições, cronograma e produtividade | 🟢 Exemplos presentes | Arquivos `00` a `03` |
| Comparação do custo unitário orçado e real | 🟡 A definir | `04_custo_unitario_real.sql` foi citado na proposta original, mas não existe |
| Indicadores físico-financeiros | 🟡 A definir | `05_indicadores_kpi.sql` foi citado na proposta original, mas não existe |
| Base fictícia reproduzível e resultados esperados | 🟡 A definir | Modelo de exemplo e critérios de conferência ainda ausentes |
| Revisão dos cálculos para uso operacional | 🟡 A definir | Depende das regras de negócio e da granularidade dos dados |

Não há prazo ou ordem de implementação aprovados para os itens pendentes. A existência dos exemplos não estabelece que o projeto está concluído, ativo ou em pausa.

## 7. Contribuição, licença e autoria

Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para relatar uma inconsistência, propor um novo estudo ou revisar uma consulta. Use dados fictícios e descreva o resultado esperado.

**Licença: a definir.** Não há arquivo `LICENSE` neste repositório.

Osvaldo Santana — Engenheiro Civil com experiência em planejamento e controle de obras, estudando SQL para conectar dados de operação com indicadores de desempenho. [LinkedIn](https://linkedin.com/in/osvaldo-santana-334792267).
