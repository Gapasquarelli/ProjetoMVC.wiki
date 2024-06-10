## Emitir Relatórios

| Tipo              | Descrição                                                                 |
|-------------------|---------------------------------------------------------------------------|
| **Identificador** | UC005                                                                     |
| **Ator**          | Administrador                                                             |
| **Sumário**       | Processo pelo qual um administrador emite relatórios diversos sobre as vendas, produtos e clientes |
| **Complexidade**  | Média                                                                     |
| **Pré-Condição**  | O administrador deve estar autenticado no sistema                         |
| **Pós-Condição**  | Um relatório é gerado e disponibilizado para o administrador              |
| **Ponto de Inclusão** | UC004 Autenticação                                                    |
| **Ponto de Extensão** | N/A                                                                   |

**Fluxo Principal**

1. O administrador acessa a tela de emissão de relatórios.
2. O administrador seleciona o tipo de relatório desejado.
3. O administrador define os parâmetros do relatório (período, filtros, etc.).
4. O administrador clica no botão "Gerar Relatório".
5. O sistema gera e apresenta o relatório solicitado.

**Fluxo Alternativo**

- **5b.** Os parâmetros inseridos estão incorretos.
  - **5b.1** O sistema notifica que os parâmetros estão incorretos.
  - **5b.2** O administrador corrige os parâmetros.
  - **5b.3** Retorna ao passo 4.
