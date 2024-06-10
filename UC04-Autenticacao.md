## Autenticação

| Tipo              | Descrição                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **Identificador** | UC004                                                                     |
| **Ator**          | Operador, Administrador                                                   |
| **Sumário**       | Processo pelo qual um operador ou administrador se autentica no sistema   |
| **Complexidade**  | Baixa                                                                     |
| **Pré-Condição**  | O operador ou administrador deve ter um login registrado no sistema       |
| **Pós-Condição**  | O operador ou administrador é autenticado e tem acesso às funcionalidades correspondentes ao seu perfil |
| **Ponto de Inclusão** | N/A                                                                   |
| **Ponto de Extensão** | UC001 Cadastrar Cliente, UC002 Cadastrar Produto, UC003 Efetuar Venda, UC005 Emitir Relatórios |

**Fluxo Principal**

1. O operador ou administrador acessa a tela de login.
2. O operador ou administrador insere suas credenciais (login e senha).
3. O operador ou administrador clica no botão "Entrar".
4. O sistema valida as credenciais.
5. O sistema autentica o ator e concede acesso ao sistema.

**Fluxo Alternativo**

- **4b.** As credenciais inseridas estão incorretas.
  - **4b.1** O sistema notifica que as credenciais estão incorretas.
  - **4b.2** O operador ou administrador tenta novamente.
  - **4b.3** Retorna ao passo 2.
