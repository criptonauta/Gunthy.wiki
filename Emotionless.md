# Emotionless

A estratégia Emotionless está totalmente ajustada e pronta para uso, mesmo para os traders iniciantes! Pretende ser uma estratégia relativamente segura, com ganhos modestos, mas estáveis.

Com essa estratégia, você não precisa pensar em definir os parâmetros certos ou melhores: já está tudo lá. Você só precisa definir o básico como seu limite de negociação e escolher em quais pares deseja negociar. Opcionalmente, você pode aumentar `GAIN` um pouco.

Nos bastidores, um algoritmo avançado baseado no indicador de nuvem Ichimoku faz o trabalho duro. Os detalhes não serão divulgados.

![](https://user-images.githubusercontent.com/2372008/39172683-c6f6bd10-47a2-11e8-8860-bf22b47854a7.png)
_Gráfico mostrando negociações reais por Emotionless com configurações padrão. Cada pedido de venda ganhou ~ 0,6%_

>**Conteúdo:**
>
> 1. [Parâmetros de estratégia](https://github.com/criptonauta/Gunthy/wiki/Emotionless#par%C3%A2metros-de-estrat%C3%A9gia)
> 2. [Compra](https://github.com/criptonauta/Gunthy/wiki/Emotionless#comprando)
> 3. [Venda](https://github.com/criptonauta/Gunthy/wiki/Emotionless#vendendo)
> 4. [Geral](https://github.com/criptonauta/Gunthy/wiki/Emotionless#geral)
> 5. [TrailMe!](https://github.com/criptonauta/Gunthy/wiki/Emotionless#trailme)
> 6. [Indicadores de confirmação](https://github.com/criptonauta/Gunthy/wiki/Emotionless#indicadores-de-confirma%C3%A7%C3%A3o)
> 7. [Negociação de reversão](https://github.com/criptonauta/Gunthy/wiki/Emotionless#negocia%C3%A7%C3%A3o-de-revers%C3%A3o)
> 8. [Double Up](https://github.com/criptonauta/Gunthy/wiki/Emotionless#double-up)

## Parâmetros de estratégia
As opções de configurações `emotionless` a seguir estão disponíveis e podem ser definidas na guia estratégias da GUI ou na seção de estratégias do arquivo config.js.

Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use um [override](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#overrides-substitui%C3%A7%C3%B5es) no nível de par.

## Comprando
Configurações de compra de estratégia são o principal gatilho para pedidos de compra. Esses parâmetros controlam a execução de ordens de compra ao usar `emotionless`.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_LIMIT` | 0.002 | **Valor: numérico - representam um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra. Use apenas números inteiros para pares fiat. Quando você definir isso para 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0,1 BTC cada vez que comprar. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como `TRADING_LIMIT` |
| `BUY_ENABLED` | true | **Valor: verdadeiro ou falso.** Definir isso como falso evita que o Gunbot faça ordens de compra. Nota: isso também afeta ordens de double up. Isso não impedirá que a negociação de reversão complete seu ciclo. Assim que a negociação de reversão for concluída e a venda final lucrativa for feita, as ordens de compra regulares serão impedidas. |

### Vendendo
As configurações de venda de estratégia são o principal gatilho para pedidos de venda. Esses parâmetros controlam a execução de ordens de venda ao usar `emotionless` como estratégia de venda.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `GAIN` | 0.6 | **Valor: numérico - representa uma porcentagem.** Isso define o alvo para a venda. O Gunbot irá vender quando o preço atingir o percentual definido acima do preço médio de compra. Se você quiser ter pelo menos 2% de lucro por negociação, defina como 2. Uma ordem de venda será colocada quando o preço atual for pelo menos 2% superior ao preço médio de compra. |
| `SELL_ENABLED` | true | **Valor: verdadeiro ou falso.** Defina isso como false para evitar que o Gunbot faça pedidos de venda. |

### Geral
Configurações gerais para `emotionless`. Incluir os indicadores relevantes.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_FEES` | 0.25 | **Valor: numérico - representa uma porcentagem.** Isso define as taxas de negociação pagas à exchange que precisam ser consideradas para cada negociação. A sua exchange cobra taxas de 0,25% por negociação? Em seguida, defina isso para 0,25. Quando sua troca tiver taxas diferentes para diferentes tipos de negociações, defina as taxas médias por negociação. As taxas de negociação estão refletidas no preço médio de compra. As trocas só calculam as taxas após o trade ocorrer. O Gunbot precisa saber sobre as taxas antes que a ordem seja enviado para a exchange. |
| `STOP_LIMIT` | 60 | **Valor: numérico - representa uma porcentagem.** Define um limite de parada para vender uma moeda com uma perda calculada. Depois que um pedido de limite de parada tiver sido feito, o bot entrará no modo de compra após o TRADES_TIMEOUT e comprará novamente quando as condições do mercado atenderem à sua estratégia de compra. Definir um limite de parada em 60 garantiria que todas as participações de uma moeda fossem vendidas quando o valor de 60% fosse perdido, em comparação com o preço médio comprado. Por exemplo, o preço médio de compra é 100, o limite de parada é executado aos 40 e todos os ativos são vendidos. |
| `FUNDS_RESERVE` | 0.001 | **Valor: numérico - representa um valor na moeda base.** Define uma quantia de moeda base que não será negociada. Para um par BTC-x, os fundos no BTC seriam reservados de acordo com essa configuração. Para os pares ETH, ETH seria reservado, etc. Recomenda-se usar o mesmo valor para todos os pares da mesma moeda base que você executa. Por exemplo: quando `FUNDS_RESERVE` é definido como 0.5 para negociação de pares BTC-x, então 0.5 BTC não será usado pelo Gunbot. |
| `PANIC_SELL` | false | **Valor: true ou false.** Quando definido como true, todas as moedas serão vendidas a valor de mercado assim que possível. Isso pode incorrer em perdas! Você só deve ativar isso quando quiser vender suas participações atuais imediatamente. |
| `TRADES_TIMEOUT` | 0 | ** Valor: numérico - representa o tempo em segundos.** Isso define um tempo limite impedindo que quaisquer negociações sejam feitas para um par após o último pedido. `TRADES_TIMEOUT` também está em vigor depois de iniciar o bot. Essa configuração afeta as ordens de compra e venda. Enquanto o tempo limite estiver ativo, as negociações não serão feitas e você verá _Waiting to Trade - Safety Switch is on_ nos registros. Geralmente, é seguro manter um tempo limite de 0 segundos, mas você pode aumentar o tempo limite quando desejar forçar mais tempo entre as ordens. |
| `OKKIES_MODE` | true | **Valores: true ou false.** Definir isso como true desativa pedidos quando há muita pressão de preço e volume no BTC. Essa configuração é dependente `BTC_MONEY_FLOW`. Use-o somente se as bombas BTC tiverem um efeito significativo no seu par de operações. |
| `BTC_MONEY_FLOW` | 35 | **Valores: numéricos, variando entre 0 e 100.** Define o valor no Money Flow Index (MFI) para BTC-USD que `OKKIES_MODE` desativa pedidos para. Assim que a MFI atingir o valor definido ou cair abaixo dela, OKKIES_MODE estará ativa. O valor padrão de 35 indica que o mercado BTC-USD está se movendo para território de sobrevenda e pode começar a um pump em breve. Enquanto o BTC-USD for o território de sobrevenda definido, nenhum pedido será feito. |
| `MIN_VOLUME_TO_BUY` | 0.001 | **Valor: numérico - representa o valor total de uma participação de moedas na moeda base.** Define um limite para pedidos de compra. Impede que pedidos sejam colocados quando `TRADING_LIMIT` é menor que esse valor. Use apenas números inteiros para pares fiat. Defina esse valor pelo menos para o valor mínimo de negociação da sua exchange. |
| `MIN_VOLUME_TO_SELL` | 0.001 | **Valor: numérico - representa o valor total de uma participação de moedas na moeda base.** Define um limite para ordens de venda inferiores ao tamanho mínimo da exchange. Se você possuir menos do que o valor definido, as ordens de venda não serão colocadas e o Gunbot entrará no modo de compra. Use apenas números inteiros para pares fiat. Defina esse valor pelo menos para o valor mínimo de negociação da sua exchange. Quando você detém 0.006 (em moeda base) de uma moeda e definiu `MIN_VOLUME_TO_SELL` para 0.01, o Gunbot não tentará vender seu saldo atual de 0.006 porque está abaixo do limite definido de 0.01, em vez disso, colocará outro pedido de compra em primeiro lugar assim que as condições de compra são atendidas. |
| `BOUGHT_PRICE` | nenhum | **Valor: numérico - representa um preço na moeda base.** Apenas para ser usado como um substituto para pares. Use isso para inserir manualmente o último (ou médio) preço comprado quando o Gunbot não puder mais recuperá-lo da exchange, remova a substituição após a venda. Normalmente Gunbot irá notificá-lo em seus registros quando não puder recuperar um preço comprado e você precisa substituí-lo. Pode haver várias razões para a necessidade de substituir: você depositou moedas, comprou moedas em uma moeda base diferente da que está negociando atualmente ou ordens de compra anteriores aconteceram há tanto tempo que a exchange não fornece mais informações sobre o pedido. Muitas exchanges não fornecem informações sobre trades ocorridos há mais de 30 dias. |

## Parâmetros não utilizados
Essas configurações não têm função `emotionless` e atuam como espaços reservados. **Não os remova**.

| Parâmetro | Descrição |
| --- | --- |
| `BUY_LEVEL` | Placeholder. |
| `EMA1` | Placeholder. |
| `EMA2` | Placeholder. |