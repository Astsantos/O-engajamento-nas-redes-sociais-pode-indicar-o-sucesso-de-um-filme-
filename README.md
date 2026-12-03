# O engajamento nas redes sociais pode indicar o sucesso de um filme?

Projeto de análise de dados em Python, desenvolvido no Centro Universitário Jorge Amado (UNIJORGE) para as disciplinas **Análises de Negócios com Uso de Big Data** (AV3, curso de Ciências da Computação) e **Sistemas Especialistas** (AV3).

- **Notebook (Google Colab):** https://colab.research.google.com/drive/1I_TqSE-komfZLF2fPdnMaT--ynqaXMA0?usp=sharing
- **Painel interativo (Streamlit):** https://projeto-redes-sociais-eel8yexmtjjn83vluunxaz.streamlit.app/
- **Vídeo de apresentação:** https://youtu.be/yOnYezWFz-s
- **GitHub:** https://github.com/Astsantos/O-engajamento-nas-redes-sociais-pode-indicar-o-sucesso-de-um-filme-/tree/main

## 1. Objetivo

Verificar se o engajamento nas redes sociais acompanha o sucesso de um filme.

- **Engajamento:** curtidas no Facebook (do filme, do elenco e do diretor), favorabilidade dos comentários dos trailers no YouTube e porcentagem de resenhas positivas.
- **Sucesso:** bilheteria (`gross`) e nota no IMDb (`imdb_score`).

Hipóteses testadas (correlação de Spearman, nível de significância de 0,05):

| Código | Hipótese |
|---|---|
| H1 | Filmes com mais curtidas na página do Facebook têm maior bilheteria |
| H2 | Filmes com elenco mais curtido têm maior bilheteria |
| H3 | Filmes com diretor mais curtido têm maior bilheteria |
| H4 | Trailers com comentários mais positivos têm maior nota no IMDb |
| H5 | Trailers com comentários mais positivos têm maior bilheteria |
| H6 | (Validação) Filmes com mais resenhas positivas têm maior nota no IMDb |

Também são feitos o teste de Kruskal-Wallis (bilheteria por faixa de curtidas: baixo, médio e alto) e a correlação parcial de Spearman controlando o orçamento.

## 2. Integrantes

- Amanda da Silva Santos
- Larissa Malaquias de Carvalho
- Raquel da Silva Pinto Santana

## 3. Fonte dos dados

Três bases públicas do Kaggle, baixadas automaticamente pelo código com a biblioteca `kagglehub`. Nenhum registro foi duplicado artificialmente.

| Base | Identificação (Kaggle) | Link da base | Registros e variáveis |
|---|---|---|---|
| IMDb 5000 Movie Dataset | `carolzhangdc/imdb-5000-movie-dataset` | https://www.kaggle.com/datasets/carolzhangdc/imdb-5000-movie-dataset | 5.043 registros, 28 colunas |
| Movies YouTube Trailers & Sentiment | `dineshvasired/movies-youtube-trailers-and-sentimentdinesh-dinesh` | https://www.kaggle.com/datasets/dineshvasired/movies-youtube-trailers-and-sentimentdinesh-dinesh | 1.105 registros, 18 colunas |
| IMDb Dataset of 50K Movie Reviews | `lakshmi25npathi/imdb-dataset-of-50k-movie-reviews` | https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews | 50.000 registros, 2 colunas (texto e sentimento) |

- **Data de acesso:** 17/09/2026
- **Versão utilizada:** a mais recente de cada dataset
- **Tamanho aproximado dos arquivos:** ~68 MB no total (~1,5 MB do IMDb 5000, ~400 KB do YouTube e ~66 MB do IMDb 50K Reviews).
- **Volume de dados:** Ao todo, após a limpeza, temos 54.701 dados com 4.059 do IMDb 5000 Movie Dataset, 642 filmes únicos após integração do IMDb 5000 Movie Dataset com o Movies YouTube Trailers & Sentiment e 50.000 do IMDb Dataset of 50K Movie Reviews processada por completo na limpeza e na busca de menções para gerar `rev_mencoes` e `rev_pct_positivo`.
- Todos os registros das três bases passam pela limpeza e pela integração. As análises estatísticas usam a base final cruzada (IMDb + YouTube), com 642 filmes, e as de resenhas usam os filmes citados em pelo menos 3 resenhas.

