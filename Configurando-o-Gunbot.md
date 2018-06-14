# Configurando o Gunbot

>**Importante:** você não precisa editar o config.js manualmente quando estiver usando o Gunthy GUI. Todas as configurações descritas nesta página podem ser alteradas a partir da GUI.

Todas as configurações do Gunbot são feitas em um único nome de arquivo “config.js”. É aqui que você configura as chaves da API do Exchange, adiciona pares e define suas estratégias. Quando o arquivo de configuração é sobrescrito enquanto o Gunbot está sendo executado, as configurações alteradas serão carregadas automaticamente. Abaixo você encontrará explicações detalhadas de todas as opções no arquivo de configuração.

Certifique-se de que nenhum parâmetro seja removido ao configurá-lo. Certifique-se de que a formatação JSON permaneça intacta. Teste para erros de sintaxe em [https://jsonlint.com](https://jsonlint.com), _sempre remova suas chaves de API antes de testar!_

>**Conteúdo:**
>
> 1. [Bot](https://github.com/criptonauta/Gunthy/wiki/Configurando-o-Gunbot#configura%C3%A7%C3%B5es-de-bot)
> 2. Telegram
> 3. TradingView
> 4. Ouvinte IMAP
> 5. WebSockets
> 6. Exchanges
> 7. Pares
> 8. Estratégias

## Configurações de bot
Essas configurações definem o comportamento principal do Gunbot.

Recomenda-se usar os valores padrão, a menos que você saiba o que está fazendo.

| Parâmetro | Valor padrão | Descrição |
| --- | --- | --- |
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
 
 
