# ⚠️ Vulnerabilidade do Texto Limpo (Plain Text)

Por ser um aplicativo estritamente didático, os dados de usuários e senhas são armazenados em texto limpo. Isso significa que qualquer 

processo com acesso root ao sistema de arquivos do dispositivo consegue ler o arquivo de banco de dados SQLite sem barreiras.

# 🛡️ Requisitos para Aplicação em Produção

Caso o aplicativo fosse disponibilizado para uso comercial ou pessoal, as seguintes camadas de segurança precisariam ser implementadas:

SQLCipher: Criptografia completa da base de dados do Room em repouso.

EncryptedSharedPreferences: Armazenamento seguro de chaves de acesso.

Android KeyStore System: Armazenamento de chaves criptográficas em hardware dedicado (Keystore/TEE).

BiometricPrompt API: Autenticação biométrica (Digital ou Reconhecimento Facial) para desbloqueio do app.