# Instalação do Gunbot no Linux

>Vá para a página de download e obtenha o Gunbot: [https://github.com/GuntharDeNiro/BTCT/releases](https://github.com/GuntharDeNiro/BTCT/releases)
>
>Requisitos como node.js e pm2 são fornecidos com o Gunbot, você não precisa instalá-los.

1. Descompacte o arquivo .zip de liberação em uma nova pasta e vá para ela. Então, a partir de uma janela de terminal, certifique-se de que ambos Gunbot e Gunthy GUI sejam executáveis:

   `chmod +x gunthy-linx64 gunthy-gui`

2. Comece a executar o Gunthy GUI com o seguinte comando. Mantenha esta janela do terminal aberta.

   `./gunthy-gui`

3. Abra `localhost:5000` em um navegador no mesmo sistema. (navegadores modernos recomendados, de preferência Chrome ou Firefox)

>Dependendo das configurações do sistema, talvez seja necessário adicionar uma regra de firewall para permitir o tráfego de entrada e saída na porta TCP 5000.

Se você não quiser usar o Gunthy GUI, você pode começar a rodar o Gunbot Core com:

`./gunthy-linx64`