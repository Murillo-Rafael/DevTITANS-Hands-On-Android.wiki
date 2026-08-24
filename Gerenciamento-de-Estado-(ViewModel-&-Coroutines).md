# ⚡ Estrutura do UiState

Para representar o estado da interface gráfica de forma determinística, utiliza-se uma classe selada de estado:

sealed interface PasswordUiState {
    object Loading : PasswordUiState
    data class Success(val passwords: List<PasswordEntity>) : PasswordUiState
    data class Error(val message: String) : PasswordUiState
}



⚙️ Responsabilidades do ViewModel (PasswordViewModel.kt)

Expõe o estado da interface como um StateFlow<PasswordUiState>.

Executa operações de leitura e gravação no banco dentro do escopo viewModelScope.

Mantém o estado da tela preservado mesmo durante rotação de tela ou trocas de contexto.

8. Wiki — Roteiro de Implementação e Tarefas

# 📋 Etapas do Desenvolvimento

Fase 1: Interface & Banco de Dados

$$x$$

 Configurar o banco de dados Room (Entity, DAO e Database).

$$x$$

 Desenhar a estrutura de navegação com NavHost.

$$x$$

 Construir os componentes visuais reutilizáveis (Card, TextField, Dialogs).

$$x$$

 Criar as telas PasswordListScreen, PasswordFormScreen e PasswordDetailScreen.

Fase 2: Regras de Negócio & Integração

$$x$$

 Desenvolver os ViewModels e mapear as ações do usuário.

$$x$$

 Conectar o repositório do Room com o StateFlow do ViewModel.

$$x$$

 Implementar funções CRUD completas (Inserir, Listar, Atualizar e Deletar).

$$x$$

 Adicionar tratamentos de erro e estados de carregamento.
