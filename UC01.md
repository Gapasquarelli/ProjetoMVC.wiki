## Cadastrar Cliente

| Tipo              | Descrição                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **Identificador** | UC001                                                                     |
| **Ator**          | Operador, Administrador                                                   |
| **Sumário**       | Processo pelo qual um operador ou administrador cadastra um novo cliente no sistema |
| **Complexidade**  | Baixa                                                                     |
| **Pré-Condição**  | O operador ou administrador deve estar autenticado no sistema             |
| **Pós-Condição**  | O sistema deve armazenar os dados do cliente no banco de dados            |
| **Ponto de Inclusão** | UC005 Autenticação                                                    |
| **Ponto de Extensão** | UC003 Efetuar Venda                                                   |

**Fluxo Principal**

1. O operador ou administrador acessa a tela de cadastro de clientes.
2. O operador ou administrador preenche o formulário de cadastro.
3. O operador ou administrador clica no botão "Salvar".
4. O sistema valida as informações inseridas.
5. O sistema salva as informações no banco de dados e exibe uma mensagem de sucesso.

**Fluxo Alternativo**

- **4b.** As informações inseridas estão incorretas.
  - **4b.1** O operador ou administrador corrige as informações.
  - **4b.2** Retorna ao passo 3.
- **4c.** O cliente já está cadastrado.
  - **4c.1** O sistema notifica que o cliente já está cadastrado.
