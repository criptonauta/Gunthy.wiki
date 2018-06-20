# Instalação do Gunbot no Mac OSX

>Vá para a página de download e obtenha o Gunbot: [https://github.com/GuntharDeNiro/BTCT/releases](https://github.com/GuntharDeNiro/BTCT/releases).
>
> Requisitos como node.js e pm2 são fornecidos com o Gunbot, você não precisa instalá-los.

1. Descompacte o arquivo .zip de liberação em uma nova pasta. Então, a partir de uma janela de terminal, certifique-se de que ambos Gunbot e Gunthy GUI sejam executáveis:

   `chmod +x gunthy-macos gunthy-gui`

2. Comece a executar o Gunthy GUI com o seguinte comando. Mantenha esta janela do terminal aberta.

   `./gunthy-gui`

3. Abra `localhost:5000` em um navegador no mesmo sistema. (navegadores modernos recomendados, de preferência Chrome ou Firefox)

Detalhes

> Dependendo das configurações do sistema, talvez seja necessário adicionar uma regra de firewall para permitir o tráfego de entrada e saída na porta TCP 5000.

Se você não quiser usar o Gunthy GUI, você pode começar a rodar o Gunbot Core com:

`./gunthy-macos`

Ter problemas? Reinicie seu mac e tente as etapas exatas novamente. Vá para [Solução de problemas](https://github.com/criptonauta/Gunthy/wiki/Solu%C3%A7%C3%A3o-de-problemas) se seus problemas persistirem.

## Vídeo de Instalação
![](https://user-images.githubusercontent.com/2372008/34313103-28a55d5e-e769-11e7-9be1-5ac2872c1d1f.gif)