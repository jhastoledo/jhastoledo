<h1 align="center">Jhonnes Toledo</h1>

<p align="center">
  <strong>Cientista de Dados</strong> · Físico (MSc, UFJF) — SQL, modelagem preditiva e aplicações publicadas
</p>

<p align="center">
  <a href="https://jhonnestoledo.com.br"><img alt="Portfólio: jhonnestoledo.com.br" src="https://img.shields.io/badge/Portf%C3%B3lio-jhonnestoledo.com.br-B08D3E?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/jhastoledo"><img alt="LinkedIn: jhastoledo" src="https://img.shields.io/badge/LinkedIn-jhastoledo-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:contato@jhonnestoledo.com.br?subject=Contato%20via%20GitHub"><img alt="E-mail: contato@jhonnestoledo.com.br" src="https://img.shields.io/badge/E--mail-contato%40jhonnestoledo.com.br-3F4F75?style=flat-square"></a>
  <img alt="Localização: região de Juiz de Fora, MG, aberto a realocação" src="https://img.shields.io/badge/Regi%C3%A3o%20de%20Juiz%20de%20Fora%2C%20MG-aberto%20a%20realoca%C3%A7%C3%A3o-2DA44E?style=flat-square">
</p>

---

Mestre em Física pela UFJF e especialista em Ciência de Dados, com 12 projetos publicados, do modelo relacional em SQL ao aplicativo no ar. O portfólio completo, com o resumo de cada projeto e o meu currículo, está em **[jhonnestoledo.com.br](https://jhonnestoledo.com.br)**.

Trabalho com dados tabulares, séries temporais e texto em português, sempre com a mesma disciplina: **baseline honesto antes do modelo complexo, a métrica certa para o problema** (PR-AUC sob desbalanceamento, QWK em alvo ordinal, RMSPE em previsão de vendas) **e SHAP para explicar o que o modelo aprendeu.**

Busco oportunidades em **Ciência de Dados** e **Análise de Dados**.

---

## Stack

**Núcleo**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=000000)

**Modelagem**

