## Caso de Teste: Cadastro de livro não permite duplicidade

| Campo | Descrição |
|-------|------------|
| **ID** | CT-001 |
| **Título** | Cadastro de livro não permite duplicidade |
| **Prioridade** | Média |
| **Rastreabilidade** | RN01 |

### Pré-Condições
- Leitor cadastrado e autenticado.  
- Garantir que não é possível cadastrar dois livros com mesmo título e autor para o mesmo leitor.

---

### Passos do Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Adicionar livro 1 | Livro 1 adicionado (**201**) |
| 2 | Tentar adicionar livro 2 com mesmo título do livro 1 | Dados inválidos (**400**), mensagem de erro de duplicidade |

---

### Pós-Condições
- Leitor continua cadastrado e autenticado para acesso ao catálogo.