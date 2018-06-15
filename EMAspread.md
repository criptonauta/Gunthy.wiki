# EMA spread

Essa estratégia é baseada na [EMA](https://en.wikipedia.org/wiki/Moving_average#Exponential_moving_average), permitindo que o Gunbot compre quando os preços começam a subir - indicado pelo decréscimo  do spread entre as EMA rápida e lenta. A venda ocorre quando os preços começam a descer novamente, indicados pelo spread que diminui novamente.

O spread é calculado em cada ciclo, subtraindo o menor valor de EMA do maior EMA.

Para refinar essa estratégia, outros indicadores estão disponíveis para serem usados ​​como confirmação tanto para compra quanto para venda. Por exemplo, você pode comprar o Gunbot quando o spread do EMA começar a diminuir e o RSI estiver abaixo de 30.

Aviso: Restrições normais como "compre uma vez, venda uma vez" não se aplicam a esta estratégia: cada vez que o critério de compra ocorrer,> o Gunbot colocará uma ordem de compra tão alta quanto definida TRADING_LIMIT. O ganho não é um fator, portanto, esteja ciente de que as ordens de vendas podem levar a perdas.

>**Aviso:** Restrições normais como "compre uma vez, venda uma vez" não se aplicam a esta estratégia: cada vez que o critério de compra ocorrer,
> o Gunbot colocará uma ordem de compra tão alta quanto definida TRADING_LIMIT. O ganho não é um fator, portanto, esteja ciente de que as ordens de vendas podem levar a perdas.

>**Conteúdo:**
>
> 1. Parâmetros de estratégia
> 2. Compra
> 3. Venda
> 4. Geral
> 5. TrailMe!
> 6. Indicadores de confirmação
> 7. Negociação de reversão
> 8. Double Up

![](https://user-images.githubusercontent.com/2372008/41104585-01701d7e-6a6c-11e8-9a99-33432958ce73.PNG)

## Parâmetros de estratégia
As opções de configurações `bb` a seguir estão disponíveis e podem ser definidas na guia estratégias da GUI ou na seção de estratégias do arquivo config.js.

Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use um [override](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#overrides-substitui%C3%A7%C3%B5es) no nível de par.

### Comprando
Configurações de estratégia de compra são o principal gatilho para pedidos de compra. Esses parâmetros controlam a execução de ordens de compra ao usar `bb` como estratégia de compra.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_LIMIT` | 0.002 | **Valor: numérico - representam um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra. Use apenas números inteiros para pares fiat. Quando você definir isso para 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0,1 BTC cada vez que comprar. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como `TRADING_LIMIT` |
| `BUY_ENABLED` | true | **Valor: verdadeiro ou falso.** Definir isso como falso evita que o Gunbot faça ordens de compra. Nota: isso também afeta ordens de double up. Isso não impedirá que a negociação de reversão complete seu ciclo. Assim que a negociação de reversão for concluída e a venda final lucrativa for feita, as ordens de compra regulares serão impedidas. |

### Vendendo
As configurações de venda de estratégia são o principal gatilho para pedidos de venda. Esses parâmetros controlam a execução de ordens de venda ao usar `bb` como estratégia de venda.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `GAIN` | 0.6 | **Valor: numérico - representa uma porcentagem.** Isso define o alvo para a venda. O Gunbot irá vender quando o preço atingir o percentual definido acima do preço médio de compra. Se você quiser ter pelo menos 2% de lucro por negociação, defina como 2. Uma ordem de venda será colocada quando o preço atual for pelo menos 2% superior ao preço médio de compra. |
| `SELL_ENABLED` | true | **Valor: verdadeiro ou falso.** Defina isso como false para evitar que o Gunbot faça pedidos de venda. |