# Uso avançado do Gunbot
Graças ao feedback da comunidade, o Gunbot é extensível com ferramentas de muitos desenvolvedores de terceiros.

Tais ferramentas normalmente irão interagir com o Gunbot através de websockets, ou fornecendo um config.js para o Gunbot carregar. Quando o config.js está sendo sobrescrito, o Gunbot selecionará automaticamente as alterações, sem reiniciar o Gunbot manualmente.

Você também pode executar várias instâncias do Gunbot na mesma máquina. A automação da execução de instâncias do Gunbot pode ser feita com pm2.

Confira a lista crescente de recursos da comunidade para Gunbot

## Carregar config.js externo
Você pode carregar o config.js a partir de um URL iniciando o Gunbot manualmente e definir o local externo em um parâmetro extra.

Exemplo:
./gunthy-linx64 config = https://gunthy.org/config.js

## Alterar a porta do Gunthy GUI
Por padrão, o Gunthy GUI funciona na porta 5000, mas você pode alterar isso para qualquer porta que desejar, abrindo o prompt de comando na sua pasta Gunbot e seguindo estas etapas:

**Windows:**

>set PORT=9000
>
>gunthy-gui.exe

**Linux:**

>PORT=9000 ./gunthy-gui-linx64

**Mac:**

>PORT=9000 ./gunthy-gui-mac

**ARM:**

>PORT=9000 ./gunthy-gui-arm