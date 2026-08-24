# Camada de Dados (Room Database)

A camada de dados é responsável pela persistência local das credenciais salvas no dispositivo.

📄 Componentes Principais

# 1. Entity (PasswordEntity.kt)

Representa a tabela do banco de dados SQLite.

@Entity(tableName = "passwords")
data class PasswordEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val username: String,
    val passwordText: String, // Texto puro (Plain Text)
    val notes: String? = null
)

Define as operações de acesso aos dados com chamadas suspendíveis e reativas via Flow.

@Dao
interface PasswordDao {
    @Query("SELECT * FROM passwords ORDER BY title ASC")
    fun getAllPasswords(): Flow<List<PasswordEntity>>

    @Query("SELECT * FROM passwords WHERE id = :id")
    suspend fun getPasswordById(id: Long): PasswordEntity?

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertPassword(password: PasswordEntity)

    @Update
    suspend fun updatePassword(password: PasswordEntity)

    @Delete
    suspend fun deletePassword(password: PasswordEntity)
}


<img width="590" height="499" alt="Imagem SQLite " src="https://github.com/user-attachments/assets/e6ab5607-49b4-4ab0-a8f4-9516d27f149a" />





3. Database (AppDatabase.kt) & Repository (PasswordRepository.kt)

O AppDatabase gerencia o SQLite e o PasswordRepository centraliza o fornecimento de dados para a camada de apresentação.