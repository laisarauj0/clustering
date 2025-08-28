# Clusterização e Regras de Associação  

## Contexto  
Este projeto foi desenvolvido com objetivo **educacional**, para explorar técnicas de **Data Mining** em dois cenários distintos:  

1. **Regras de Associação (Apriori)** aplicadas a transações de uma padaria.  
2. **Clusterização Não Supervisionada** aplicada ao **Dry Bean Dataset** (características físicas de grãos de feijão).  

---

## Etapas do Projeto  

### Regras de Associação (Padaria)  
- **Base de dados:** 20.507 transações de itens em uma padaria.  
- **Pré-processamento:**  
  - Conversão de dados em listas de itens por transação.  
  - Aplicação do **TransactionEncoder** para transformar em matriz binária (cesta de compras).  
- **Algoritmo Apriori:**  
  - Suporte mínimo = 2%  
  - Geração de **33 itemsets frequentes**.  
- **Regras extraídas:**  
  - Exemplo: se o cliente compra **Cookies**, há alta chance de também comprar **Coffee**.  
  - Métricas avaliadas: suporte, confiança, lift, conviction, Jaccard.  

**Insight:** Café foi o item mais fortemente associado a outros produtos, aparecendo como consequente em várias regras.  

---

### Clusterização (Dry Bean Dataset)  
- **Base de dados:** 13.611 amostras de feijões, com 16 variáveis de medidas geométricas e de forma.  
- **Pré-processamento:**  
  - Normalização com **StandardScaler**.  
  - Redução de dimensionalidade com **PCA (2 componentes → 100% da variância explicada em duas partes: 60% e 40%)**.  

#### 🔹 K-Means  
- Testado com **método do cotovelo (Elbow)** e **Silhouette Score**.  
- Melhor número de clusters: **4**.  
- Visualização clara de grupos formados.  

#### 🔹 Mean Shift  
- Estimativa automática da largura de banda.  
- Resultado: **2 clusters principais**.  

#### 🔹 DBSCAN  
- Parâmetros: `eps = 1.2`, `min_samples = 2`.  
- Resultado: **4 clusters balanceados (125 elementos cada)**.  

#### 🔹 PCA + K-Means  
- Aplicação de PCA para visualização em 2D.  
- Melhor número de clusters pelo **KElbowVisualizer:** 3.  
- Visualização gráfica dos grupos com centróides.  

---

## Resultados  

- **Apriori:** Identificação de padrões de compra relevantes, úteis para promoções e recomendações de produtos.  
- **Clusterização:** Diferentes algoritmos forneceram perspectivas complementares:  
  - **K-Means** → melhor separação entre grupos.  
  - **Mean Shift** → clusters mais gerais.  
  - **DBSCAN** → segmentação densa e equilibrada.  
  - **PCA** → facilitou a visualização dos dados em 2 dimensões.  

---

## 🛠️ Tecnologias  

- **Python 3.11**  
- `pandas`, `numpy` – Manipulação de dados  
- `matplotlib`, `seaborn` – Visualização  
- `scikit-learn` – Clusterização, PCA, métricas  
- `mlxtend` – Algoritmo Apriori e Regras de Associação  
- `yellowbrick` – Visualização de clusters  

---

Projeto de estudo sobre **Regras de Associação e Clusterização**, aplicando:  
- **Apriori** para identificar padrões de compra.  
- **K-Means, Mean Shift e DBSCAN** para análise de agrupamentos.  
- **PCA** para redução de dimensionalidade e visualização.  
