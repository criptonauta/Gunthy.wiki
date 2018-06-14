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