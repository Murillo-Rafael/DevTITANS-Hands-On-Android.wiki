# # 🛠️ Hands-On Module — PlainText App

Esta página descreve o módulo prático de desenvolvimento do **PlainText App**, detalhando a implementação passo a passo e os exercícios práticos aplicados durante o treinamento **DevTITANS Hands-On Android**.

---

## 🎯 1. Objetivos Práticos do Módulo

O módulo Hands-On foca no aprendizado guiado e na construção incremental de um gerenciador de senhas funcional:

* **Construção de Telas Nativas**: Implementação de telas de login, listagem e cadastro de credenciais utilizando **Jetpack Compose**.
* **Persistência Local**: Configuração de tabelas e consultas no **Room Database** (Entities, DAOs e Database Instance).
* **Fluxos Reativos**: Manipulação de dados em tempo real utilizando **Kotlin Coroutines** e **StateFlow**.
* **Manipulação de Credenciais**: Implementação de mecanismos práticos de ocultação (masking) e cópia de senhas para a área de transferência (*ClipboardManager*).

---

## 💻 2. Estrutura do Projeto Prático

O código do módulo está organizado em pacotes modulares segundo as boas práticas do Android Jetpack:

```text
com.devtitans.plaintext/
├── data/
│   ├── dao/             # PasswordDao.kt (Interfaces de acesso ao banco)
│   ├── entity/          # PasswordEntity.kt (Tabela de senhas)
│   └── AppDatabase.kt   # Instância do Room Database
├── repository/
│   └── PasswordRepository.kt # Camada de mediação de dados
├── ui/
│   ├── components/      # Componentes reutilizáveis de UI
│   ├── screens/         # Home, AddEdit, e PasswordDetail Screens
│   └── theme/           # Material 3 Design Tokens (Color, Type, Theme)
└── viewmodel/
    └── VaultViewModel.kt # Gestão de estado da interface