CASO DE TESTE 1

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

CASO DE TESTE 2

## Caso de Teste: Acesso aos livros exige autenticação

| Campo | Descrição |
|-------|------------|
| **ID** | CT-002 |
| **Título** | Acesso aos livros exige autenticação |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN02 |

### Pré-Condições
- Nenhum token fornecido.  
- Somente leitores autenticados conseguem acessar o catálogo.

---

### Passos do Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | GET `/api/books` sem token | Mensagem **“Token não fornecido”** (401) |
| 2 | Tentar listar livros sem autenticação | Mensagem **“Token não fornecido”** (401) |

---

### Pós-Condições
- Mensagem de **“Token não fornecido. Acesso negado.”**

CASO DE TESTE 3 

## Caso de Teste: Avaliação do livro limitada a 1-5 estrelas

| Campo | Descrição |
|-------|------------|
| **ID** | CT-003 |
| **Título** | Avaliação do livro limitada a 1-5 estrelas |
| **Prioridade** | Baixa |
| **Rastreabilidade** | RN02 |

### Pré-Condições
- Leitor cadastrado e autenticado.  
- Só é possível avaliar um livro com valores de 1 a 5.

---

### Passos do Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Login realizado | Catálogo de livros exibido |
| 2 | Informar valor ao livro: tentar adicionar rating = 6 | Mensagem de erro **400 – Dados inválidos** |
| 3 | Mensagem de erro | Exibida mensagem de erro conforme validação de faixa de nota |

---

### Pós-Condições
- Só é possível realizar avaliação com nota de **1 a 5**.

CASO DE TESTE 4 

## Caso de Teste: Status do livro deve ser válido

| Campo | Descrição |
|-------|------------|
| **ID** | CT-004 |
| **Título** | Status do livro deve ser válido |
| **Prioridade** | Alta |
| **Rastreabilidade** | RN04 |

### Pré-Condições
- Leitor autenticado.  
- Garantir que só é aceito status **“em andamento”**, **“finalizado”** e **“na fila”**.

---

### Passos do Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | Selecionar ID do livro | Opção de status exibida |
| 2 | Tentar adicionar status não aceito (exemplo: “estou lendo”) | **Dados inválidos (400)** – mensagem de status inválido |

---

### Pós-Condições
- Apenas os status **“em andamento”**, **“finalizado”** e **“na fila”** são aceitos conforme definição.

CASO DE TESTE 5

## Caso de Teste: Atualização do livro

| Campo | Descrição |
|-------|------------|
| **ID** | CT-005 |
| **Título** | Atualização do livro |
| **Prioridade** | Média |
| **Rastreabilidade** | RN05 |

### Pré-Condições
- Leitor cadastrado, já autenticado e com livro já cadastrado.  
- Um leitor pode atualizar um campo do livro a qualquer momento.

---

### Passos do Teste

| Passo | Ação | Resultado Esperado |
|-------|------|--------------------|
| 1 | PUT `/api/books/{id}` | Livro atualizado (**200**) |
| 2 | Procurar livro não cadastrado | Livro não encontrado (**404**) |

---

### Pós-Condições
- Um leitor pode atualizar um campo do livro a qualquer momento.