## 4. Organização dos arquivos

```
Projeto-redes-sociais/
├── Erros.pdf                        Erros que Igor colocou no código
├── O engajamento nas redes sociais pode indicar o sucesso de um filme?  Apresentação em PDF
├── Projeto_Redes_Sociais_AV3.ipynb  Notebook do Google Colab (versão executada)
├── ProjetofinalAV3                  Arquivo Streamlit que Igor pediu
├── README.md                        Este arquivo
├── Relatorio_AV3_Big_Data            Relatório
├── Relatorio_AV3_Sistemas Especialistas  Relatório de Igor
├── Resultados_AV3_Redes_Sociais.ipynb  Exibe todas as tabelas, gráficos e saídas dos testes
├── projeto_redes_sociais_av3.py     Código completo da análise (exportado do notebook)
├── requirements.txt                 Para o Streamlit rodar

```

## 5. Como obter os dados e executar

O projeto foi desenvolvido e executado no **Google Colab**.

### Ambiente

- Plataforma: Google Colab
- Bibliotecas: pandas, numpy, matplotlib, seaborn, scipy e kagglehub (análise) e streamlit (painel). Versões em `requirements.txt`.

### Passo a passo no Colab

1. Abra o notebook pelo link do Colab no início deste README e use **Arquivo > Salvar uma cópia no Drive**.
2. Crie um token de API no Kaggle (conta no Kaggle > Settings > API > Create New Token).
3. No Colab, abra **Secrets** (ícone de chave, à esquerda), crie um segredo chamado `KAGGLE_API_TOKEN` com o valor do token e ative **Notebook access**.
4. Se aparecer erro de módulo ausente, rode `!pip install kagglehub` em uma célula nova. Se o download falhar, abra a página de cada dataset (links na seção 3) e aceite os termos de uso.
5. Execute o notebook com **Ambiente de execução > Executar tudo**. As seções dependem das variáveis criadas nas anteriores, então devem rodar na ordem da tabela abaixo.
6. Os arquivos gerados (CSVs) ficam no armazenamento temporário do Colab e somem quando a sessão termina. Baixe os arquivos pelo painel de arquivos (pasta à esquerda) para guardá-los.

### Ordem de execução do código

| Ordem | Seção do notebook | O que faz |
|---|---|---|
| 1 | 0. Configuração e funções de apoio | Importa as bibliotecas e define as funções |
| 2 | Carregamento do IMDb | Baixa `movie_metadata.csv` e descreve a base |
| 3 | 2. Limpeza dos dados | Duplicados, ausentes, zeros, orçamento; gera `filmes_limpo.csv` |
| 4 | Exploração inicial | Estatísticas descritivas, histogramas e correlações |
| 5 | Base do YouTube | Baixa, limpa e padroniza |
| 6 | 5. Integração IMDb + YouTube | Cruza por título e ano; gera `filmes_final.csv` (642 filmes) |
| 7 | Base de resenhas | Baixa, limpa e liga as resenhas aos filmes; gera `filmes_final_reviews.csv` |
| 8 | 7. Hipóteses e plano de análise | Define H1 a H6 e o critério de decisão |
| 9 | 8. Visualizações | Gráficos 1, 2 e 3 |
| 10 | 9. Teste das hipóteses | Spearman, Kruskal-Wallis e correlação parcial; gera `resultados_hipoteses.csv` |
| 11 | 10. Conclusões e limitações | Conclusão de cada hipótese a partir dos resultados |

## 6. Resultados principais

Correlação de Spearman na base final (642 filmes). O n varia porque cada teste usa só os filmes que têm os dois valores.

