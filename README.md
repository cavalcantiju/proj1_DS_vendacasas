
Análise de Correlação e Fatores de Preço
Nesta etapa do projeto, exploramos como diferentes variáveis se relacionam com o preço de venda das casas. O objetivo é identificar quais fatores possuem maior impacto no valor final, utilizando métodos estatísticos e visualizações gráficas.

Entendendo a Correlação
A correlação é uma métrica que nos ajuda a medir dois pontos fundamentais entre as variáveis:
Intensidade: Mede a força da relação, variando de -1 a +1. Valores próximos a 1 ou -1 indicam relações fortes, enquanto valores próximos a 0 indicam ausência de relação linear.
Direção: Indica a natureza da relação. Uma correlação positiva significa que as variáveis crescem juntas; uma negativa indica que quando uma aumenta, a outra diminui.

Visualização de DadosPara validar essas relações, utilizamos gráficos de dispersão (Scatter Plots) e linhas de tendência:
Gráfico de Dispersão: Analisamos visualmente a relação entre a area_primeiro_andar e o preco_de_venda.
Linha de Tendência (OLS): Aplicamos o método de Ordinary Least Squares (Mínimos Quadrados Ordinários) para traçar a "melhor reta" que explica o comportamento dos dados.

Mapa de Calor (Heatmap) de Correlação
Para uma visão holística de todo o conjunto de dados, geramos uma Matriz de Correlação estilizada.
Máscara Triangular: Aplicamos uma máscara no triângulo superior da matriz para remover informações redundantes e facilitar a leitura.
Diverging Palette: Utilizamos uma paleta de cores divergente para destacar rapidamente correlações fortes (positivas e negativas) e neutras.

Tecnologias Utilizadas neste Módulo
Matplotlib & Seaborn: Para visualização estática e estilização do Heatmap.
Plotly Express: Para visualização interativa e cálculo de linhas de tendência.
NumPy: Para manipulação algébrica das matrizes e criação de máscaras.
