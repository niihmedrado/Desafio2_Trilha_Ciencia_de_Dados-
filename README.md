# Desafio 02 — Trilha Ciência de Dados: Censo Escolar das Escolas Públicas de São Luís-MA
Investigue uma pergunta com Python

> Análise desenvolvida com dados reais de escolas públicas de São Luís-MA, referentes ao ano de 2025. As informações foram reunidas a partir de fontes públicas relacionadas à educação, incluindo dados do Censo Escolar e indicadores educacionais.
## Equipe

- Nívea Prates Medrado

## Perguntas

1. Quantas escolas de São Luís oferecem mais de uma etapa de ensino?
2. Quais escolas apresentam os menores resultados de IDEB?
3. Existe diferença significativa no IDEB entre escolas municipais e estaduais? E entre escolas urbanas e rurais?
4. Existe associação entre o IDEB e o número de matrículas?

## Principais conclusões

- 153 das 323 escolas (47,4%) oferecem mais de uma etapa de ensino.
- As dez escolas com menores IDEBs apresentaram resultados entre 3,0 e 3,5.
- As escolas municipais apresentaram média de IDEB superior às estaduais, com diferença estatisticamente significativa.
- Não foi identificada diferença estatisticamente significativa entre escolas urbanas e rurais.
- Foi encontrada uma associação positiva fraca entre o número de matrículas e o IDEB.

## Arquivos

`Desafio2_Censo.ipynb`: notebook com a análise, tabelas e gráficos.

`dados/Censo.csv`: base de dados original.

`dados/Censo_Tratado.csv`: base de dados após limpeza e tratamento.

`requirements.txt`: bibliotecas necessárias para executar o notebook.

## Como rodar

Só para visualizar

Clique em `Desafio2_Censo.ipynb` aqui no GitHub. O notebook será exibido com as células de código, tabelas e gráficos.


## No seu computador

É necessário ter Python instalado.

1. Baixe o repositório pelo botão Code → Download ZIP ou utilize:

git clone https://github.com/niihmedrado/Desafio2_Trilha_Ciencia_de_Dados-.git

2. Abra o terminal na pasta do projeto.

3. Instale as bibliotecas:

pip install -r requirements.txt

4. Abra o Jupyter:

python -m jupyter lab

5. Abra Desafio2_Censo.ipynb e execute as células.


 O notebook deve permanecer na pasta principal do projeto, junto à pasta dados/, para que os caminhos dos arquivos sejam encontrados corretamente.
