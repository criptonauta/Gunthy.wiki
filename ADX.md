# ADX
Essa estratégia é baseada no [ADX](https://www.investopedia.com/articles/trading/07/adx-trend-indicator.asp), que indica uma forte tendência de alta permitindo que o Gunbot compre quando os preços estão subindo. As ordens de venda são colocadas quando os preços caem e uma forte tendência de baixa é medida.

Para refinar essa estratégia, outros indicadores estão disponíveis para serem usados ​​como confirmação tanto para compra quanto para venda. Por exemplo, você poderia ter Gunbot comprar quando os preços estão subindo com uma forte tendência e quando o RSI é menor igual a 40.

>**Aviso:** Restrições normais como "compre uma vez, venda uma vez" não se aplicam a esta estratégia: cada vez que o critério de compra ocorrer,
> o Gunbot colocará uma ordem de compra tão alta quanto definida `TRADING_LIMIT`. O ganho não é um fator, portanto, esteja ciente de que as ordens de vendas podem levar a perdas.

>**Conteúdo:**
>
> 1. [Parâmetros de estratégia](https://github.com/criptonauta/Gunthy/wiki/ADX#par%C3%A2metros-de-estrat%C3%A9gia)
> 2. [Compra](https://github.com/criptonauta/Gunthy/wiki/ADX#comprando)
> 3. [Venda](https://github.com/criptonauta/Gunthy/wiki/ADX#vendendo)
> 4. [Geral](https://github.com/criptonauta/Gunthy/wiki/ADX#geral)
> 5. [TrailMe!](https://github.com/criptonauta/Gunthy/wiki/ADX#trailme)
> 6. [Indicadores de confirmação](https://github.com/criptonauta/Gunthy/wiki/ADX#indicadores-de-confirma%C3%A7%C3%A3o)
> 7. [Negociação de reversão](https://github.com/criptonauta/Gunthy/wiki/ADX#negocia%C3%A7%C3%A3o-de-revers%C3%A3o)
> 8. [Double Up](https://github.com/criptonauta/Gunthy/wiki/ADX#double-up)

![](https://user-images.githubusercontent.com/2372008/41104321-62650c44-6a6b-11e8-8d26-8e8941efbd3d.PNG)

## Parâmetros de estratégia
As opções de configurações `ADX` a seguir estão disponíveis e podem ser definidas na guia estratégias da GUI ou na seção de estratégias do arquivo config.js.

Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use um [override](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#overrides-substitui%C3%A7%C3%B5es) no nível de par.

### Comprando
Esses parâmetros controlam a execução de ordens de compra ao usar `ADX `como estratégia de compra.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_LIMIT` | 0.002 | **Valor: numérico - representam um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra. Use apenas números inteiros para pares fiat. Quando você definir isso para 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0,1 BTC cada vez que comprar. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como `TRADING_LIMIT` |
| `BUY_ENABLED` | true | **Valor: verdadeiro ou falso.** Definir isso como falso evita que o Gunbot faça ordens de compra. Nota: isso também afeta ordens de double up. Isso não impedirá que a negociação de reversão complete seu ciclo. Assim que a negociação de reversão for concluída e a venda final lucrativa for feita, as ordens de compra regulares serão impedidas. |
### Vendendo
Esses parâmetros controlam a execução de ordens de venda ao usar `ADX `como estratégia de compra.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `SELL_ENABLED` | true | **Valor: verdadeiro ou falso.** Defina isso como false para evitar que o Gunbot faça pedidos de venda. |

### Geral
Configurações gerais para `ADX`. Incluir os indicadores relevantes.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `PERIOD` | 15 | **Valores: numérico - representa o tamanho da vela em minutos.** Isso define o período de velas usado para negociação, isso afeta todos os indicadores dentro da estratégia e o `BUY_LEVEL`. Use apenas valores [suportados](https://github.com/GuntharDeNiro/Gunthy/wiki/Candlestick-period#supported-period-values). Definir um período curto permite negociar em tendências mais curtas, mas esteja ciente de que elas serão mais ruidosas do que períodos mais longos.|
| `TRADING_FEES` | 0,25 |**Valores: numérico - representa uma porcentagem.** Isso define as taxas de negociação pagas à exchange que precisam ser consideradas para cada negociação. A sua exchange cobra taxas de 0,25% por negociação? Em seguida, defina isso para 0,25. Quando sua troca tiver taxas diferentes para diferentes tipos de negociações, defina as taxas médias por negociação. As taxas de negociação estão refletidas no preço médio de compra. As trocas só calculam as taxas após o trade ocorrer. O Gunbot precisa saber sobre as taxas antes que a ordem seja enviado para a exchange.|



