# AgroTech Solutions — Auditoria de Dados e Indicadores Gerenciais

## Sobre o Projeto

O projeto **AgroTech Solutions** foi desenvolvido como atividade prática de Banco de Dados, com o objetivo de realizar uma auditoria de dados, identificar inconsistências, aplicar correções e gerar indicadores gerenciais (KPIs) para auxiliar na tomada de decisões.

A atividade utiliza SQL para organizar, limpar, analisar e transformar dados de produtos agropecuários em informações relevantes para a gestão da empresa.

## Objetivos

- Criar e estruturar um banco de dados utilizando MySQL.
- Realizar a importação dos dados fornecidos.
- Identificar registros duplicados e informações inconsistentes.
- Corrigir erros de digitação e padronizar os dados.
- Tratar valores inválidos de preços, quantidades e datas.
- Desenvolver consultas para relatórios gerenciais.
- Criar indicadores de desempenho (KPIs).

## Tecnologias Utilizadas

- **MySQL:** criação, manipulação e consulta do banco de dados.
- **MySQL Workbench:** ambiente de execução e gerenciamento dos comandos SQL.
- **SQL:** linguagem utilizada para auditoria, tratamento e análise dos dados.
- **GitHub:** armazenamento e documentação do projeto.

## Estrutura do Banco de Dados

**Banco de dados:** `agropecuaria_db`

**Tabela principal:** `tb_vendas_agro`

| Campo | Tipo | Descrição |
|---|---|---|
| id | INT | Identificador do registro |
| produto | VARCHAR(100) | Nome do produto |
| categoria | VARCHAR(50) | Categoria do produto |
| fornecedor | VARCHAR(100) | Nome do fornecedor |
| estado | VARCHAR(50) | Estado de origem |
| quantidade | INT | Quantidade registrada |
| valor_unitario | DECIMAL(10,2) | Preço unitário |
| data_venda | DATE | Data da venda |
| estoque | BOOLEAN | Disponibilidade em estoque |

## Auditoria e Tratamento dos Dados

Durante a auditoria, foram identificados problemas que poderiam comprometer a confiabilidade das informações.

As seguintes correções foram realizadas:

1. **Registros duplicados:** identificação e exclusão de registros repetidos.
2. **Erros de digitação:** correção dos nomes dos produtos.
3. **Fornecedores:** padronização dos nomes cadastrados.
4. **Valores inválidos:** correção de preços negativos, zerados ou fora do padrão esperado.
5. **Quantidades inconsistentes:** tratamento de quantidades negativas ou iguais a zero.
6. **Estados:** padronização das siglas estaduais.
7. **Categorias:** correção de nomes e acentuação.
8. **Datas inválidas:** remoção de registros com datas posteriores ao período estabelecido.
9. **Dados de teste:** exclusão de registros fictícios ou sem informações confiáveis.
10. **Estoque:** atualização da disponibilidade de produtos conforme os critérios definidos na atividade.

## Relatórios Gerenciais

Foram desenvolvidas consultas SQL para apresentar informações importantes sobre a operação da AgroTech Solutions.

Os relatórios incluem:

- Total de produtos disponíveis em estoque.
- Quantidade de registros por fornecedor.
- Produtos com maiores valores unitários.
- Preço médio por categoria.
- Distribuição de produtos por estado.
- Produtos disponíveis nas categorias de grãos e sementes.
- Produtos com quantidade superior a 200 unidades.
- Valor potencial total dos produtos disponíveis.
- Categorias com produtos indisponíveis.
- Histórico de produtos registrados entre março e maio de 2025.

## Indicadores de Desempenho (KPIs)

Foram desenvolvidos 10 indicadores gerenciais:

| Nº | Indicador | Objetivo |
|---|---|---|
| 01 | Taxa de Disponibilidade | Medir o percentual de produtos disponíveis em estoque. |
| 02 | Valor Potencial Ativo | Calcular o valor potencial dos produtos disponíveis. |
| 03 | Participação por Fornecedor | Identificar a participação de cada fornecedor nos registros. |
| 04 | Preço Médio por Categoria | Analisar o preço médio dos produtos por categoria. |
| 05 | Taxa de Indisponibilidade | Identificar categorias com maior indisponibilidade. |
| 06 | Volume Total por Estado | Comparar a quantidade de produtos por estado. |
| 07 | Valor Potencial por Estado | Identificar o valor potencial dos estoques por região. |
| 08 | Amplitude de Preços | Comparar o menor e o maior preço registrado. |
| 09 | Participação por Estado | Analisar a distribuição percentual dos registros estaduais. |
| 10 | Valor Potencial Médio por Registro | Calcular o valor potencial médio dos registros disponíveis. |

## Estrutura do Projeto

```text
analise_de_dados_agrotech/
│
├── README.md
│
└── agropecuaria_db.sql
```

## Como Executar o Projeto

1. Faça o download ou clone este repositório.
2. Abra o MySQL Workbench.
3. Abra o arquivo `agropecuaria_db.sql`.
4. Execute o script completo.
5. Verifique a criação do banco `agropecuaria_db`.
6. Consulte os resultados das etapas de auditoria, relatórios e KPIs.

### Comando para clonar o repositório

```bash
git clone URL_DO_REPOSITORIO
```

## Resultados Esperados

Ao final da execução, o banco de dados estará estruturado e tratado conforme os critérios definidos na atividade.

As consultas desenvolvidas permitem:

- Melhorar a qualidade e a confiabilidade dos dados.
- Identificar inconsistências nos registros.
- Acompanhar a disponibilidade dos produtos.
- Analisar fornecedores e categorias.
- Comparar informações entre estados.
- Apoiar decisões gerenciais por meio de indicadores.

## Desenvolvimento Acadêmico

**Projeto:** Auditoria de Dados e Indicadores Gerenciais  
**Empresa fictícia:** AgroTech Solutions  
**Área:** Análise de Dados e Banco de Dados  
**Disciplina:** Banco de Dados I  
**Tecnologia principal:** MySQL

---

Desenvolvido como atividade prática de Análise de Dados e Banco de Dados.

**AgroTech Solutions — Transformando dados em decisões.**
