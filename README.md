# EEL891-MachineLearning

Esse projeto é constituidos de dois trabalhos, sendo eles realizados individualmente. O objetivo é aplicar os conhecimentos adquiridos na disciplina de Machine Learning em problemas práticos. Ou seja, **analisar os dados, escolher os algoritmos mais adequados, ajustar os hiperparâmetros e avaliar o desempenho dos modelos** para obter as melhores soluções possíveis para os problemas propostos.

## Trabalho 1

Esse trabalho consiste em desenvolver um classificador para apoio à decisão de aprovação de crédito.

A ideia é identificar, dentre os clientes que solicitam um produto de crédito (como um cartão de crédito ou um empréstimo pessoal, por exemplo) e que cumprem os pré-requisitos essenciais para a aprovação do crédito, aqueles que apresentem alto risco de não conseguirem honrar o pagamento, tornando-se inadimplentes

Para isso, foi utilizado um arquivo com dados históricos de 20.000 solicitações de produtos de créditos que foram aprovadas pela instituição, acompanhadas do respectivo desfecho, ou seja, acompanhadas da indicação de quais desses solicitantes conseguiram honrar os pagamentos e quais ficaram inadimplentes.

O melhor resultado obtido no trabalho 1 foi: Acurácia Média: 0.6286 - Estabilidade (+/-): 0.0167, utilizando o classificador Gradient Boosting, com os seguintes hiperparâmetros: learning_rate=0.1, max_depth=3, n_estimators=100, subsample=0.8 e colsample_bytree=0.8.

## Trabalho 2

Já no segundo trabalho, o objetivo é utilizar técnicas de regressão multivariável para estimar o preço de um imóvel a partir de características tais como o tipo de imóvel (apartamento, casa, loft ou quitinete), bairro onde está localizado, número de quartos, número de vagas, área útil, área extra e presença de elementos diferenciais em relação a outros imóveis, tais como churrasqueira, estacionamento para visitantes, piscina, playground, quadra esportiva, campo de futebol, salão de festas, salão de jogos, sala de ginástica, sauna e vista para o mar.

O conjunto de dados contém informações a respeito de 6683 imóveis residenciais de uma cidade brasileira, coletados de ofertas de venda publicadas em site especializado. São fornecidos um conjunto de treinamento, um conjunto de teste e um exemplo de arquivo de submissão de resposta, todos em formato CSV.

O melhor resultado obtido no trabalho 2 foi: Média R2: 0.8125	 Média RMSE: 0.2579 com o modelo Gradient Boosting, utilizando os seguintes hiperparâmetros: criterion='squared_error',learning_rate=0.11,n_estimators=110,max_depth=4,subsample=0.9,random_state=42.


