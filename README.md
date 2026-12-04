# Ponderada: um Transformer para o abM

**Nome:** Enzo Piol Cerutti
**Matrícula:** A2025.1A.0204

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Um Transformer resolve o abM melhor que uma RNN?

Não dá para afirmar isso. Na minha variante (gap 6, k 2), com uma seed por modelo e os mesmos hiperparâmetros, Transformer, RNN simples e LSTM acertam 100% com 16 símbolos. Com 40 símbolos, a RNN simples cai para 50,2%, o acaso, enquanto Transformer e LSTM continuam em 100%. O Transformer é melhor que a RNN simples em sequências longas, mas empata com a LSTM, que também é uma RNN.

## O que os meus números sustentam, e o que não sustentam?

Eles sustentam que, com 16 símbolos, os três modelos resolvem o abM, e que, com 40, a RNN simples não aprendeu a tarefa: ela erra igual em todas as distâncias, até quando a letra pedida está perto do fim. Também sustentam que o Transformer resolve pelo caminho certo. Sem posição, ele cai para 59,3% e concorda 100% com a regra da maioria. Com posição, o M dá cerca de 55% da atenção à letra pedida (6,25% seria uniforme), e trocar essa letra muda 100% das respostas, enquanto trocar a vizinha não muda nenhuma.

Eles não sustentam que o Transformer é melhor que a RNN em geral, porque a LSTM empata com ele usando menos parâmetros. Também não provam que a RNN simples não consegue resolver com 40 símbolos: foi uma seed só, com hiperparâmetros que não foram ajustados para ela, e os modelos têm números de parâmetros diferentes. Testei um gap e um alfabeto só, e o Transformer também falha nas posições do M que ficaram fora do treino (54,4%). Para afirmar que o Transformer é melhor, seria preciso rodar várias seeds, igualar os parâmetros, ajustar cada modelo, variar gap, k e comprimento, e vencer também a LSTM.
