# Algoritmo KNN: classificando pinguins

O KNN (*k vizinhos mais próximos*) decide a classe de algo olhando para os exemplos mais
parecidos que ele já conhece: se os 5 pinguins mais parecidos com este são da espécie
Gentoo, ele provavelmente também é. Aqui ele aprende a dizer a **espécie de um pinguim**
(Adélie, Chinstrap ou Gentoo) só pelas medidas do corpo.

<p align="center">
  <img src="docs/acuracia-por-k.png" width="640" alt="Gráfico da acurácia do KNN para K igual a 1, 3, 5, 7 e 9: 97% com K igual a 1, 99% com 3 e 5, 100% com 7 e 99% com 9">
</p>

## O que o notebook faz

1. **Carrega** a base [Palmer Penguins](https://www.kaggle.com/datasets/malanep/palmer-penguine)
   (`Penguindata.csv`, 344 pinguins).
2. **Limpa:** tira os pinguins sem alguma das quatro medidas usadas.
3. **Usa quatro medidas:** comprimento e altura do bico, comprimento da nadadeira e
   peso.
4. **Separa** 70% para treinar e 30% para testar, e **normaliza** as medidas para a
   mesma escala (0 a 1), senão o peso, em gramas, pesaria mais que o bico, em milímetros.
5. **Treina e compara** o KNN com K = 1, 3, 5, 7 e 9 vizinhos.

**Resultado:** todas as versões acertaram mais de 97% dos pinguins de teste; a melhor foi
K = 7, que acertou todos.

## Como rodar

```bash
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook KNN-Pinguins.ipynb
```

## Estrutura

```
Algoritmo-KNN/
├── KNN-Pinguins.ipynb        # o passo a passo, com explicações
├── Penguindata.csv           # a base de dados
└── docs/acuracia-por-k.png   # o gráfico de resultado
```
