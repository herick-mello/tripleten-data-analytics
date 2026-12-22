# Megaline | Análise estatística de receita

**Projeto acadêmico • TripleTen Brasil — Sprint 4**

## Problema de negócio e método

Estudo acadêmico com dados de 500 clientes de telecomunicações, cinco tabelas e cálculo de consumo e receita mensal considerando franquias e excedentes. Compara Surf e Ultimate e receitas de NY-NJ versus outras regiões.

## Resultados e limites

Receita mensal média por registro analisado: US$ 60,71 (Surf) e US$ 72,31 (Ultimate). O teste t de Welch retornou p = 3,17e-15 para planos e p = 0,03353 para regiões; ambos abaixo de 0,05, portanto ambas as hipóteses nulas são rejeitadas segundo o procedimento empregado. Ultimate apresentou maior receita média e menor dispersão, não necessariamente maior lucro (custos não analisados). Como há meses repetidos por cliente, a independência das observações pode ser limitada; uma análise futura pode agregar por cliente ou usar métodos para dados agrupados.

## Ferramentas

Python, Pandas, NumPy, Matplotlib, Seaborn e SciPy.

## Como explorar

Abra [analise.ipynb](analise.ipynb) no GitHub ou no Jupyter. Obtenha a base de uma fonte autorizada e coloque em data/: megaline_calls.csv, megaline_internet.csv, megaline_messages.csv, megaline_plans.csv, megaline_users.csv. Os CSVs do curso não são redistribuídos. Instale as dependências do arquivo requirements.txt na raiz e execute as células em ordem.

Versão de portfólio: código revisado, resultados agregados, sem comentários privados dos revisores; os originais aprovados foram preservados.

## Verificação técnica da cópia

Cálculos reexecutados com os cinco CSVs oficiais, reproduzindo médias e valores-p. Gráficos tiveram a sintaxe validada, mas não foram renderizados neste teste local devido à restrição do ambiente Windows.
