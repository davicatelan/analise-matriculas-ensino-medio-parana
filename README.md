# Análise das Matrículas do Ensino Médio no Paraná

## Sobre o projeto

Este projeto apresenta uma análise exploratória da evolução das matrículas do Ensino Médio nos 399 municípios do Paraná entre 2015 e 2024.

O estudo foi desenvolvido a partir do Trabalho de Conclusão de Curso (TCC) do MBA em Data Science & Analytics (USP/ESALQ) e tem como objetivo compreender a dinâmica das matrículas no estado ao longo da última década.

---

## Objetivo

Analisar a evolução das matrículas do Ensino Médio no Paraná e sua relação com a população de 15 a 19 anos e o emprego formal.

---

## Dados utilizados

A base foi construída a partir da integração de dados públicos provenientes de:

- INEP (Censo Escolar)
- IBGE
- RAIS

Período analisado:

- 2015 a 2024

Unidade de análise:

- 399 municípios do Paraná

Os arquivos de dados não estão disponíveis neste repositório.

---

## Ferramentas utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- QGIS

---

## Análises realizadas

### Evolução das matrículas no Paraná

Análise da trajetória das matrículas do Ensino Médio entre 2015 e 2024.

![Evolução das Matrículas](evolucao_matriculas_parana.png)

---

### Índice Base 100

Comparação da evolução das matrículas, da população de 15 a 19 anos e do emprego formal utilizando índice base 100 (2015 = 100).

![Índice Base 100](indice_base100_matriculas_populacao_emprego.png)

---

### Distribuição espacial das matrículas

Foi calculada a variação percentual das matrículas do Ensino Médio entre 2015 e 2024 para os 399 municípios do Paraná.

O mapa abaixo evidencia a forte concentração de municípios com redução nas matrículas ao longo do período.

![Mapa das Matrículas](mapa_variacao_matriculas_parana.png)

---

## Principais resultados

- As matrículas do Ensino Médio apresentaram redução no período analisado.
- A população de 15 a 19 anos também apresentou queda.
- O emprego formal apresentou crescimento.
- 359 dos 399 municípios registraram redução nas matrículas entre 2015 e 2024.
- A queda ocorreu em praticamente todas as regiões do estado.

---

## Estrutura do projeto

```text
analise-matriculas-ensino-medio-parana/

├── README.md
├── 01_eda_matriculas_parana.py
├── evolucao_matriculas_parana.png
├── indice_base100_matriculas_populacao_emprego.png
└── mapa_variacao_matriculas_parana.png
```

---

## Autor

Davi Catelan

MBA em Data Science & Analytics – USP/ESALQ
