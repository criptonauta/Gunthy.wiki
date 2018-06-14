# Configurando o Gunbot

>**Importante:** você não precisa editar o config.js manualmente quando estiver usando o Gunthy GUI. Todas as configurações descritas nesta página podem ser alteradas a partir da GUI.

Todas as configurações do Gunbot são feitas em um único nome de arquivo “config.js”. É aqui que você configura as chaves da API do Exchange, adiciona pares e define suas estratégias. Quando o arquivo de configuração é sobrescrito enquanto o Gunbot está sendo executado, as configurações alteradas serão carregadas automaticamente. Abaixo você encontrará explicações detalhadas de todas as opções no arquivo de configuração.

Certifique-se de que nenhum parâmetro seja removido ao configurá-lo. Certifique-se de que a formatação JSON permaneça intacta. Teste para erros de sintaxe em [https://jsonlint.com](https://jsonlint.com), _sempre remova suas chaves de API antes de testar!_

>**Conteúdo:**
>
> 1. [Bot](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#configura%C3%A7%C3%B5es-de-bot)
> 2. [Telegram](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#configura%C3%A7%C3%B5es-de-telegrama-parte-da-se%C3%A7%C3%A3o-de-bot)
> 3. [TradingView](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#configura%C3%A7%C3%B5es-do-tradingview-parte-da-se%C3%A7%C3%A3o-do-bot)
> 4. [Ouvinte IMAP](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#configura%C3%A7%C3%B5es-do-ouvinte-imap-para-o-plugin-tradingview)
> 5. WebSockets
> 6. Exchanges
> 7. Pares
> 8. Estratégias

## Configurações de bot
Essas configurações definem o comportamento principal do Gunbot.

Recomenda-se usar os valores padrão, a menos que você saiba o que está fazendo.

| Parâmetro | Valor padrão | Descrição |
| :---: | :---: | --- |
| `debug` | false | **Valor: true ou false.** Usado para mostrar mensagens de depuração no bot, quando definido como true. Só use isso se você realmente precisar depurar alguma coisa. Ativar isso pode impedir que pedidos sejam feitos. |
|`BOT_DELAY`| 1 | **Valor: numérico - representa um valor multiplicador usado na fórmula para atrasar o bot.** O bot atrasará o processamento de um novo par por uma quantidade aleatória de milissegundos. _Fórmula: valor aleatório entre 200 e 400ms * `BOT_DELAY`._ Útil quando o Gunbot solicita dados mais rapidamente do que a API do Exchange permite. Como o atraso necessário depende da quantidade de pares e da velocidade que seu sistema precisa para alternar os pares, não há valores recomendados.|
|`BOT_CCLEAN`|2|**Valor: numérico - representa o tempo em horas.** Esse parâmetro força o cache do Gunbot a ser limpo, reiniciando o bot a cada x horas. Essa configuração não é acionada `TRADES_TIMEOUT`. _Apenas configure isso para um valor baixo quando seu bot realmente tiver problemas de não negociar após um longo período de uso._|
|`CANCEL_ORDERS_ENABLED`|true| **Valor: true ou false.** Quando definido como true, o bot removerá pedidos não cumpridos quando o preço tiver se afastado do preço de compra ou venda para pedidos não cumpridos. _Defina isso como falso se você trocar manualmente em pares que você também roda com o Gunbot_.|
|`CANCEL_ORDERS_CYCLE_CAP`| 1 | **Valor: numérico - representa um número de ciclos.** Define o número de ciclos a aguardar antes que o bot possa cancelar ordens abertas.|
|`RESERVE_PILE_UP`| false | **Valores: true ou false.** Quando definido como verdadeiro, os ganhos de negociação serão adicionados automaticamente à `FUNDS_RESERVE`.|
|`interval_ticker_update`| 25000 | **Valor: numérico - representa o tempo em milissegundos.** Esse parâmetro define em quantos milissegundos novos preços estão sendo extraídos da exchange para cada par (valor padrão de 25000 = 25 segundos). O valor padrão deve quase sempre ser bom o suficiente, apenas mude isso se você souber o que está fazendo. Defina isso para um valor menor se você quiser que o Gunbot recupere os preços mais rapidamente, por exemplo, enquanto você estiver interessado em seguir tendências mais curtas. Esse valor está relacionado a `period_storage_ticker`, já que define com que frequência novos preços estão sendo adicionados à matriz. |
|`period_storage_ticker`| 2000 | **Valor: numérico - representa um número.** Esse parâmetro define quantos dos preços recebidos da exchange estão sendo mantidos na matriz para calcular outros indicadores. É fundamental que você não defina esse valor como muito baixo, caso contrário, você não terá valores suficientes para funções como o trend watcher ou o cálculo de EMA local. Um novo preço é adicionado a este array toda vez que os tickers são atualizados, ou toda vez que um novo ciclo começa mais rápido que o tempo definido em `interval_ticker_update` - o último acontece somente se você executar poucos pares no seu bot. |
|`timeout_buy`| 60000 | **Valor: numérico - representa o tempo em milissegundos.** Este é um tempo limite interno que impede que o bot volte a comprar dentro do valor definido de milissegundos após a colocação de uma ordem de compra. |
| `timeout_sell` | 60000 | **Valor: numérico - representa o tempo em milissegundos.** Este é um tempo limite interno que impede que o bot volte a vender dentro do valor definido de milissegundos após a colocação de uma ordem de venda |
|`VERBOSE`| true | **Valor: true ou false.** Configurar isso para true levará a informações mais detalhadas sendo mostradas no console. |
|`WATCH_MODE`| false | **Valor: true ou false.** Quando definido como true, o Gunbot processará os pares configurados, mas não colocará ordens reais de compra ou venda. Bom para o teste. |
|`withdraw_address`|  | Defina um endereço de carteira BTC válido para ativar a retirada automática sempre que o limite for atingido.|
|`withdraw_threshold`| 0.5 | **Valor: numérico - representa uma quantidade de BTC.** Defina a quantidade de BTC a ser acumulada `RESERVE_PILE_UP` antes de uma retirada automática ser executada.|
|`BEST_CURRENCIES`| false | **Valor: true ou false.** Permitir sugestões de bons pares para negociar. Sugestões mostram nos seus registros do Gunbot e podem ser configuradas por `MINIMUM_VOLUME_GOOD_CURRENCY` e `MINIMUM_VARIATION_SUGGEST_TRADE`.|
|`MINIMUM_VOLUME_GOOD_CURRENCY`| 200 | **Valor: numérico - representa o volume de 24 horas na moeda base.** Define o limite do volume de negociação para sugestões de pares.|
|`MINIMUM_VARIATION_SUGGEST_TRADE`| 1 | **Valor: numérico - representa uma quantidade de BTC.** Define a variação mínima de 24 horas para sugestões de pares. A volatilidade é calculada pela distância do preço atual aos preços mais baixos e mais altos.|

## Configurações de Telegram (parte da seção de bot)
Quando você quiser que o Gunbot envie notificações do Telegram para cada negociação feita, é aqui que você configura isso. 

Etapas necessárias:

1. Fale com @botfather e salve o token de bot mostrado. Crie um novo bot com o comando /newbot e escolha um nome e nome de usuário para o seu bot.
2. Fale com @myidbot para ver seu ID de telegrama, salve-o.
3. Ative notificações de telegrama para o Gunbot e insira o token e o ID que você acabou de anotar.
4. Inicie um bate-papo com o nome de usuário que você escolheu para o seu bot e aperte o botão Iniciar.

| Parâmetro | Valor padrão | Descrição |
| :---: | :---: | --- |
|`TELEGRAM_ENABLED`| true | **Valor: true ou false.** Habilite isso para que o Gunbot envie notificações através do Telegram de todas as transações feitas.|
|`TELEGRAM_NICK`| Gunbot | **Valor: string.** Cada notificação de negociação começa com o apelido definido aqui. Use isso para verificar facilmente de qual instância do bot as notificações foram enviadas.|
|`TOKEN`| put_your_TOKEN_here | **Valor: string.**  O token do seu bot no Telegram. |
|`TG_TEST`| put_your_TELEGRAM_ID_here| **Valor: String.** O Telegram ID do seu bot.|

## Configurações do Tradingview (parte da seção do bot)

Estes são relevantes somente se você comprou o plugin Tradingview, apenas deixe-o nos valores padrão se você não estiver planejando usar o plugin.

| Parâmetro | Valor padrão | Descrição |
| :---: | :---: | --- |
|`TV_GAIN`|0.6| **Valor: numérico - representa uma porcentagem.** Defina um ganho mínimo em% que as negociações iniciadas pela Tradingview devem cumprir. Quando as ordens de venda estão sendo colocadas pela Tradingview que teriam um ganho menor do que esse valor, a Gunbot não fará o pedido. Use isso para evitar a venda com perda.|
|`TV_TRADING_LIMIT_BUY`| 0.001 | **Valor: numérico - representa um valor na moeda base.** Este valor define o limite de negociação para cada pedido de compra feito através do Tradingview. O valor padrão de 0.001 colocaria ordens máximas de 0.001 BTC quando usado em um par BTC_x.|
|`TV_TRADING_LIMIT_BUY_PYRAMID`| 0.001 | **Valor: numérico - representa um valor na moeda base.** Este valor define o limite de negociação para cada ordem de compra de pirâmide feita através do Tradingview. O valor padrão de 0.001 colocaria ordens máximas de 0.001 BTC quando usado em um par BTC_x.|
|`TV_PYRAMID`| true | **Valor: true ou false.** Definir esse valor como true ativa a venda em pirâmide, o valor para cada ordem de venda em pirâmide é definido por TV_TRADING_LIMIT_SELL. Piramidar é colocar o seu lucro gerado no trade no montante total a ser usado, aumentando, assim, o `TRADING_LIMIT` naquele par.|
|`PYRAMID_BUY`| true | **Valor: true ou false.** Definir esse valor como true permite a compra em pirâmide, o valor para cada ordem de compra da pirâmide é definido por `TV_TRADING_LIMIT_BUY_PYRAMID`.
|`TV_TRADING_LIMIT_SELL`| 0.001 | **Valor: numérico - representa um valor na moeda base.** Este valor define o limite de negociação para ordens de venda feitas através do Tradingview. O valor padrão de 0.001 colocaria ordens máximas de 0.001 BTC quando usado em um par BTC_x.|
|`TV_PROTECTION| true | **Valor: true ou false.** Quando definido como true, o Gunbot verificará se existe um lucro global antes de vender, conforme especificado em `TV_GAIN`. Quando definido como false, o Gunbot executará todo o TradingView sem interferir em sua estratégia personalizada. |
|`TV_STOPLOSS_PERCENTAGE`| 60 | **Valor: numérico - representa uma porcentagem.** Porcentagem abaixo do preço médio de compra pelo qual um sinal de venda deve substituir TV_PROTECTION e vendê-lo de uma forma stop-loss.|
|`TV_TRADING_LIMIT_CAP`| 0.9 | **Valores: numérico - representa um valor na moeda base.** A quantidade máxima de moeda base a ser investida em um par.|
|`RETRY_TV_ORDER`| false | **Valor: true ou false.** Ative isso quando tiver problemas ao receber vários alertas. O Gunbot repete os pedidos de processamento por 15 minutos até que o pedido expire.|
|`TV_TRADING_LIMIT_ALLIN`| false | **Valor: true ou false.** Quando definido como verdadeiro, cada pedido de compra usará todo o saldo da moeda base disponível.|
|`TV_MVTS`| 0.001 | **Valor: numérico - representa o valor total de uma participação de moedas na moeda base.** Define um limite para ordens de venda. Se você possui menos do que o valor definido, as ordens de venda não serão colocadas e o bot entrará no modo de compra novamente.|

## Configurações do ouvinte Imap (para o plugin Tradingview)
Estes são relevantes somente se você comprou o plugin Tradingview, apenas deixe-o nos valores padrão se você não estiver planejando usar o plugin.

| Parâmetro | Valor padrão | Descrição |
| :---: | :---: | --- |
