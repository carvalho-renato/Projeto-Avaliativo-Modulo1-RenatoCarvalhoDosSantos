# Transparência no Cartão Corporativo do Governo Federal (2025)

**Autor(a):** Renato Carvalho dos Santos · **Turma:** 09 · **Módulo 1:** Análise de Dados com Python

## 1. O problema

Este projeto organiza e analisa os dados do Cartão de Pagamento do Governo Federal (CPGF) para facilitar a leitura e o controle social sobre os gastos públicos executados nessa modalidade. Em vez de olhar planilhas brutas fragmentadas ou depender apenas de somatórios soltos, a análise ajuda gestores, analistas de controle e cidadãos a enxergarem onde se concentram os gastos, quais são os padrões temporais e de favorecidos e onde o nível de transparência ou rastreabilidade é mais restrito.

## 2. Tecnologias e técnicas

| Tecnologia | Para que usei |
|---|---|
| Python | Linguagem principal para orquestrar consultas ao banco, manipular DataFrames, calcular métricas e gerar gráficos no notebook |
| pandas | Tratamento tabular, formatação e inspeção dos resultados retornados das consultas SQL |
| gdown | Download automatizado dos arquivos brutos de dados hospedados no Google Drive |
| MySQL | Armazenamento relacional das camadas Raw, Silver e Gold, criação de `VIEW`s e execução das agregações |
| SQL | Extração, filtros, `JOIN`s, expressões `CASE`, funções de data e agregações analíticas (`GROUP BY`, `HAVING`, `SUM`, `AVG`, `COUNT`) |
| matplotlib | Construção e exportação dos gráficos (barras verticais e horizontais, subplots, pizza e barras empilhadas) na pasta `graficos/` |
| seaborn | Apoio estético e padronização visual dos gráficos gerados durante a análise |
| Git | Versionamento do código, notebooks, documentação e gráficos no repositório do projeto |

## 3. Arquitetura do pipeline

O pipeline segue uma arquitetura em camadas (Raw → Silver → Gold) para transformar dados brutos em tabelas analíticas confiáveis e prontas para consulta:

```
Google Drive ──(gdown)──► Raw ──(limpeza, tipagem, normalização)──► Silver ──(agregação)──► Gold ──► Gráficos / Insights
                           │                                                                 
                       log_carga (auditoria da ingestão)
```

| Camada | Objetos | O que acontece |
|---|---|---|
| **Raw** | `raw_cpgf`, `log_carga` | Os arquivos de origem do CPGF são baixados via `gdown` e carregados sem alteração em `raw_cpgf`, preservando o registro original. A tabela `log_carga` registra cada ingestão, garantindo rastreabilidade do processo. |
| **Silver** | `silver_orgao`, `silver_unidade_gestora`, `silver_favorecido`, `silver_transacao`, `vw_transacao_completa` | Os dados são limpos, tipados e normalizados em entidades relacionais, separando estrutura organizacional, recebedores e transações. A `VIEW` `vw_transacao_completa` expõe a visão consolidada (transação + unidade gestora + órgão + favorecido). |
| **Gold** | `gold_gasto_orgao_mes`, `vw_gold_gasto_orgao_mes` | Agregações orientadas a consumo e relatório. A tabela `gold_gasto_orgao_mes` é uma foto materializada do resumo mensal por órgão superior (precisa ser recarregada para refletir novos dados); a `VIEW` `vw_gold_gasto_orgao_mes` é uma consulta salva que sempre reflete o estado atual da Silver. |

## 4. Diagrama Entidade-Relacionamento (DER)

![DER da camada Silver](docs/Diagrama_ER.png)

O modelo analítico da camada Silver estrutura-se em quatro tabelas principais; `raw_cpgf` e `log_carga` são tabelas auxiliares de carga.

- **Tabelas e chaves (PK e FK):**
  - `silver_orgao`: identifica os órgãos (`cod_orgao` como chave primária — PK), agrupando unidades administrativas.
  - `silver_unidade_gestora`: representa as unidades gestoras (`cod_ug` como PK) e referencia o órgão ao qual pertence por meio de `cod_orgao` (chave estrangeira — FK).
  - `silver_favorecido`: armazena os favorecidos (`cod_favorecido` como PK) associados às transações.
  - `silver_transacao`: tabela fato das operações (`id_transacao` como PK), ligando-se às dimensões via `cod_ug` (FK) e `cod_favorecido` (FK), além de registrar `tipo_transacao`, `data_extrato`, `data_transacao`, `valor` e `sigilosa`.
  - `raw_cpgf` e `log_carga`: ingestão bruta e controle/auditoria de carga, sem vínculo relacional direto com as tabelas da Silver.
