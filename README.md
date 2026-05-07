# 🩺 Médico Virtual: Classificação de Diabetes com Foco em Recall

Este projeto aplica Machine Learning para prever o diagnóstico de diabetes, priorizando a segurança do paciente através da minimização de Falsos Negativos (pacientes doentes classificados como saudáveis).

## 🎯 Objetivo de Negócio
Na medicina, o custo de um **Falso Negativo** é crítico: um paciente doente volta para casa sem tratamento. Este modelo foi desenvolvido seguindo o framework **CRISP-DM**, focando na métrica de **Recall** para a classe positiva (1).

## 🛠️ Tecnologias e Metodologia
- **Linguagem:** Python
- **Bibliotecas:** Pandas, Scikit-Learn, Matplotlib
- **Algoritmo:** Regressão Logística
- **Engenharia de Dados:** Balanceamento de pesos (`class_weight='balanced'`) para lidar com dados desbalanceados.

## 📊 Resultados
Comparamos dois modelos para validar a eficácia do balanceamento de pesos:

| Modelo | Falsos Negativos (Pacientes Perdidos) | Recall (Classe 1 - Doentes) |
| :--- | :---: | :---: |
| Baseline (Padrão) | 18 | 67% |
| **Otimizado (Balanced)** | **16** | **71%** |

*Embora a acurácia geral possa cair ligeiramente, o modelo otimizado salvou 2 vidas extras no conjunto de teste, atendendo à regra de negócio do hospital.*

## 📂 Estrutura do Projeto
A arquitetura segue os padrões de MLOps para separação de dados brutos e processados:
- `data/raw/`: Dados originais (Pima Indians Diabetes).
- `notebooks/`: Experimentos e validação das métricas.
- `README.md`: Documentação do projeto.

## 🚀 Como rodar
1. Clone o repositório.
2. Execute o notebook `notebooks/diabetes_model.ipynb`. 
3. O script criará automaticamente as pastas de dados e fará o download do dataset.