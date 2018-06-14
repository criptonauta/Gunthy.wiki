# Lendo os registros do Gunbot

Os registros do Gunbot contêm a maioria das informações com as quais ele trabalha. Este artigo fornece uma visão geral das diferentes seções desses registros e explica como lê-los.

Este artigo se aplica a todas as estratégias, exceto a Emotionless, que limitou intencionalmente a saída de log.

## Trailing
Quando você estiver usando uma estratégia que contenha o trailing, a primeira seção de um ciclo de log de pares conterá todas as informações relacionadas ao trailing. Vamos dar uma olhada na saída do log para um par executando o TSSL como estratégia.

_Entradas de log para o TrailMe! Ao olhar para trás quase idêntico e seguir a mesma lógica descrita abaixo, apenas os pontos de partida para o trailing são diferentes._

![](https://user-images.githubusercontent.com/2372008/40058145-8bb2da9a-5850-11e8-96fc-c2b9d8203d1d.png)

## Trailing de Compra
| Entrada | Descrição |
| :---: | --- |
|`TrailingBuy limit`| O limite inferior para trailing, conforme definido pelo intervalo de compra definido. Esse valor é atualizado a cada ciclo, seguindo o movimento de preço para `Last price`.|
|`Last price`| Atual menor preço de venda.|
`Target to buy`| Ponto de partida para o trailing de compra, uma porcentagem do EMA mais baixo, conforme definido com `BUY_LEVEL`.|
|`Stop limit`| O limite superior para trailing, conforme definido pelo intervalo de compra definido. Esse valor é atualizado a cada ciclo, seguindo o movimento de preço para `Last price`.|

Uma ordem de compra ocorrerá quando `Last price` cruzar `Stop limit` e estiver acima do `EMA` mais baixo.

Quando os logs indicam que o preço está dentro do intervalo, isso significa que o preço atual está entre `Stop limit` e `TrailingBuy limit`.

## Trailing na Venda
| Entrada | Descrição |
| :---: | --- |
|`TrailingStop limit`|  O limite superior para trailing, conforme definido pelo intervalo de venda definido. Esse valor é atualizado a cada ciclo, seguindo o movimento de preço para `Last price`.|
|`Last price`| Preço de oferta mais alto atual.|
|`Target to sell`| Ponto de partida para o trailing de venda, uma porcentagem do preço médio comprado, conforme definido com `GAIN`.|
|`StopLoss limit`| O limite inferior para trailing, conforme definido pelo intervalo de venda definido. Esse valor é atualizado a cada ciclo, seguindo o movimento de preço para `Last price`.|

Uma ordem de venda ocorrerá quando `Last price` cruzar `StopLoss limit` após estar no alcance e respeitar `GAIN`.

Quando os logs indicam que o preço está dentro do intervalo, isso significa que o preço atual está entre `StopLoss limit` e `TrailingStop limit`.

Se você tiver definido `TSSL_TARGET_ONLY` como falso, os pedidos de venda também serão feitos sem respeitar `GAIN`. Isso só pode ser usado para o TSSL, não para o TrailMe!

## A "grade"
A chamada área da rede contém todas as informações sobre verificações, indicadores e verificações de transação. Esta seção deve sempre mostrar para ciclos processados ​​corretamente.

![](https://user-images.githubusercontent.com/2372008/40058143-8b78baa4-5850-11e8-9b03-54795686dff5.png)

### Verificações do Core

| Entrada | Descrição |
| :---: | --- |
|`Stop limit hit`| Indica se os preços atuais atingiram ou excederam o conjunto `STOP_LIMI`.|
|`Can we buy`| Mostra SIM quando você não possui moeda de cotação e as condições de mercado atendem aos critérios de compra da estratégia.|
|`Can we sell`| Mostra SIM quando a sua própria moeda de cotação e condições de mercado atendem aos critérios de venda da estratégia.|
|`Panic sell`| Indica se `PANIC_SELL` está ativado ou não.|
|`Can average`| Quando `DOUBLE_UP` ativado, isso mostra SIM quando a duplicação é possível de acordo com `DU_METHOD`e `DU_CAP_COUNT`.|
|`REVERSAL TRADE`|Indicado se um par está em negociação de reversão. Mostra SIM quando `REVERSAL_TRADING` está ativado e um `RT_BUY` foi executado e nenhuma ordem de recompra ocorreu ainda.|

## Indicadores
A seção de indicadores mostra todos os indicadores calculados pelo Gunbot.

## Verificações de negociação

| Entrada | Descrição |
| :---: | --- |
|`Ask`|Atual menor preço de venda.|
|`Bid`| Preço de oferta mais alto atual.|
|`Base Balance`| Saldo total disponível da moeda base.|
|`Quote Balance`| Saldo total disponível da moeda de cotação.|
|`Quote On Orders`| Quantidade de moeda de cotação atualmente em ordens abertas.|
|`Avg bought price`| O preço médio comprado. Taxas de negociação pagas são consideradas em como o preço médio de compra é calculado.|
|`Strategy`| Estratégia usada para este par.|
|`ENTRY POINT`| O preço a comprar, de acordo com as configurações da sua estratégia. Por exemplo, com uma estratégia Bollinger Bands pura, você verá um preço x% acima da Banda de Bollinger inferior. Para estratégias sem um ponto de entrada claro, por exemplo, quando são usados ​​indicadores de confirmação adicionais, o preço a comprar de acordo com `BUY_LEVEL` é mostrado aqui.|
|`EXIT POINT`| O preço para vender, de acordo com suas configurações de estratégia. Por exemplo, com uma estratégia Bollinger Bands pura, você verá um preço x% abaixo da Banda de Bollinger superior. Para estratégias sem um ponto de saída claro, por exemplo, quando indicadores adicionais de confirmação são usados, o preço a ser vendido `GAIN` é mostrado aqui.|
|`STOP LIMIT`| O limite de parada calculado como preço médio de compra menos `STOP_LIMIT`.|
|`XTREND`| Mostra a tendência medida pelo XTREND. Usado somente para o Stepgain.|
|`LAST TRADE P/L`| Percentual de ganho da última ordem de venda da estratégia, levando em consideração o preço médio de compra e `TRADING_FEES`.| 
|`BASE LAST TRADE P/L`| Ganho absoluto da última ordem de venda da estratégia, levando em consideração o preço médio de compra e `TRADING_FEES`.|


## Oportunidades
A última seção contém informações sobre o ciclo atual de compra ou venda.
![](https://user-images.githubusercontent.com/2372008/40058144-8b9451ec-5850-11e8-9fe6-02e82af4fa41.png)

Muitas vezes esta tabela estará quase em branco, mostrando que nenhuma nova oportunidade pode ser encontrada. Isso é normal e significa apenas que o bot está esperando que as condições de compra ou venda da estratégia apareçam.