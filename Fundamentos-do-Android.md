# # 📱 Fundamentos do Android — PlainText App

Esta página resume os principais conceitos do Android Nativo aplicados na construção do **PlainText App**, um gerenciador de senhas didático desenvolvido no programa **DevTITANS Hands-On Android**.

---

## 🏗️ 1. Componentes Básicos do Android

| Componente | Função no PlainText App | Exemplo de Uso |
| :--- | :--- | :--- |
| **Activity** | Ponto de entrada da interface do usuário | `MainActivity`: hospeda o fluxo principal do aplicativo |
| **ViewModel** | Mantém e gerencia o estado da UI durante mudanças de configuração | `VaultViewModel`: gerencia a lista de senhas e estados de busca |
| **Room Database** | Abstração do SQLite para persistência local | `AppDatabase`: armazena as senhas criptografadas localmente |
| **Repository** | Mediador entre a fonte de dados (Room) e a camada de apresentação (ViewModel) | `PasswordRepository`: centraliza as operações de CRUD |

---

## 🔄 2. Ciclo de Vida da Activity

No desenvolvimento moderno com **Jetpack Compose**, a `MainActivity` serve como container único (Single Activity Architecture):

1. **`onCreate()`**: Inicializa as dependências, o banco de dados e define a árvore de UI com `setContent { }`.
2. **`onStart()` / `onResume()`**: A interface fica visível e pronta para interação do usuário.
3. **`onPause()` / `onStop()`**: Salva estados temporários ou encerra escopos não essenciais.
4. **`onDestroy()`**: Libera recursos mantidos pela Activity.

---

## 🎨 3. Arquitetura da Aplicação (MVVM)

O aplicativo adota o padrão **MVVM (Model-View-ViewModel)** recomendado pelo Google: