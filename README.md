# TCC — Classificação de imagens de células sanguíneas

Projeto de Trabalho de Conclusão de Curso sobre a comparação de redes neurais convolucionais (CNNs) para classificar imagens de células sanguíneas como parasitadas ou não parasitadas.

## Objetivo

Investigar modelos de visão computacional para detectar sinais de malária em imagens celulares e comparar seu desempenho com métricas como acurácia, precisão, recall e F1-score.

## Dados

O README original identifica o conjunto **Cell Images for Detecting Malaria**, do Kaggle, com 27.558 imagens: 13.779 de células parasitadas e 13.779 de células não parasitadas. O conjunto de dados não aparece entre os arquivos da raiz; consulte a fonte original e as condições de uso antes de executar os experimentos.

## Conteúdo deste repositório

| Arquivo | Descrição |
|---|---|
| `Cópia_de_VGG16_TCC_Final_Giliard_ipynb_.ipynb` | Notebook do experimento. Abra no Jupyter, Google Colab ou VS Code para examinar as células, a preparação dos dados, o treinamento e as avaliações. |
| `codigo _principal.py` | Script que cria gráficos de acurácia e perda a partir de valores definidos diretamente no próprio arquivo. Ele não treina uma CNN. |
| `grafico tcc.png` e `grafico tcc parte 1 e 2.png` | Gráficos existentes no repositório. Verifique se correspondem aos resultados finais do notebook antes de usá-los no TCC. |
| `console-saida.txt` | Registro de erro de inicialização do console do PyCharm. Não é resultado experimental; pode ser removido do material de apresentação ou guardado como diagnóstico de ambiente. |

## Tecnologias

- Python 3
- TensorFlow / Keras
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

A lista acima reúne as tecnologias descritas na documentação anterior. Confirme as importações e versões utilizadas no notebook antes de reproduzir o ambiente.

## Gerar os gráficos do script

O script de gráficos requer Matplotlib. Na raiz do projeto, execute:

```bash
python -m pip install matplotlib
python "codigo _principal.py"
```

Ele salva `graficos_tcc_final.png` na pasta atual. Os valores de acurácia e perda estão fixos no código; portanto, não devem ser apresentados como resultados do treinamento sem validação com os dados e o notebook.

## Autoria

- Alejandro Carvalho — UNINTER
- Ângela Kretschmann — UNINTER
- Giliard Gomes Martins — UNINTER
- Gian Brustolin — orientação

## Observação de organização

Este repositório reúne somente materiais relacionados a este TCC. A documentação antiga citava pastas e arquivos que não aparecem na raiz atual; por isso, este README descreve os arquivos efetivamente encontrados, sem presumir que essas pastas existam.
