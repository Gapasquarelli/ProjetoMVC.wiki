## Efetuar Venda

| Tipo              | Descrição                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **Identificador** | UC003                                                                     |
| **Ator**          | Operador                                                                  |
| **Sumário**       | Processo pelo qual um operador registra uma venda no sistema              |
| **Complexidade**  | Média                                                                     |
| **Pré-Condição**  | O operador deve estar autenticado no sistema                              |
| **Pós-Condição**  | O sistema deve armazenar os dados da venda no banco de dados              |
| **Ponto de Inclusão** | UC005 Autenticação                                                    |
| **Ponto de Extensão** | UC001 Cadastrar Cliente                                               |

**Fluxo Principal**

1. O operador acessa a tela de efetuar venda.
2. O operador seleciona o cliente.
3. O operador adiciona os produtos à venda.
4. O operador clica no botão "Concluir Venda".
5. O sistema valida as informações inseridas.
6. O sistema salva as informações no banco de dados e exibe uma mensagem de sucesso.

**Fluxo Alternativo**

- **5b.** As informações inseridas estão incorretas.
  - **5b.1** O operador corrige as informações.
  - **5b.2** Retorna ao passo 4.
- **5c.** O cliente não está cadastrado.
  - **5c.1** O sistema notifica que o cliente não está cadastrado.
  - **5c.2** O operador cadastra o cliente.
  - **5c.3** Retorna ao passo 2.
