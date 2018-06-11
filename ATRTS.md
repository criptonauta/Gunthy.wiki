# Average True Range Trailing Stop

O Average True Range ATR é um indicador que mede a volatilidade. Essa estratégia usa o [ATR](http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:average_true_range_atr) e uma parada móvel para fornecer sinais de compra e venda quando a volatilidade aumenta ou diminui e cruza o stop móvel.

Usando o multiplicador configurável `ATRX` para ATR, um limite inferior e superior é calculado.
* O limite inferior é calculado subtraindo o resultado do `ATRX` para as próximas rodadas bid.
* O limite superior é calculado adicionando o resultado de `ATRX` para as próximas rodadas ask.

Uma ordem de compra é colocada quando ask cruza acima do limite superior. Uma ordem de venda é colocada quando o bid ultrapassa o limite inferior.

As ordens de venda são verificadas em relação ao ponto de equilíbrio, para proteger contra ordens de venda com perda.

Como o ATR não fornece informações sobre a direção do preço, é altamente recomendável usar um indicador de momentum adicional como o RSI.

> Conteúdo:
> 1. Parâmetros de estratégia
> 2. Comprando
> 3. Venda
> 4. Geral
> 5. TrailMe!
> 6. Indicadores de confirmação
> 7. Negociação de reversão
> 8. Double Up
> 9. Parâmetros não utilizados

## Parâmetros de estratégia
As opções de configurações a seguir estão disponíveis ATRTS e podem ser definidas na guia estratégias da GUI ou na seção de estratégias do arquivo config.js.

Essas configurações são globais e se aplicam a todos os pares que executam essa estratégia. Quando você quiser que um parâmetro específico seja diferente para um ou mais pares, use um override no nível de par.

