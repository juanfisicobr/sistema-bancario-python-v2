# Otimizando o Sistema Bancário com Funções Python

**Bootcamp:** Suzano - Python Developer #2 — Desafio de Projeto ([DIO](https://www.dio.me/))

O objetivo desta evolução do sistema bancário foi modularizar as operações existentes em funções com regras específicas de passagem de argumentos (*positional-only* e *keyword-only*), além de implementar o cadastro de clientes (usuários) e a abertura e listagem de contas correntes vinculadas por CPF.

---

## Funcionalidades e Regras Implementadas

| Operação | Função | Regra de Argumentos / Detalhes |
| :--- | :--- | :--- |
| **Depositar** (`[d]`) | `depositar(saldo, valor, extrato, /)` | Recebe argumentos **apenas por posição** (*positional-only*) e retorna `saldo` e `extrato` atualizados. |
| **Sacar** (`[s]`) | `sacar(*, saldo, valor, extrato, limite, numero_saques, limite_saques)` | Recebe argumentos **apenas por nome** (*keyword-only*), valida saldo, limite por saque (R$ 500,00) e limite diário (3 saques). |
| **Extrato** (`[e]`) | `exibir_extrato(saldo, /, *, extrato)` | Recebe `saldo` **por posição** e `extrato` **por nome**, exibindo todas as movimentações e o saldo atual. |
| **Novo Usuário** (`[nu]`) | `criar_usuario(usuarios)` | Armazena `nome`, `data_nascimento`, `cpf` (apenas dígitos) e `endereco`, impedindo CPFs duplicados. |
| **Nova Conta** (`[nc]`) | `criar_conta(agencia, numero_conta, usuarios)` | Vincula a conta ao cliente filtrando pelo CPF, com agência fixa `"0001"` e número sequencial iniciando em `1`. |
| **Listar Contas** (`[lc]`) | `listar_contas(contas)` | Exibe agência, número da conta corrente (`C/C`) e nome do titular de todas as contas cadastradas. |

---

## Demonstração do Sistema

### 1. Cadastro de Novo Usuário (`[nu]`)
![Novo usuário](./img/novo%20usuario.png)

### 2. Criação de Nova Conta Corrente (`[nc]`)
![Nova conta](./img/nova%20conta.png)

### 3. Listagem de Contas (`[lc]`)
![Lista de contas](./img/lista%20de%20contas.png)

### 4. Depósito (`[d]`)
![Depósito](./img/depósito.png)

### 5. Saque (`[s]`)
![Saque](./img/saque.png)

### 6. Extrato (`[e]`)
![Extrato](./img/extrato.png)

---

## Estrutura do Projeto

```text
├── desafio.py               # Código-fonte do sistema bancário v2
├── README.md                # Documentação do projeto
└── img/                     # Capturas de tela da execução
    ├── depósito.png
    ├── extrato.png
    ├── lista de contas.png
    ├── nova conta.png
    ├── novo usuario.png
    └── saque.png
```

---

## Como Executar

1. Certifique-se de ter o **Python 3.8+** instalado.
2. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/juanfisicobr/sistema-bancario-python-v2.git
   cd <NOME_DA_PASTA>
   ```
3. Execute o script no terminal:
   ```bash
   python desafio.py
   ```
