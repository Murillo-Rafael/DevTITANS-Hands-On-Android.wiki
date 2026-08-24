
# 🎨 Design System e Estilização

A interface utiliza o Material Design 3, aproveitando esquemas de cores adaptativos e tipografia padronizada em ui/theme/.

📺 Telas do UI e Navegação (Compose & Material 3)Aplicativo


PasswordListScreen: Exibe a lista de senhas cadastradas através de um LazyColumn, permitindo filtrar e navegar para os detalhes ou formulário.


PasswordDetailScreen: Apresenta as informações completas do registro selecionado (com opção de cópia e exclusão).


PasswordFormScreen: Formulário reutilizável para Criação e Edição de credenciais.


# 🧭 Navegação (AppNavigation.kt)

As rotas são tratadas via NavHost com argumentos tipados:

sealed class Screen(val route: String) {
   
 object List : Screen("password_list")

    object Form : Screen("password_form?passwordId={passwordId}") {

        fun createRoute(passwordId: Long? = null) = "password_form?passwordId=${passwordId ?: -1L}"

    }

    object Detail : Screen("password_detail/{passwordId}") {

        fun createRoute(passwordId: Long) = "password_detail/$passwordId"

    }

}

