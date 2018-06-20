# Exemplo de uso de configurações para negociação em diferentes condições de mercado

>**Cuidado:** este é um exemplo, não um conselho comercial sério. Sempre verifique se você concorda com as configurações usadas antes de colocá-las em uso para você.

Com as configurações, você pode salvar um conjunto de pares para fazer trades e sua estratégia de negociação como predefinições para executar o Gunbot. Você pode usar isso para alternar facilmente entre as configurações, bem como para alterar a forma como o Gunbot negocia quando você percebe que as condições do mercado mudam.

Neste artigo, você lerá sobre um exemplo de como criar configurações para negociação em diferentes condições de mercado.

# Condições de mercado

Vamos supor que temos três condições de mercado diferentes para criar configurações para:

Os preços estão indo para a lua, em todo o mercado. (vamos chamar isso de configuração "Super bullish")

Os preços são meio planos, há flutuações, mas nada está indo para baixo ou para cima. (vamos chamar isso de configurações "Sideways")

Os preços estão caindo e rápido, em todo o mercado. (vamos chamar isso de configuração "Super Bearish")

# Estratégias
Para lidar com essas condições de mercado, usaremos duas estratégias diferentes e uma substituição.

| Variação | Estratégia | Lógica |
| --- | --- | --- |
| **Super Bullish** | Rápido, agressivo `stepgain` | O mercado é ótimo, vamos comprar em pequenas quedas de preços em tendências rápidas e vender por ganhos moderados a grandes. |
| **Sideways** | Mais lento, conservador `bbstepgain` | O mercado é meio neutro, vamos ser mais cautelosos e só comprar baixo na Banda Bollinger inferior, vender por ganhos moderados a grandes. |
| **Super Bearish** | Mais lento, venda apenas com `bbstepgain` + `BUY_ENABLED` no override | O mercado é um desastre total. Vamos apenas vender nossos ativos assim que o lucro for atingido. Não compre novamente até que o mercado melhore e outra configuração seja ativada. |

Então, vamos configurar essas estratégias. Vá para Strategies na Gunthy GUI e configure-as conforme mostrado na figura abaixo.

![](https://user-images.githubusercontent.com/2372008/32149952-5ee24274-bd0c-11e7-8d24-81e5ac1ab4f4.png)

## Criar configurações
Agora é hora de criar três configurações para trabalhar com essas estratégias. Vá para `+New Setup`, nomeie `Super Bullish` e adicione seus pares `stepgain` como estratégia. Salve isso.

![](https://user-images.githubusercontent.com/2372008/32149956-5fc94ae8-bd0c-11e7-9766-f728e7f14e00.png)

Para a segunda configuração, crie uma nova e adicione os mesmos pares, agora escolhendo `bbstepgain` como estratégia a ser usada. Salve isso.

![](https://user-images.githubusercontent.com/2372008/32149958-60803532-bd0c-11e7-8def-d8de5e79bb15.png)

Para criar sua configuração para condições de baixa, nomeie uma nova `Super Bearish`, adicione os mesmos pares novamente `bbstepgain` como estratégia. Além disso, anexe uma substituição a para definir `BUY_ENABLED` como falso e certifique-se de que, quando você tiver essa configuração em execução, nenhum pedido de compra será feito.

![](https://user-images.githubusercontent.com/2372008/32149962-6157d618-bd0c-11e7-811d-44147f2026ec.png)
![](https://user-images.githubusercontent.com/2372008/32149955-5f89230a-bd0c-11e7-89b9-9281c1d5432c.png)

## Escolha sua configuração e execute o Gunbot
Vá para o painel, escolha a configuração que você deseja executar. Clique _Run Gunbot_ para iniciar o Gunbot.

Toda vez que você perceber que as condições do mercado mudaram e você precisa rodar o Gunbot com outra configuração, simplesmente pare a configuração em execução no painel e execute outra.

![](https://user-images.githubusercontent.com/2372008/32149957-60289e76-bd0c-11e7-8432-c53530a20e1e.png)