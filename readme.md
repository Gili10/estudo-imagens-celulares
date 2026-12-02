# TCC — Estudo comparativo de CNNs para classificação de imagens celulares

Trabalho de Conclusão de Curso sobre classificação de imagens de células sanguíneas, com foco na identificação de células parasitadas e não parasitadas. O projeto explora redes neurais convolucionais (CNNs) e análise de imagens médicas.

## Objetivo

Investigar e comparar abordagens de CNN para classificação de imagens celulares. As métricas de avaliação consideradas no material do projeto incluem acurácia, precisão, recall e F1-score.

## Dados

O conjunto de dados descrito no trabalho é **Cell Images for Detecting Malaria**, disponibilizado no Kaggle: 27.558 imagens, divididas igualmente entre células parasitadas e não parasitadas. Os arquivos do conjunto não estão incluídos neste repositório; obtenha-os na fonte original e confira os termos de uso antes de executar os experimentos.

## Materiais

- [`Cópia_de_VGG16_TCC_Final_Giliard_ipynb_.ipynb`](./C%C3%B3pia_de_VGG16_TCC_Final_Giliard_ipynb_.ipynb) — notebook principal do projeto.
- [`codigo _principal.py`](./codigo%20_principal.py) — script de visualização com valores de exemplo definidos diretamente no código; não realiza treinamento de CNN.
- [`grafico tcc.png`](./grafico%20tcc.png) e [`grafico tcc parte 1 e 2.png`](./grafico%20tcc%20parte%201%20e%202.png) — gráficos mantidos no repositório. Confira sua origem e correspondência com os resultados finais antes de citá-los.
- [Repositório complementar `estudos-imagens-celulares`](https://github.com/Gili10/estudos-imagens-celulares) — contém código Python e arquivos de dependências relacionados ao tema. Consulte-o como material complementar; os dois repositórios não devem ser tratados como cópias idênticas sem comparar seus conteúdos.

## Tecnologias

Python, Jupyter Notebook, TensorFlow/Keras, OpenCV, NumPy e Matplotlib. Confira as importações e versões nos arquivos do projeto antes de reproduzir o ambiente.

## Como executar o script de gráficos

Na raiz do repositório, com Python instalado:

```bash
python -m pip install matplotlib
python "codigo _principal.py"
```

O script salva `graficos_tcc_final.png` na pasta atual. Os valores usados para os gráficos estão definidos no próprio script e não devem ser interpretados como resultados experimentais confirmados sem validação com o notebook e os dados.

Para abrir o notebook, use Jupyter, Google Colab ou VS Code. A execução dos experimentos requer configurar o conjunto de dados e as dependências correspondentes.

## Autoria

- Alejandro Carvalho — UNINTER
- Ângela Kretschmann — UNINTER
- Giliard Gomes Martins — UNINTER
- Gian Brustolin — orientação

Este é um trabalho desenvolvido em equipe. Esta documentação mantém os créditos dos integrantes e não atribui contribuições individuais específicas.
