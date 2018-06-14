# Usando e combinando as estratégias do Gunbot

Uma estratégia no Gunbot define as condições primárias para fazer ordens.

Gunbot possui 15 estratégias principais diferentes que podem ser usadas para negociar: estas podem ser combinadas livremente, com uma estratégia sendo usada para comprar e outra para vender.

Além disso, a maioria das estratégias pode usar indicadores de confirmação e trailing.

Para indicadores, isso significa que um pedido é feito quando as condições de mercado atendem às principais condições da estratégia e um ou mais indicadores de confirmação permitem a negociação.

O Trailing adicional (chamado TrailMe!) significa que, enquanto a estratégia e os indicadores permitem um trade, um melhor preço de compra ou venda é perdido antes de um trade ser colocado.

| Estratégia | Descrição curta
| --- | ---
| `ADX` | **Índice direcional médio (Average Directional Index)**: usa o indicador ADX para negociar somente quando as tendências são fortes o suficiente.
| `ATRTS` | **Average Trailing Stop Trailing**: usa o indicador ATR para medir as mudanças de volatilidade e negociar em um trailing stop.
| `bb` | **Bandas de Bollinger**: compre e venda em pontos configuráveis ​​entre as Bandas de Bollinger inferiores e superiores.
| `BBTA` | **Bandas de Bollinger (TA)**: compre e venda após uma reentrada em pontos configuráveis ​​entre as Bandas de Bollinger inferiores e superiores.
| `EMASPREAD` | **EMA spread**: usa o spread entre a EMA lenta e rápida para negociar quando a direção do preço muda.
| `emotionless` | **Emotionless (Sem emoção)**: Um estratégia ‘fechada’. Não há parâmetros estratégicos configuráveis. Perfeito para os traders inexperientes.
| `gain` | **Ganho**: compre em uma porcentagem abaixo da EMA, venda quando seu ganho definido for atingido.
| `ichimoku` | **Ichimoku**: algoritmo de negociação baseado no indicador de nuvem Ichimoku.
| `MACD` | **Média móvel de convergência/divergência**: usa o indicador MACD para negociar quando o momento muda.
| `MACDH` | **Histograma de convergência/divergência média móvel**: usa o histograma MACD para trocar quando o momento muda.
| `pp` | **Pingue-pongue**: defina um preço fixo de compra e venda, perfeito para moedas que permaneçam dentro de uma faixa de preço previsível.
| `stepgain` | **Passo a passo**: como gain, mas depois de atingir o nível inicial de compra ou venda, um observador de tendências verificará se os preços irão diminuir ou aumentar ainda mais - certificando-se de comprar ou vender apenas quando a tendência se reverter.
| `SMACROSS` | **Cruzamentos de média móvel simples**: usa cruzamentos de SMA rápido e lento para negociar quando a direção do preço muda.
| `tssl` | **Trailing Stop/Stop Limit**: usa uma faixa móvel em torno dos preços de mercado para compra e venda, rastreando níveis ideais de compra e venda.
| `tsa` | Análise de séries temporais (Time series analysis): tenta prever preços futuros e negociações em reversões de tendências previstas.

**Os nomes de estratégias diferenciam maiúsculas de minúsculas.**

As configurações das estratégias são globais e se aplicam a todos os pares definidos para serem executados nessa estratégia. Quando você precisar fazer alterações nas configurações de estratégia para pares individuais, você pode configurá-lo usando substituições na configuração do par.

## Usando substituições (overrides)
No nível de par, você pode definir exceções para partes de uma estratégia. Você poderia, por exemplo, usar um `TRADING_LIMIT` superior em um par em que você vê um potencial específico. O exemplo a seguir faz exatamente isso.

```
"BTC-ADA": {
	"strategy": "stepgain",
	"enabled": true,
	"override": {
                "TRADING_LIMIT": 9,
                 }
```

## Nomeação de estratégia

Você pode criar diferentes variantes da mesma estratégia e atribuir um nome a elas.

Por exemplo, você pode salvar uma segunda estratégia de etapas com um nome diferente. Basta verificar se os parâmetros `SELL_STRATEGY` e `SELL_STRATEGY` correspondem a uma das estratégias disponíveis listadas na parte superior desta página.

```
"Bullish-stepgain": {
	"BUY_STRATEGY": "stepgain",
	"SELL_STRATEGY": "stepgain",
	...
	}
```
A sintaxe do par para usar essa estratégia seria semelhante a:

```
"BTC-ADA": {
	"strategy": "Bullish-stepgain",
	"enabled": true,
	"override": {  },
	}
```
