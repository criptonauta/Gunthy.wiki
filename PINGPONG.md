# PingPong
Essa estratégia pode ser usada para pares que se movem para cima e para baixo entre uma faixa de preço previsível por períodos mais longos. Você define preços fixos nos quais o Gunbot deve comprar e vender, o Gunbot comprará ou venderá assim que o alvo exato for atingido ou ultrapassado.

Para refinar essa estratégia, outros indicadores estão disponíveis para serem usados ​​como confirmação tanto para compra quanto para venda. Por exemplo, você poderia ter Gunbot comprar a um preço específico somente quando o RSI é 30 ou menor.

>[Afinador de Pingpong (obrigado @allanster!)](https://gunthy.org/forum/index.php/topic,1788.0.html)>

>**Conteúdo:**
>
> 1. [Parâmetros de estratégia](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#par%C3%A2metros-de-estrat%C3%A9gia)
> 2. [Compra](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#comprando)
> 3. [Venda](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#vendendo)
> 4. [Geral](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#geral)
> 5. [TrailMe!](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#trailme)
> 6. [Indicadores de confirmação](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#indicadores-de-confirma%C3%A7%C3%A3o)
> 7. [Negociação de reversão](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#negocia%C3%A7%C3%A3o-de-revers%C3%A3o)
> 8. [Double Up](https://github.com/criptonauta/Gunthy/wiki/PINGPONG#double-up)

## Parâmetros de estratégia
As opções de configurações `pp` a seguir estão disponíveis e podem ser definidas na guia estratégias da GUI ou na seção de estratégias do arquivo config.js.

Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use um [override](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#overrides-substitui%C3%A7%C3%B5es) no nível de par.

### Comprando
Configurações de compra de estratégia são o principal gatilho para pedidos de compra. Esses parâmetros controlam a execução de ordens de compra ao usar `pp` como estratégia de compra.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_LIMIT` | 0.002 | **Valor: numérico - representam um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra. Use apenas números inteiros para pares fiat. Quando você definir isso para 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0,1 BTC cada vez que comprar. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como `TRADING_LIMIT` |
| `PP_BUY` | 12345| **Valor: numérico - representa um preço na moeda base.** Isso define o preço-alvo exato para fazer um pedido de compra. Um pedido de compra será feito assim que esse preço for atingido ou um preço ainda melhor estará disponível. Use apenas números inteiros para pares fiat. Por exemplo: ao negociar um par BTC-x com o valor `PP_BUY `definido como 0.00123456, uma ordem de compra será colocada no primeiro ciclo, onde o preço atinge 0,00123456 ou menos. Ao negociar um par fiduciário como o USDT-BTC, defina um número inteiro como 100 como `PP_BUY`. |
| `BUY_ENABLED` | true | **Valor: verdadeiro ou falso.** Definir isso como falso evita que o Gunbot faça ordens de compra. Nota: isso também afeta ordens de double up. Isso não impedirá que a negociação de reversão complete seu ciclo. Assim que a negociação de reversão for concluída e a venda final lucrativa for feita, as ordens de compra regulares serão impedidas. |
### Vendendo
As configurações de venda de estratégia são o principal gatilho para pedidos de venda. Esses parâmetros controlam a execução de ordens de venda ao usar `pp `como estratégia de venda.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `PP_SELL` | 12345 | **Valor: numérico - representa um preço na moeda base.** Isso define o preço-alvo exato para colocar um pedido de venda. Uma ordem de venda será colocada assim que este preço for atingido ou um preço ainda melhor estará disponível. Use apenas números inteiros para pares fiat. Por exemplo: ao negociar um par BTC-x com o valor `PP_SELL `definido como 0.00123456, uma ordem de compra será colocada no primeiro ciclo, onde o preço atinge 0,00123456 ou menos. Ao negociar um par fiduciário como o USDT-BTC, defina um número inteiro como 100 como `PP_BUY`. |
| `SELL_ENABLED` | true | **Valor: verdadeiro ou falso.** Defina isso como false para evitar que o Gunbot faça pedidos de venda. |