- **Relacionamentos 1:N e 0..1:N:**
  - `silver_orgao` → `silver_unidade_gestora` (**1:N**): um órgão possui várias unidades gestoras, enquanto cada unidade gestora pertence a um único órgão (`cod_orgao` como FK).
  - `silver_unidade_gestora` → `silver_transacao` (**1:N**): uma unidade gestora realiza várias transações, e cada transação está vinculada a uma unidade gestora (`cod_ug` como FK).
  - `silver_favorecido` → `silver_transacao` (**0..1:N**): um favorecido pode receber várias transações, mas uma transação pode não ter favorecido identificado (`cod_favorecido` nulo ou vazio em saques, compras sem identificação ou operações sigilosas).
- **Por que órgão × favorecido é N:N:** um mesmo órgão (por meio de suas unidades gestoras) contrata ou compra de diversos favorecidos ao longo do ano, e um mesmo favorecido pode atender a vários órgãos públicos diferentes. Como essa relação não é direta entre as duas entidades, ela se resolve por meio da tabela associativa/fato `silver_transacao` (em conjunto com `silver_unidade_gestora`).

## 5. Como executar

1. Crie e ative um ambiente virtual Python e instale as dependências do projeto (como `pandas`, `matplotlib`, `seaborn`, `gdown` e o conector MySQL):

