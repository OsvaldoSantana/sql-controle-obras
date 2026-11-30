# Como contribuir

[← Voltar ao README](README.md) · [Entender as consultas](docs/COMO_FUNCIONA.md)

O projeto reúne exemplos experimentais de SQL aplicado a obras. Contribuições devem tornar os estudos mais compreensíveis ou corrigir um comportamento demonstrável, preservando a distinção entre o que já existe e o que ainda está a definir.

## 1. Escolha o tipo de contribuição

| Tipo | Informações úteis |
| --- | --- |
| Correção de documentação | Arquivo, trecho, motivo da divergência e correção proposta |
| Problema em uma consulta | Arquivo e número da consulta, versão PostgreSQL, amostra fictícia e resultados obtido/esperado |
| Novo estudo | Pergunta de obra, dados necessários, unidade do resultado e relação com o escopo existente |

Use os [formulários de issue](https://github.com/OsvaldoSantana/sql-controle-obras/issues/new/choose) para organizar o relato. Uma issue registra uma discussão ou necessidade; uma pull request propõe alterações nos arquivos.

## 2. Prepare uma alteração

1. Leia o [README](README.md) e o [guia de funcionamento](docs/COMO_FUNCIONA.md).
2. Trabalhe em uma branch própria ou em um fork, conforme seu acesso ao repositório.
3. Faça uma alteração com objetivo claro e preserve os comentários contextuais das consultas.
4. Atualize a documentação se o comportamento, os dados necessários ou o resultado mudarem.
5. Abra uma pull request explicando problema, mudança e forma de conferência.

Não há suíte automatizada de testes no repositório. Para uma mudança de cálculo, forneça um caso pequeno com **dados fictícios**, resultado esperado e resultado obtido no PostgreSQL. Para uma mudança apenas de texto, confira os links, nomes de arquivos e coerência com o SQL; não é necessário executar testes que não avaliem essa alteração.

## 3. Critérios de revisão

- **Rastreabilidade:** a descrição aponta o arquivo e a consulta afetados.
- **Reprodução:** uma mudança de cálculo explica os dados e o resultado esperado.
- **Unidades:** quantidades, valores, pessoas e horas são identificados corretamente.
- **Datas:** o período e a data de referência são explícitos.
- **Clareza:** documentação em português, com termos explicados no primeiro uso.
- **Fidelidade:** funcionalidades propostas aparecem como pendentes até existirem.

Ao discutir, concentre-se no comportamento e nas evidências, trate as pessoas com respeito e explique abreviações. Não anexe credenciais, dados pessoais ou bases de clientes; crie exemplos fictícios suficientes para reproduzir o caso.

## 4. Convenção visual

🟢 implementado ou evidenciado · 🔵 em andamento documentado · 🟡 pendente ou a definir · 🟣 experimental · 🔴 bloqueio ou cuidado concreto.

Acompanhe sempre o símbolo de uma descrição textual. Use links relativos para arquivos internos e evite um badge de sucesso se não houver verificação que o sustente.

## 5. Decisões ainda abertas

A licença, a base fictícia de referência, a versão mínima do PostgreSQL e as prioridades dos próximos estudos estão a definir. Uma contribuição não deve apresentar essas decisões como tomadas sem registro no projeto.
