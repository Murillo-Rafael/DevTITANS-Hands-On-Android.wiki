## 🔐PlainText App — Documentação Oficial

### 📱Sobre o Projeto
Documentação das atividades desenvolvidas no projeto PlainText App, um gerenciador de senhas simples e didático desenvolvido no âmbito do programa DevTITANS Hands-On Android. O projeto tem como objetivo proporcionar uma experiência prática de desenvolvimento, permitindo aplicar e consolidar conceitos, boas práticas e ferramentas relacionadas ao desenvolvimento Android nativo moderno.


## Resumo:
Durante o desenvolvimento do app PlainText, implementamos o fluxo principal do aplicativo, passando pela tela de login, navegação, listagem de senhas, cadastro/edição e preferências do usuário.
<p align="center">
  <img
    src="https://github.com/Murillo-Rafael/DevTITANS-Hands-On-Android/raw/master/assets/TelaLoginPreview.jpeg"
    alt="Tela de Login"
    width="700"
  />
  <br>
  <em>Figura 1 — Tela de Login e Preview no AVD</em>
</p>

Criamos a tela de login em Jetpack Compose usando Scaffold, Column, Row, campos de texto, checkbox e botão de entrada. Também adicionamos Preview para facilitar a visualização da interface sem depender do emulador. A tela foi integrada ao PreferencesViewModel para validar login e senha e exibir mensagem de erro quando as credenciais forem inválidas.
<p align="center">
  <img
    src="https://github.com/Murillo-Rafael/DevTITANS-Hands-On-Android/raw/master/assets/TelaLogin.gif"
    alt="Tela de Login"
    width="700"
  />
  <br>
  <em>Figura 2 — Tela de Login</em>
</p>

Em seguida, implementamos a navegação do app com destinos no Screen e funções no AppState. Foram adicionadas rotas para Login, List, EditList e Preferences, permitindo navegar entre login, lista de senhas, tela de adicionar/editar senha e configurações.

Também criamos a tela de listagem de senhas usando Scaffold, LazyColumn, AddButton e ListItem. A lista passou a exibir os dados vindos do ListViewModel, permitindo abrir a tela de edição ao selecionar um item ou abrir a tela de cadastro ao clicar no botão de adicionar.

<p align="center">
  <img
    src="https://github.com/Murillo-Rafael/DevTITANS-Hands-On-Android/raw/master/assets/AdicionarNovaSenha.gif"
    alt="Tela de Adicionar Senha"
    width="700"
  />
  <br>
 <em>Figura 3 — Tela de Adicionar Senha</em>
</p>

Para persistência, criamos a estrutura do banco com Room. Foram implementados a entidade Password, o DAO PasswordDao, o repositório PasswordDBStore/LocalPasswordDBStore e a injeção de dependências no DataDiModule. O ListViewModel foi atualizado para receber o PasswordDBStore, buscar a lista de senhas do banco e salvar novos registros.

Na tela de adicionar/editar senha, implementamos os campos de nome, usuário, senha e notas usando EditInput. A tela identifica se está criando uma nova senha ou editando uma existente, muda o título conforme o caso e salva os dados ao clicar em Salvar. Também corrigimos o controle de IDs para evitar sobrescrever sempre o primeiro item ou criar duplicatas ao editar.
<p align="center">
  <img
    src="https://github.com/Murillo-Rafael/DevTITANS-Hands-On-Android/raw/master/assets/EditarSenha.gif"
    alt="Tela de Editar Senha"
    width="700"
  />
  <br>
  <em>Figura 4 — Tela de Editar Senha</em>
</p>

Por fim, implementamos a tela de Preferences e conectamos seus campos ao PreferencesViewModel. A tela permite configurar login, senha e a opção de preencher automaticamente as informações de login. Ajustamos o comportamento da checkbox na tela de login para salvar os dados digitados e refletir esses valores nas preferências. Também corrigimos o diálogo de entrada para carregar os valores atuais corretamente.

<p align="center">
  <img
    src="https://github.com/Murillo-Rafael/DevTITANS-Hands-On-Android/raw/master/assets/Preferencias.gif"
    alt="Tela de Preferências"
    width="700"
  />
  <br>
  <em>Figura 5 — Tela de Preferencias</em>
</p>



