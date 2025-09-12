RF03 - Registro de Médicos
Caso de Uso

<img width="768" height="127" alt="diagrama_registro_medicos (1)" src="https://github.com/user-attachments/assets/20aa4588-d51d-4207-bdea-04486385185b" />


1. Visão Geral

Este caso de uso tem como objetivo permitir que o Administrador do Sistema cadastre novos médicos na plataforma de monitoramento de medicamentos. O registro garante que apenas profissionais habilitados possam acessar as funcionalidades do sistema, associando cada médico à sua respectiva unidade de saúde.

Atores principais: Administrador do sistema.
Atores secundários: Sistema de Monitoramento de Medicamentos.

2. Pré-Condições

O administrador deve estar logado no sistema.

O médico deve ter CRM e CPF válidos.

O sistema deve estar conectado ao banco de dados.

3. Fluxo Principal (Cenário de Sucesso)

O administrador acessa o menu “Registrar Médico”.

O sistema exibe o formulário de cadastro.

O administrador preenche os dados obrigatórios: nome, CPF, CRM, especialidade, contato e unidade vinculada.

O sistema valida os dados inseridos.

O administrador confirma o cadastro.

O sistema salva os dados no banco e gera login e senha iniciais.

O sistema exibe mensagem de sucesso confirmando o registro.

4. Fluxos Alternativos e de Exceção
Etapa	Condição	Tratamento (Ação do Sistema)
3a	Campos obrigatórios não preenchidos	Exibe mensagem de erro e solicita o preenchimento.
4a	CPF inválido	Sistema alerta e impede continuação.
4b	CRM inválido ou em formato incorreto	Exibe aviso e bloqueia avanço.
5a	Médico já cadastrado (CPF ou CRM duplicado)	Sistema informa duplicidade e não permite cadastro.
6a	Erro de conexão com o banco de dados	Exibe mensagem de falha e orienta tentar novamente.
2a	Usuário sem perfil de administrador tenta acessar	Sistema bloqueia acesso e exibe mensagem “Acesso Negado”.
5. Pós-Condições

O médico fica registrado no sistema com status Ativo.

O login e senha iniciais são gerados.

Os dados ficam disponíveis para consulta e relatórios.

6. Regras de Negócio

O CPF e o CRM devem ser únicos no sistema (não pode haver duplicidade).

O preenchimento de todos os campos obrigatórios é necessário para salvar o cadastro.

Somente administradores têm permissão para realizar registros de médicos.

A senha inicial deve seguir política mínima de segurança (8 caracteres, letras e números).

7. Estrutura de dados

Médico {
   id_médico: int (PK)
   nome: varchar(45)
   cpf: char(12)
   crm: varchar(15)
   especialidade: varchar(45)
   telefone: char(11)
   dataNascimento: date
   uf_CRM char(2)
}
