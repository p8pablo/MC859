# Metodologia de Coleta e Rotulação de Dados ($F_1$)

Este documento detalha o processo de construção da instância de grafo utilizada no projeto, garantindo a procedência e a capacidade de replicação dos resultados.

## 1. Fontes de Dados

- **Dataset Semente (Seed):** `transaction_dataset.csv` (Contendo endereços de contas Ethereum e rótulos `flag` de fraude).
- **Logs de Transação:** Google BigQuery (Dataset público: `bigquery-public-data.crypto_ethereum`).

## 2. Processo de Extração e Expansão (Snowball Sampling)

Para mitigar a escassez de dados transacionais no dataset semente e capturar a topologia da rede, foi aplicado o seguinte fluxo:

1.  **Filtragem de Alvos:** Seleção de todos os endereços com `flag = 1` (fraude confirmada) do dataset semente.
2.  **Expansão 1-Hop:** Extração de todas as transações na blockchain Ethereum onde estes endereços figuram como origem (`from_address`) ou destino (`to_address`).
3.  **Criação do Grupo de Controle:** Amostragem aleatória de 100.000 transações dentro da mesma janela temporal das fraudes detectadas ($2017 - 2026$).

## 3. Lógica de Rotulação (Labeling)

- **Classe 1 (Fraude):** Transações que envolvem pelo menos um endereço presente na lista de fraudes do dataset semente.
- **Classe 0 (Normal):** Transações obtidas via amostragem aleatória que não possuem interseção com a lista de fraudes.

## 4. Estatísticas da Instância Gerada

As métricas globais do dataset final após a execução da query SQL são:

- **Total de Arestas ($E$):** 241.562
- **Total de Vértices Únicos ($V$):** 137.762
- **Distribuição de Classes:** 58,6% (Fraude) / 41,4% (Normal).
- **Janela Temporal:** 15/03/2017 a 16/03/2026.
