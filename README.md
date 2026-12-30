# Análise da Copa Libertadores (2017-2022)
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matheusfrazao04tech/analise-libertadores/blob/main/analise_libertadores.ipynb)

Análise de 752 partidas da Copa Libertadores com Python e Pandas: vantagem de jogar em casa, gols por fase e um teste da hipótese de que a altitude dificulta a vida de times visitantes.

## Perguntas

- Existe vantagem de jogar em casa na Libertadores?
- A média de gols muda entre as fases do torneio?
- Times brasileiros e argentinos têm pior desempenho como visitantes em países de altitude?

## Dados

- Fonte: [Football Matches from Europe and South America](https://www.kaggle.com/datasets/ivanposinovec/football-matches-from-europe-and-south-america) (Kaggle, arquivo `games.csv`)
- Recorte: Copa Libertadores, 6 edições (2017 a 2022), 752 partidas, sem valores vazios nas colunas usadas
- Cobertura conferida: 96 jogos de fase de grupos por edição, mais oitavas, quartas, semifinais e final

O notebook baixa o arquivo automaticamente com `kagglehub`. O arquivo original não está neste repositório porque tem cerca de 30 MB.

## Principais resultados

**Vantagem de jogar em casa.** O mandante venceu 48,7% das partidas, contra 27,0% do visitante e 24,3% de empates. O mandante vence quase o dobro das vezes que o visitante.

**Gols por fase.** A fase de grupos teve média de 2,69 gols por jogo (576 partidas) e as oitavas de final, 1,93 (96 partidas). Quartas (2,48), semifinais (2,38) e final (2,50) têm poucos jogos, então suas médias são pouco confiáveis.

**Hipótese da altitude.** Olhando times brasileiros e argentinos jogando como visitantes em outros países (203 jogos, 91 vitórias, 44,8%), nenhum país se distingue da média quando se considera a margem de erro. Bolívia (40,9%), Colômbia (43,3%) e Equador (45,7%) ficam todos dentro da faixa de erro. Não encontrei evidência de efeito de altitude, mas a amostra é pequena (15 a 35 jogos por país), então isso não prova que ele não existe.

![Vitórias de visitantes brasileiros e argentinos por país](images/libertadores_visitantes_por_pais.png)
![Média de gols por partida](images/libertadores_media_de_gols.png)

## Limitações

- Com poucos jogos por país, as diferenças entre eles podem ser acaso
- O país do mandante é uma aproximação grosseira de altitude: nem todo time boliviano, colombiano ou equatoriano joga em cidade alta
- A força dos times varia entre os países e não foi controlada
- A edição de 2020 terminou em janeiro de 2021. Por isso as análises por período usam a coluna `Season_End_Year` (edição) e não o ano da data
- O país de cada time foi extraído do código de duas letras no nome. Os times brasileiros vêm sem código, e os argentinos foram identificados manualmente por uma lista

## Tecnologias

Python, Pandas, NumPy, Matplotlib, Seaborn

## Como rodar

Abra o notebook no Google Colab, ou localmente:

```bash
pip install -r requirements.txt
jupyter notebook
```
O download do Kaggle pode pedir login na primeira execução.
