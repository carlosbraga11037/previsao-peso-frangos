# Prevendo o peso médio de frangos de corte

Projeto Integrado: Negócios · Ciência de Dados e IA · PUC-SP. Atividade extensionista com cliente externo, um integrador avícola.

**Equipe:** Alexander Haug · Carlos Calil · Carlos Braga · Pedro Carvalho

## A pergunta de negócio

O peso médio do frango na hora do abate define a receita do lote. Na base do cliente, ele variava de 2,25 a 4,59 kg sem causa óbvia. Queríamos prever esse peso a partir do que o produtor conhece ou controla **antes** do abate, para mostrar onde agir.

## O que fizemos

1. **Auditoria da base** (5.813 lotes, 40 variáveis, 333 produtores, 15 regiões). Corrigimos erros grosseiros: um pintinho registrado com 599.391 kg, densidades impossíveis, vazio sanitário negativo e pesagens semanais em gramas misturadas com quilos.
2. **Vazamento de dados.** `Peso Abatido ÷ Aves Abatidas` reproduz o alvo com correlação 1,0. Excluímos todas as 11 colunas medidas no abate ou depois dele, para não ter um modelo que só repete uma divisão.
3. **Dois cenários:** só o setup do lote, e o setup com as pesagens dos primeiros 21 dias.
4. **Cinco modelos:** Regressão Linear, Ridge, Lasso, Random Forest e Gradient Boosting, com treino e teste 80/20 e validação cruzada 5-fold.

## Resultados

| | |
|---|---|
| ![R² no teste por modelo](figuras/comparacao_modelos.png) | ![Peso final médio por mês de alojamento](figuras/peso_por_mes.png) |
| A Random Forest explica cerca de metade da variação. | O mês de alojamento vale cerca de 280 g por ave. |

| Métrica | Valor |
|---|---|
| Melhor modelo | Random Forest |
| R² no teste | ≈ 0,49 |
| Erro típico (RMSE) | ≈ 0,20 kg por lote, contra 0,28 kg do palpite pela média |

- **O que mais pesa:** o tipo de instalação e o mês de alojamento, juntos, respondem por cerca de um terço da importância. O programa nutricional pesa cerca de 1%.
- **Achado central:** lotes alojados em abril chegam a 3,47 kg, contra 3,19 kg no pior mês. São cerca de 280 g por ave só pelo calendário, uma alavanca quase gratuita.
- **Limite:** cerca de metade da variação depende de fatores que a base não registra, como clima diário, sanidade e manejo fino. O modelo serve para triagem e metas, não para garantir o resultado de cada lote.

## Como executar

1. Coloque a planilha do cliente (`Base_Dados_Modelos_peso.xlsx`) na mesma pasta do notebook. Ela não está aqui por ser do cliente.
2. Instale as dependências: `pip install pandas numpy scikit-learn matplotlib openpyxl`.
3. Rode `analise_peso_frangos.ipynb` do início ao fim. As figuras deste README saíram dele e estão em `figuras/`.

## Arquivos

| Arquivo | O que é |
|---|---|
| `analise_peso_frangos.ipynb` | Notebook com todo o código. Cada seção gera o resultado de um slide. |
| `apresentacao_consultoria.pptx` | Relatório de consultoria entregue ao cliente |

A base de dados é do cliente e **não** está neste repositório. Os produtores e as regiões aparecem só como códigos anônimos.

Stack: Python · pandas · scikit-learn · matplotlib
