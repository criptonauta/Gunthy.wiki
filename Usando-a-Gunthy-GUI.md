# Começando com a Gunthy GUI

A nova interface do usuário introduz uma nova maneira de lidar com estratégias e pares: agora você pode salvar predefinições de suas configurações para que elas sejam executadas a qualquer momento (chamadas 'configurações'). Familiarize-se com os conceitos básicos.

>Use somente a função de importação para importar arquivos config.js da mesma versão do Gunbot!


***


1. **Crie uma senha para sua Gunthy GUI.** Ao abrir o Gunthy GUI pela primeira vez, você precisa configurar uma senha primeiro. Lembre-se disso.

![](https://user-images.githubusercontent.com/2372008/39117089-62947ba8-46e6-11e8-9d88-dae33a2420a2.png)

***

2. **Adicione sua chave e segredo da API da exchange.** Você só precisa fazer isso uma vez. Isso é essencial para o Gunbot poder negociar.

   A primeira chave que você insere para uma exchange é a sua chave mestra, você não precisa adicionar uma segunda chave se quiser negociar usando a chave mestra. Veja Configurando o Gunbot para mais informações sobre gerenciamento de chaves. 

![](https://user-images.githubusercontent.com/2372008/39117125-7b8bec22-46e6-11e8-8a60-802f40f44c6a.png)

***

3. **Configure suas estratégias de negociação.** Edite todas as suas configurações de estratégia em uma única página.

![](https://user-images.githubusercontent.com/2372008/39117138-8d925b4a-46e6-11e8-9525-41bdc0f9bf5c.png)

***

4. **Crie uma configuração e salve-a.** É aqui que você seleciona seus pares de negociação e define estratégias.
![](https://user-images.githubusercontent.com/2372008/39117166-a00f564c-46e6-11e8-9f32-2c69f43b9977.png)

   **Adicionando substituições (overrides)**. Se você quiser substituir as configurações de um único par, faça isso também na página de configuração de edição.

![](https://user-images.githubusercontent.com/2372008/32993701-2b77d718-cd5c-11e7-9c5a-833a0b329974.gif)

***

5. **Visualize sua configuração e execute o Gunbot no painel.** Use a função de visualização para checar sua configuração antes de ativá-la. Quando tudo parecer bem, execute o Gunbot diretamente do painel.

_Você pode ter várias configurações diferentes e executá-las todas ao mesmo tempo. Você poderia, por exemplo, ter duas configurações para diferentes exchanges._

_Se você fez alguma alteração em uma estratégia ou configuração, poderá aplicá-las a uma configuração em execução no painel._

![](https://user-images.githubusercontent.com/2372008/39117176-a9018a2c-46e6-11e8-8128-102c9de6c909.png)

Se você esquecer a senha da Gunthy GUI, remova o arquivo `db.sqlite` para criar um novo. Você perderá suas configurações fazendo isso.