| Hip. | Relação testada | rho | n | p-valor | Conclusão |
|---|---|---|---|---|---|
| H1 | Curtidas do filme → bilheteria | 0,36 | 329 | 1,34e-11 | Apoiada (moderada) |
| H2 | Curtidas do elenco → bilheteria | 0,27 | 642 | 8,29e-12 | Apoiada (fraca) |
| H3 | Curtidas do diretor → bilheteria | 0,19 | 534 | 1,68e-05 | Apoiada (fraca) |
| H4 | Favorabilidade → nota IMDb | 0,27 | 642 | 3,41e-12 | Apoiada (fraca) |
| H5 | Favorabilidade → bilheteria | 0,15 | 642 | 0,000191 | Apoiada (fraca) |
| H6 | % resenhas positivas → nota IMDb | — | 2 | — | Sem dados suficientes |

Medianas de bilheteria por faixa de curtidas: 22.494.487 (baixo), 35.287.108 (médio) e 76.601.390 (alto).

### Notebook consolidado de resultados (`Resultados_AV3_Redes_Sociais.ipynb`)

| Saída no notebook de resultados | Tipo | O que apresenta | Relação com o código principal |
|---|---|---|---|
| **Resultado 1** | Tabela | Dicionário das 28 colunas originais do IMDb 5000 (tipos e % de ausentes) | Seção 1 — `descrever_base()` |
| **Resultado 2** | Saída + Tabelas | Verificação pós-limpeza (5.043 → 4.059 filmes), maiores orçamentos (filtro EUA), estatísticas descritivas e amostra | Seções 2 e 3 — `limpar_dados()` |
| **Resultado 3** | Gráficos | Histogramas de distribuição e matriz de correlação (Spearman) na base IMDb limpa | Seção 3 — Exploração inicial |
| **Resultado 4** | Saída + Tabelas | Dicionário do YouTube, resumo da integração (642 filmes únicos), estatísticas descritivas e amostra | Seções 4 e 5 — `limpar_youtube()` e `juntar_imdb_youtube()` |
| **Resultado 5** | Gráficos | Histogramas e matriz de correlação (Spearman) da base integrada IMDb + YouTube | Seção 5 — Integração IMDb + YouTube |
| **Resultado 6** | Saída + Tabelas + Gráficos | Volume de resenhas (50K), tamanho por sentimento, top 10 filmes citados e gráficos de sentimento/palavras | Seção 6 — `limpar_reviews()` e `contar_mencoes()` |
| **Resultado 7** | Gráficos | Dispersão curtidas × bilheteria (log10), sentimento YouTube × nota/bilheteria e boxplot por faixas de engajamento | Seção 8 — `grafico_dispersao()`, `grafico_sentimento()` e `grafico_faixas()` |
| **Resultado 8** | Tabela + Gráfico | Testes de Spearman para H1 a H6 (`n`, `rho`, `p-valor`, força e veredito) e gráfico de barras | Seção 9 — `testar_hipoteses()` e `grafico_resultados()` |
| **Resultado 9** | Tabela + Saída | Medianas de bilheteria por faixa, teste de Kruskal-Wallis e correlação parcial controlando o orçamento | Seção 9 — `teste_faixas()` e `correlacao_parcial_spearman()` |
| **Resultado 10** | Saída | Veredito consolidado das hipóteses e resposta automática à pergunta principal | Seção 10 — `escrever_conclusao()` |

**Resposta à pergunta de pesquisa:** o engajamento nas redes sociais é um indicador parcial do sucesso de um filme, principalmente de bilheteria, mas não o determina sozinho. Correlação não significa causalidade.

## 7. Limitações

- A base final só inclui filmes com dados compatíveis no IMDb e no YouTube e é mais popular que a média (mediana de curtidas de 17.000 contra 5.000).
- A maior parte dos filmes é de 2006 a 2012, e as curtidas do Facebook foram medidas em um único momento.
- A página do filme no Facebook só existe para cerca de metade dos filmes, e o orçamento só foi considerado para filmes dos EUA.
- A ligação das resenhas com os filmes é feita pelo título no texto, o que gera erros. Só 2 filmes atingiram o mínimo de 3 resenhas, o que impediu o teste da H6.
- Embora o volume total somado das três bases ultrapasse 56.000 registros (atendendo à referência de 50.000 do enunciado), a base principal de filmes (IMDb 5000) possui 5.043 registros e o recorte integrado final com o YouTube fica em 642 filmes.