```bash
python -m venv .venv

# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

2. Garanta que o servidor MySQL esteja ativo e que o banco e as credenciais de conexão estejam configurados conforme o ambiente do notebook.
3. Abra o notebook de análise no VS Code ou Jupyter e execute as células em sequência para baixar os dados, popular as camadas Raw, Silver e Gold, exportar os gráficos em `graficos/` e encerrar a conexão com o banco ao final.

## 6. Principais insights

## 6. Principais insights

### 1. Gastos concentrados em dias úteis, com pico na quarta-feira e tíquete maior no fim de semana

As compras concentram-se fortemente nos dias úteis, somando **102.934** operações (**95,5%** de **107.818** compras), com pico na **quarta-feira** (**21.991** compras e **R$ 12.692.735,55**), seguida pela **terça-feira** (**21.607** compras; **R$ 12.419.257,59**) e pela **quinta-feira** (**21.485** compras; **R$ 12.362.723,13**). Aos sábados (**3.457** compras) e domingos (**1.427** compras), o volume cai para **4.884** compras (**4,5%**), mas o tíquete médio atinge **R$ 609,70** no sábado e **R$ 600,09** na sexta-feira, contra **R$ 531,84** no domingo.

![Quantidade de compras por dia da semana](graficos/p11_dia_da_semana.png)

### 2. Despesas em moeda estrangeira combinam alto valor pontual e alta frequência de baixo tíquete

Entre os 10 órgãos com maior gasto em moeda estrangeira, a **Polícia Federal** lidera em valor com **R$ 1.573.207,90** em **768** transações (tíquete médio de **R$ 2.048,45**), seguida pelo **Comando da Aeronáutica** (**R$ 339.492,72** em **23** transações; tíquete médio de **R$ 14.760,55**) e pelo **Fundo do Exército** (**R$ 199.287,60** em **52** transações). Já a **Empresa Brasil de Comunicação** registra o maior número de transações (**856**), porém com apenas **R$ 148.851,86** devido ao tíquete médio de **R$ 173,89**.

![Gastos e transações em moeda estrangeira por órgão](graficos/p12_moeda_estrangeira.png)

### 3. Compras não sigilosas de alto valor podem não trazer favorecido identificado

Nas 10 maiores compras não sigilosas, todas aparecem sem favorecido identificado (`Nao identificado`), variando de **R$ 40.000,00** a **R$ 76.281,05**, com destaque para a **Polícia Federal** (4 das 10 maiores) e o **Fundo do Exército**. Ao todo, **68** compras não sigilosas de **R$ 10.000,00 ou mais** não possuem favorecido associado, somando **R$ 1.619.663,51**, além de existirem **2.130** ocorrências com **3 ou mais compras** na mesma unidade gestora e no mesmo dia.

### 4. Gasto sigiloso representa 41,4% do total e se concentra em poucos órgãos

Do total de **R$ 122.252.502,30** analisado, **R$ 50.600.997,00** (**41,4%** em **38.663** transações) correspondem a gastos sigilosos e **R$ 71.651.505,30** (**58,6%** em **122.136** transações) a gastos públicos. Apenas **Polícia Federal** (**R$ 26.310.655,31**) e **Presidência da República** (**R$ 22.437.619,03**) somam **R$ 48,75 milhões**, o equivalente a **96,3%** de todo o gasto sigiloso.



![Participação do gasto sigiloso vs. público e top 5 órgãos](graficos/p13_gasto_sigiloso.png)

### 5. Evolução mensal mantém proporção relevante de sigilo ao longo do ano

Pela data do extrato (`data_extrato`) em 2025, o percentual sigiloso oscila entre **33,2%** no mês 1 (**R$ 2.751.622,27**) e **48,3%** no mês 4 (**R$ 4.474.648,70**), atingindo também **47,9%** no mês 8 (**R$ 5.651.038,51**). Em volume financeiro, dezembro (mês 12) concentra o maior gasto sigiloso (**R$ 7.871.500,64**, ou **40,4%**), enquanto fevereiro (mês 2) tem o menor (**R$ 700.607,31**, ou **38,5%**).

![Evolução mensal do gasto público vs. sigiloso](graficos/p14_sigilo_mensal.png)

### 6. Em órgãos específicos, o sigilo chega a quase 100% do gasto

Entre os 8 órgãos com alguma transação sigilosa, o percentual ultrapassa a média geral do governo (**41,4%**) na **Presidência da República** (**99,4%**), no **Gabinete da Vice-Presidência da República** (**98,9%**), na **Polícia Federal** (**78,7%**) e na **Polícia Rodoviária Federal** (**49,5%**). Já **Receita Federal do Brasil** (**34,1%**), **Fundo Constitucional do Distrito Federal** (**29,0%**), **Comando da Aeronáutica** (**2,2%**) e **Comando do Exército** (**0,0%**, com **R$ 1.629,00** em **R$ 10.782.098,07**) apresentam proporções bem inferiores.

![Percentual de gasto sigiloso por órgão vs. média geral](graficos/p15_pct_sigiloso_orgao.png)
## 7. Transparência: o que dá e o que não dá para fiscalizar

A fiscalização cidadã direta por meio dessa base é bastante limitada porque mais da metade do valor total não permite identificar diretamente quem recebeu o recurso final: das **38.663** transações sigilosas, **0** possuem `data_transacao`, `cod_favorecido` ou `nome_portador` preenchidos, o valor de **R$ 1.000,00** se repete **27.961** vezes (**R$ 27.961.000,00**, ou **72,3%** das transações sigilosas e **55,3%** do valor sigiloso), e somando sigilosas (**R$ 50.600.997,00**; **41,4%**), saques não sigilosos (**R$ 9.343.732,17**; **7,6%**) e compras não sigilosas sem favorecido (**R$ 6.844.762,78**; **5,6%**), **54,6%** do montante geral (**R$ 66.789.491,95**) carecem de identificação direta do recebedor. Assim, o cidadão consegue acompanhar com clareza padrões gerais, sazonalidade, órgãos e transações públicas identificadas, mas esbarra em lacunas relevantes quando há sigilo, saque em espécie, ausência de favorecido ou intermediação de pagamentos.

## 8. Limitações e melhorias futuras

* **O que a base não permite saber:** os dados não informam a finalidade específica ou o objeto econômico da compra, não revelam o beneficiário final quando há sigilo, saque ou pagamento por intermediadora e não permitem atestar por si só irregularidade, desvio ou fracionamento sem auditoria documental complementar. Além disso, `data_transacao` pode vir nula ou referir-se a período anterior ao lançamento em `data_extrato`.
* **O que eu faria com mais tempo:** cruzaria os registros com bases complementares de contratos, empenhos e notas fiscais, implementaria validações automatizadas de qualidade de dados entre camadas (como testes de nulidade, consistência de datas e reconciliação de totais) e agendaria atualizações incrementais para a camada Gold.
