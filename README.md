# O engajamento nas redes sociais pode indicar o sucesso de um filme?

Projeto de análise de dados em Python, desenvolvido no Centro Universitário Jorge Amado (UNIJORGE) para as disciplinas **Análises de Negócios com Uso de Big Data** (AV3, curso de Ciências da Computação) e **Sistemas Especialistas** (AV3).

- **Notebook (Google Colab):** https://colab.research.google.com/drive/1I_TqSE-komfZLF2fPdnMaT--ynqaXMA0?usp=sharing
- **Painel interativo (Streamlit):** https://projeto-redes-sociais-eel8yexmtjjn83vluunxaz.streamlit.app/
- **Vídeo de apresentação:** **_**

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
| Movies YouTube Trailers & Sentiment | `dineshvasired/movies-youtube-trailers-and-sentiment-dinesh-dinesh` | https://www.kaggle.com/datasets/dineshvasired/movies-youtube-trailers-and-sentiment-dinesh-dinesh | Filmes com trailer no YouTube e favorabilidade dos comentários |
| IMDb Dataset of 50K Movie Reviews | `lakshmi25npathi/imdb-dataset-of-50k-movie-reviews` | https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews | 50.000 registros, 2 colunas (texto e sentimento) |

- **Data de acesso:** **[17/09/2026]**
- **Versão utilizada:** a mais recente de cada dataset 
- **Volume efetivamente processado:** Ao todo, após a limpeza, temos 54.701 dados com 4.059 do IMDb 5000 Movie Dataset, 642 filmes únicos após integração do IMDb 5000 Movie Dataset com o Movies YouTube Trailers & Sentiment e 50.000 do IMDb Dataset of 50K Movie Reviews processada por completo na limpeza e na busca de menções para gerar rev_mencoes e rev_pct_positivo.
- todos os registros das três bases passam pela limpeza e pela integração. As análises estatísticas usam a base final cruzada (IMDb + YouTube), com 642 filmes, e as de resenhas usam os filmes citados em pelo menos 3 resenhas.

## 4. Organização dos arquivos

```
Projeto-redes-sociais/
├── README.md                        Este arquivo
├── requirements.txt                 Dependências do projeto
├── Projeto_Redes_Sociais_AV3.ipynb  Notebook do Google Colab (versão executada)
├── projeto_redes_sociais_av3.py     Código completo da análise (exportado do notebook)
├── ProjetofinalAV3.py               Painel interativo em Streamlit
├── resultados/                      Tabelas e gráficos que sustentam a análise
│   ├── filmes_limpo.csv             Base do IMDb limpa (seção 2)
│   ├── filmes_final.csv             Base final IMDb + YouTube (seção 5)
│   ├── filmes_final_reviews.csv     Base final com dados das resenhas (seção 6)
│   ├── resultados_hipoteses.csv     Resultado de H1 a H6 (seção 9)
│   └── figuras/                     Gráficos em PNG (seções 6, 8 e 9)
├── Erros.pdf                        Registro de erros encontrados
└── .devcontainer/                   Configuração do ambiente de desenvolvimento
```

Relação entre resultados e código:

| Arquivo de resultado | Gerado em |
|---|---|
| `filmes_limpo.csv` | seção 2 (Limpeza dos dados) |
| `filmes_final.csv` | seção 5 (Integração IMDb + YouTube) |
| `filmes_final_reviews.csv` | seção 6 (Resenhas) |
| `resultados_hipoteses.csv` | seção 9 (Teste das hipóteses) |
| Gráficos 1, 2 e 3 | seção 8 (Visualizações) |
| Gráfico de correlação por hipótese | seção 9 |
| Histogramas e mapa de calor | seção "Exploração inicial" e seção 5 |

## 5. Como obter os dados e executar

O projeto foi desenvolvido e executado no **Google Colab**, e essa é a forma recomendada de reproduzi-lo.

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

**Resposta à pergunta de pesquisa:** o engajamento nas redes sociais é um indicador parcial do sucesso de um filme, principalmente de bilheteria, mas não o determina sozinho. Correlação não significa causalidade.

## 7. Limitações

- A base final só inclui filmes com dados compatíveis no IMDb e no YouTube e é mais popular que a média (mediana de curtidas de 17.000 contra 5.000).
- A maior parte dos filmes é de 2006 a 2012, e as curtidas do Facebook foram medidas em um único momento.
- A página do filme no Facebook só existe para cerca de metade dos filmes, e o orçamento só foi considerado para filmes dos EUA.
- A ligação das resenhas com os filmes é feita pelo título no texto, o que gera erros. Só 2 filmes atingiram o mínimo de 3 resenhas, o que impediu o teste da H6.
- A base principal tem 5.043 registros, abaixo da referência de 50.000 do enunciado.
