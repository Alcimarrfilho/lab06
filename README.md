# Lab 06 - Tokenizador BPE e WordPiece

## O que foi feito
Implementação do algoritmo BPE (Byte Pair Encoding) do zero em Python, dividida em 3 tarefas:

- Tarefa 1: função get_stats() que recebe o corpus e retorna a frequência de todos os pares adjacentes de símbolos
- Tarefa 2: função merge_vocab() que funde o par mais frequente, e loop de 5 iterações de treinamento do tokenizador
- Tarefa 3: uso do tokenizador multilíngue do BERT via Hugging Face para tokenizar uma frase com palavras morfologicamente complexas

## Como executar
1. Clone o repositório
2. Instale a dependência necessária:
   pip install transformers
3. Abra o arquivo lab06.ipynb no Jupyter Notebook
4. Execute as células em ordem

## Sobre os tokens com ## (WordPiece)
O sinal ## indica que aquele pedaço é uma continuação de uma palavra, não o início dela. Por exemplo, "inconstitucionalmente" vira ["in", "##cons", "##tit", "##uc", "##ional", "##mente"]. Isso impede o travamento do modelo diante de palavras desconhecidas porque, mesmo que o modelo nunca tenha visto a palavra inteira, ele conhece os pedaços que a formam e consegue processá-la normalmente.

## Uso de IA
A função merge_vocab() da Tarefa 2 foi desenvolvida com auxílio do Claude (Anthropic). 
Trecho gerado e revisado pelo autor:

    def merge_vocab(pair, v_in):
        v_out = {}
        bigram = ' '.join(pair)
        replacement = ''.join(pair)
        for word in v_in:
            new_word = word.replace(bigram, replacement)
            v_out[new_word] = v_in[word]
        return v_out

## Versionamento
- Tag v1.0: versão final entregue para avaliação