## Comprando
Esses parâmetros controlam a execução de ordens de compra ao usar `ATRTS` como estratégia de compra.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRADING_LIMIT` | 0.002 | **Valor: numérico - representam um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra. Use apenas números inteiros para pares fiat. Quando você definir isso para 0.1 e trocar pares BTC-x, o Gunbot fará um pedido de compra no valor de 0,1 BTC cada vez que comprar. Ao negociar um par fiduciário como USDT-x, defina um número inteiro como 100 como `TRADING_LIMIT` |
| `BUY_ENABLED` | true | **Valor: verdadeiro ou falso.** Definir isso como falso evita que o Gunbot faça ordens de compra. Nota: isso também afeta ordens de double up. Isso não impedirá que a negociação de reversão complete seu ciclo. Assim que a negociação de reversão for concluída e a venda final lucrativa for feita, as ordens de compra regulares serão impedidas.

## Venda
Esses parâmetros controlam a execução de ordens de venda ao usar `ATRTS` como estratégia de venda.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `GAIN` | 0.6 | **Valor: numérico - representa uma porcentagem.** Isso define o alvo para a venda. O Gunbot irá vender quando o preço atingir o percentual definido acima do preço médio de compra. Se você quiser ter pelo menos 2% de lucro por negociação, defina como 2. Uma ordem de venda será colocada quando o preço atual for pelo menos 2% superior ao preço médio de compra. |
| `SELL_ENABLED` | true | **Valor: verdadeiro ou falso.** Defina isso como false para evitar que o Gunbot faça pedidos de venda.

## Geral
Configurações gerais para `ATRTS` incluem os indicadores relevantes para essa estratégia.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `PERIOD` | 15 | **Valor: numérico - representa o tamanho da vela em minutos.** Isso define o período de velas usado para negociação, isso afeta todos os indicadores dentro da estratégia e o BUY_LEVEL. Use apenas valores suportados. Definir um período curto permite negociar em tendências mais curtas, mas esteja ciente de que elas serão mais ruidosas do que períodos mais longos. |
| `TRADING_FEES` | 0.25 | **Valor: numérico - representa uma porcentagem.** Isso define as taxas de negociação pagas à exchange que precisam ser consideradas para cada negociação. A sua exchange cobra taxas de 0,25% por negociação? Em seguida, defina isso para 0,25. Quando sua troca tiver taxas diferentes para diferentes tipos de negociações, defina as taxas médias por negociação. As taxas de negociação estão refletidas no preço médio de compra. As trocas só calculam as taxas após o trade ocorrer. O Gunbot precisa saber sobre as taxas antes que a ordem seja enviado para a exchange. |
| `ATRX` | 3 | **Valor: numérico - representa um multiplicador para o ATR.** Este valor define o multiplicador usado para o cálculo dos limites inferior e superior para trades com `ATRTS`. Quando definido como 5, o ATR é multiplicado por 5 e o resultado é subtraído do lance das próximas rodadas e adicionado às próximas rodadas para definir os limites. |
| `ATR_PERIOD` | 3 | **Valor: numérico, representa um número de períodos.** O número de períodos usados ​​para calcular o ATR. |
| `STOP_LIMIT` | 60 | **Valor: numérico - representa uma porcentagem.** Define um limite de parada para vender uma moeda com uma perda calculada. Depois que um pedido de limite de parada tiver sido feito, o bot entrará no modo de compra após o TRADES_TIMEOUT e comprará novamente quando as condições do mercado atenderem à sua estratégia de compra. Definir um limite de parada em 60 garantiria que todas as participações de uma moeda fossem vendidas quando o valor de 60% fosse perdido, em comparação com o preço médio comprado. Por exemplo, o preço médio de compra é 100, o limite de parada é executado aos 40 e todos os ativos são vendidos. |
| `FUNDS_RESERVE` | 0.001 | **Valor: numérico - representa um valor na moeda base.** Define uma quantia de moeda base que não será negociada. Para um par BTC-x, os fundos no BTC seriam reservados de acordo com essa configuração. Para os pares ETH, ETH seria reservado, etc. Recomenda-se usar o mesmo valor para todos os pares da mesma moeda base que você executa. Por exemplo: quando `FUNDS_RESERVE` é definido como 0.5 para negociação de pares BTC-x, então 0.5 BTC não será usado pelo Gunbot. |
| `PANIC_SELL` | false | **Valor: true ou false.** Quando definido como true, todas as moedas serão vendidas a valor de mercado assim que possível. Isso pode incorrer em perdas! Você só deve ativar isso quando quiser vender suas participações atuais imediatamente. |
| `TRADES_TIMEOUT` | 0 | ** Valor: numérico - representa o tempo em segundos.** Isso define um tempo limite impedindo que quaisquer negociações sejam feitas para um par após o último pedido. `TRADES_TIMEOUT` também está em vigor depois de iniciar o bot. Essa configuração afeta as ordens de compra e venda. Enquanto o tempo limite estiver ativo, as negociações não serão feitas e você verá _Waiting to Trade - Safety Switch is on_ nos registros. Geralmente, é seguro manter um tempo limite de 0 segundos, mas você pode aumentar o tempo limite quando desejar forçar mais tempo entre as ordens. |
| `MIN_VOLUME_TO_BUY` | 0.001 | **Valor: numérico - representa o valor total de uma participação de moedas na moeda base.** Define um limite para pedidos de compra. Impede que pedidos sejam colocados quando `TRADING_LIMIT` é menor que esse valor. Use apenas números inteiros para pares fiat. Defina esse valor pelo menos para o valor mínimo de negociação da sua exchange. |
| `MIN_VOLUME_TO_SELL` | 0.001 | **Valor: numérico - representa o valor total de uma participação de moedas na moeda base.** Define um limite para ordens de venda inferiores ao tamanho mínimo da exchange. Se você possuir menos do que o valor definido, as ordens de venda não serão colocadas e o Gunbot entrará no modo de compra. Use apenas números inteiros para pares fiat. Defina esse valor pelo menos para o valor mínimo de negociação da sua exchange. Quando você detém 0.006 (em moeda base) de uma moeda e definiu `MIN_VOLUME_TO_SELL` para 0.01, o Gunbot não tentará vender seu saldo atual de 0.006 porque está abaixo do limite definido de 0.01, em vez disso, colocará outro pedido de compra em primeiro lugar assim que as condições de compra são atendidas. |
| `BOUGHT_PRICE` | nenhum | **Valor: numérico - representa um preço na moeda base.** Apenas para ser usado como um substituto para pares. Use isso para inserir manualmente o último (ou médio) preço comprado quando o Gunbot não puder mais recuperá-lo da exchange, remova a substituição após a venda. Normalmente Gunbot irá notificá-lo em seus registros quando não puder recuperar um preço comprado e você precisa substituí-lo. Pode haver várias razões para a necessidade de substituir: você depositou moedas, comprou moedas em uma moeda base diferente da que está negociando atualmente ou ordens de compra anteriores aconteceram há tanto tempo que a exchange não fornece mais informações sobre o pedido. Muitas exchanges não fornecem informações sobre trades ocorridos há mais de 30 dias. |
| `IGNORE_TRADES_BEFORE` | 0 | **Valor: timestamp unix em milissegundos (em GMT)** Parâmetro opcional para forçar o Gunbot a não considerar nenhuma negociação antes do registro de data e hora definido. Só use isso quando souber o que está fazendo e, por exemplo, quiser impedir que o RT seja iniciado em um par em que a última ordem de venda resultou em uma perda. Usar https://currentmillis.com/ para converter o horário legível em GMT para timestamps unix, use o timestamp em milissegundos. |

## TrailMe!
Parâmetros para configurar o trailing adicional para vários tipos de ordens. Trailing funciona exatamente como na estratégia TSSL, sendo a diferença o ponto de partida do trailing.
As ordens resultantes de trailing são colocadas apenas quando os critérios da estratégia principal são atendidos e os indicadores de confirmação (se houver) permitirem a ordem.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `TRAIL_ME_BUY` | false | **Valor: true ou false.** Use isso para ativar o trailing no estilo tssl após o cumprimento dos critérios normais de compra de estratégia. |
| `TRAIL_ME_SELL` | false | **Valor: true ou false.** Use isto para ativar o trailing no estilo tssl após o cumprimento dos critérios normais de venda da estratégia. |
| `TRAIL_ME_DU` | false | **Valor: true ou false.** Use isso para ativar o rastreio no estilo tssl para ordens double up. |
| `TRAIL_ME_RT` | false | **Valor: true ou false.** Use isso para ativar o rastreio no estilo tssl para pedidos RT_BUY. |
| `TM_SELL_UP` | false | **Valor: true ou false.** Use isso para ativar o rastreio no estilo tssl para pedidos RT_SELL quando RT_SELL_UP estiver ativado. |
| `TRAIL_ME_BUY_RANGE` | 0.5 | **Valores: numéricos - representam uma porcentagem.** Isso define o intervalo de compra para o TrailMe! de 0.5% a um preço inicial de 0.1 estabeleceria um intervalo entre 0.0995 e 0.1005. Enquanto os preços continuarem a descer, o trail desce junto com o preço. Assim que os preços começam a subir, o intervalo congela e uma ordem de compra é colocada quando o preço ultrapassa o limite superior do intervalo. |
| `TRAIL_ME_SELL_RANGE` | 0.5 | **Valores: numéricos - representam uma porcentagem.** Isso define o intervalo de venda para o TrailMe! de 0.5% a um preço atual de 0.1 estabeleceria um intervalo entre 0.0995 e 0.1005. Enquanto os preços continuarem subindo, o intervalo se elevará junto com o preço. Assim que os preços começam a descer, o intervalo congela e uma ordem de venda é colocada quando os preços cruzam o limite inferior do intervalo. |
| `TRAIL_ME_RT_SELL_RANGE` | 0.5 | **Valores: numéricos - representam uma porcentagem.** Isso define o intervalo de venda para o TrailMe! de 0.5% a um preço atual de 0.1 estabeleceria um intervalo entre 0.0995 e 0.1005. Enquanto os preços continuarem subindo, o intervalo se elevará junto com o preço. Assim que os preços começam a descer, o intervalo congela e uma ordem de venda é colocada quando os preços cruzam o limite inferior do intervalo. |


# Indicadores de confirmação
Parâmetros para configurar indicadores adicionais como confirmação para compra ou venda. Estes não se aplicam à negociação de reversão ou ao double up.

As ordens são feitas quando as principais configurações da estratégia e os indicadores de confirmação atendem à situação do mercado. Quando o TrailMe! também é usado, deve terminar a trilha enquanto outras condições se encontram. Especialmente quando o TrailMe! é usado em conjunto com os indicadores de confirmação, faz sentido não definir os indicadores muito rigorosos.

| Parâmetro | Valor Padrão | Descrição |
| --- | --- | --- |
| `SMAPERIOD` | 50 | **Valores: numérico - representa um número de velas.** Esse parâmetro define os períodos de valor a serem solicitados da exchange para calcular os indicadores. Isso afeta todos os indicadores. Alguns indicadores oferecem sua própria configuração para a quantidade de períodos utilizados, sempre certifique-se de que ele SMAPERIOD esteja definido mais alto do que o número de períodos que outros indicadores exigem. Quando você quiser que os indicadores correspondam aos gráficos de troca da melhor forma possível, use o mesmo SMAPERIOD no Gunbot e na exchange. |
| `RSI_BUY_ENABLED` | false | **Valores: true ou false.** Definir isso como true garantirá que o Gunbot só comprará quando ambas as condições de compra da estratégia RSI_BUY_LEVEL forem atendidas. |
| `RSI_SELL_ENABLED` | false | **Valores: true ou false.** Definir isso como true garantirá que o Gunbot só venda quando ambas as condições de venda da estratégia RSI_SELL_LEVEL forem atendidas. |
| `RSI_BUY_LEVEL` | 30 | **Valores: numéricos, variando entre 0 e 100.** Defina isso para o nível de RSI para o qual você deseja permitir ordens de compra. Por exemplo: quando definido para 40, as ordens de compra só serão feitas quando o RSI chegar a 40 e depois cruzar 40 novamente. |
| `RSI_SELL_LEVEL` | 70 | **Valores: numéricos, variando entre 0 e 100.** Defina isso para o nível de RSI para o qual você deseja permitir ordens de venda. Por exemplo: quando definido como 60, as ordens de venda só serão colocadas quando o RSI chegar a 60 e depois passar para 60 novamente. |
| `RSI_LENGTH` | 14 | **valores: numérico, representa um número de períodos de velas.** Defina isso para o número de períodos de vela que você deseja usar para calcular o RSI.O RSI é calculado usando os preços de fechamento do período de RSI_LENGTH - 1 velas anteriores e o último preço. |
| `STOCH_ENABLED` | false | **Valores: true ou false.** Definir isso como true garantirá que o Gunbot trate somente quando ambas as condições de compra da estratégia e STOCH_BUY_LEVEL / STOCH_SELL_LEVEL forem atendidas. |
| `STOCH_BUY_LEVEL` | 20 | **Valores: numéricos, variando entre 0 e 100.** Defina isso para o nível estocástico máximo para o qual você deseja permitir ordens de compra. Um sinal de compra ocorre quando ambos Stoch% K e% D estão abaixo do nível de compra definido, adicionalmente% K deve ultrapassar% D. Quando definido para 30, as ordens de compra só serão colocadas quando o Estocástico estiver entre 0 e 30. |
| `STOCH_SELL_LEVEL` | 80 | **Valores: numéricos, variando entre 0 e 100.** Defina isso para o nível estocástico mínimo no qual você deseja permitir ordens de venda. Um sinal de venda ocorre quando ambos Stoch% K e% D estão acima do nível de venda definido, adicionalmente,% K deve atravessar% D. Quando definido como 70, as ordens de venda só serão colocadas quando o Estocástico estiver entre 70 e 100. |
| `STOCH_K` | 14 | **Valores: numérico, representa um número de períodos.** O número de períodos usados ​​para calcular o Estocástico% K. |
| `SLOW_STOCH_K` | 3 | **valores: numérico, representa um número de períodos.** O número de períodos usados ​​para calcular o Slow Stochastic% K. |
| `STOCH_D` | 3 | **Valores: numérico, representa um número de períodos.** O número de períodos usados ​​para calcular o Estocástico% D. |