![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-1A7F5A?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square)
![statsmodels](https://img.shields.io/badge/statsmodels-2C5F8A?style=flat-square)
![Prophet](https://img.shields.io/badge/Prophet-1877F2?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Transformers](https://img.shields.io/badge/Transformers-BERTimbau-6C3483?style=flat-square)

**Interpretabilidade e otimização**

![SHAP](https://img.shields.io/badge/SHAP-6D28D9?style=flat-square)
![Optuna](https://img.shields.io/badge/Optuna-3860AB?style=flat-square)
![Ray Tune](https://img.shields.io/badge/Ray%20Tune-028CF0?style=flat-square&logo=ray&logoColor=white)

**Visualização e geoespacial**

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square)
![Folium](https://img.shields.io/badge/Folium-77B829?style=flat-square)

**Entrega**

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![JupyterLab](https://img.shields.io/badge/JupyterLab-F37626?style=flat-square&logo=jupyter&logoColor=white)
![conda](https://img.shields.io/badge/conda-44A833?style=flat-square&logo=anaconda&logoColor=white)

---

## Projetos em destaque

| Projeto | Problema e resultado | Técnicas |
|---|---|---|
| **Olist — Analytics em SQL**<br>[resumo](https://jhonnestoledo.com.br/projetos/olist-sql-analytics/) · [repositório](https://github.com/jhastoledo/olist_sql_analytics) · [30 consultas](https://github.com/jhastoledo/olist_sql_analytics/tree/main/sql) | Modelagem relacional de 9 tabelas com PK/FK sobre ~100 mil pedidos de e-commerce. **17,6% dos vendedores concentram 80% da receita**; atraso de entrega só derruba a nota acima de 7 dias (média cai de 4,29 para 1,71). | SQL (CTEs, window functions, subqueries correlacionadas, `EXPLAIN QUERY PLAN`), SQLite, pandas |
| **Rossmann — previsão de vendas**<br>[resumo](https://jhonnestoledo.com.br/projetos/rossmann-forecast/) · [repositório](https://github.com/jhastoledo/rossmann_forecast) · [app](https://rossmannforecast-mjpv8pupftrelfitrrm44n.streamlit.app/) | Previsão de 42 dias para **1.115 lojas**. Um LightGBM global atinge **RMSPE 0,1321 / MAPE 9,7%** e vence o SARIMAX especializado em 3 das 4 séries — usando 1 modelo onde a via estatística exigiria 1.115. | Validação walk-forward, guarda anti-vazamento, Ray Tune + Optuna, SHAP |
| **King County — preço de imóveis**<br>[resumo](https://jhonnestoledo.com.br/projetos/house-prices-kc/) · [repositório](https://github.com/jhastoledo/house_prices_kc) · [app](https://housepriceskc-4dp6hcnpzqvubocewirhfh.streamlit.app/estimador) | Regressão sobre 21.613 imóveis de Seattle: **R² 0,911 e MAPE 11,5%** no teste. O SHAP mostra a **latitude como variável nº 1**, à frente de tamanho e qualidade — uma fronteira norte-sul de preço. | XGBoost, Ray Tune + Optuna, transformação log, GeoPandas, Folium, estimador por clique no mapa |
| **Olist — PLN de avaliações (pt-BR)**<br>[resumo](https://jhonnestoledo.com.br/projetos/olist-reviews-nlp/) · [repositório](https://github.com/jhastoledo/olist_reviews_nlp) · [app](https://olistreviewsnlp-hgzovmxzounkw66isguhmt.streamlit.app/) | Previsão de nota 1–5★ a partir do texto, alvo **ordinal**. BERTimbau **QWK 0,8640** contra 0,8169 do TF-IDF + SVM — mas o SVM é ~147x mais rápido e dispensa GPU: a escolha depende do cenário, não só da métrica. | PyTorch, BERTimbau (fine-tuning), TF-IDF, QWK, análise de erro comparada |
| **Fraude em cartão de crédito**<br>[resumo](https://jhonnestoledo.com.br/projetos/credit-card-fraud/) · [repositório](https://github.com/jhastoledo/credit_card_fraud) · [app](https://creditcardfraud-cmcvsav6capkwmbjkeuthe.streamlit.app/) | 284.807 transações com desbalanceamento de **578:1**. XGBoost afinado: **PR-AUC 0,826** no teste, recall 0,811 e precisão 0,951 no limiar 0,264. | `Pipeline` sklearn, Optuna, seleção de limiar, PR-AUC em vez de ROC-AUC, SHAP |
| **iFood — propensão de resposta em CRM**<br>[resumo](https://jhonnestoledo.com.br/projetos/ifood-crm-case/) · [repositório](https://github.com/jhastoledo/ifood-crm-case) · [app](https://ifood-crm-case-jgmyhbrhvezg2ynhfptape.streamlit.app/) | Campanha piloto com 2.240 clientes deu prejuízo de **-3.046 MU**. Otimizando o limiar por lucro (0,45), o modelo entrega **+279 MU** — 90% do teto teórico. | Regressão logística, `Pipeline` sklearn, PR-AUC, limiar por função de lucro, K-Means, SHAP |

Também no perfil: [Qualidade de vinhos](https://github.com/jhastoledo/wine_quality_capstone) · [Rotatividade de funcionários (IBM)](https://github.com/jhastoledo/ibm-attrition) · [Clientes de varejo online (RFM)](https://github.com/jhastoledo/customer_segmentation_online_retail) · [Clientes de shopping](https://github.com/jhastoledo/customer-segmentation-mall) · [Emissões de CO₂ no Canadá](https://github.com/jhastoledo/co2_emissions_canada) · [Imóveis na Califórnia](https://github.com/jhastoledo/california_housing).

---

## Como trabalho

Os projetos de machine learning da tabela seguem a mesma lógica, e ela é deliberada:

- **6 a 7 notebooks numerados**, na ordem EDA → engenharia de atributos → *baseline* → tuning → interpretabilidade → relatório. Dá para ler a decisão, não só o resultado.
- **Pré-processamento e modelo juntos.** Nos projetos com dados tabulares, um `Pipeline` do scikit-learn evita transformação solta fora do treino.
- **Pacote `src/` modular** — o notebook orquestra, o código mora em módulos.
- **Baseline explícito sempre.** *Dummy*, *seasonal naive* ou classe majoritária, para que o ganho do modelo seja um número, não uma impressão.
- **App Streamlit publicado**, para que qualquer pessoa possa testar o modelo sem abrir o código.

---

## Formação

**Especialização em Ciência de Dados** — UNINASSAU · **Mestrado e Bacharelado em Física** — UFJF

Os anos de Física aplicada são a base direta do trabalho com dados: modelagem matemática de sistemas complexos, rigor estatístico e o hábito de atacar problema mal definido até ele virar pergunta respondível.

---

## Contato

Estou aberto a vagas de **Ciência de Dados** e **Análise de Dados**: presencial em Juiz de Fora e região, remoto ou com realocação para qualquer estado.

- **Portfólio:** [jhonnestoledo.com.br](https://jhonnestoledo.com.br)
- **LinkedIn:** [linkedin.com/in/jhastoledo](https://www.linkedin.com/in/jhastoledo)
- **E-mail:** [contato@jhonnestoledo.com.br](mailto:contato@jhonnestoledo.com.br?subject=Contato%20via%20GitHub)
- **Disponibilidade:** imediata

Se algum projeto acima for parecido com um problema seu, me chame — explico as decisões por trás dele em 15 minutos.
