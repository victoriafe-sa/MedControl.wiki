# RF05 - Reserva de Medicamentos

## Caso de Uso

<img width="695" height="727" alt="RF05-use-case" src="https://github.com/user-attachments/assets/512ce8d4-91ab-464e-ba75-33bb839a4c19" />


## 1. Visão Geral
Esta funcionalidade permite que um **usuário autenticado (paciente)** realize o **agendamento para a retirada de medicamentos** em uma Unidade Básica de Saúde (UBS) cadastrada no sistema.  

O objetivo é:
- Garantir a disponibilidade do medicamento para o paciente.  
- Otimizar o tempo de atendimento.  
- Organizar o fluxo de retiradas nas UBSs.  

**ID do Requisito:** RF05  
**Nome do Requisito:** Reserva de Medicamentos  
**Atores:** Usuário (Paciente)  
**Prioridade:** ☑ Essencial ☐ Importante ☐ Desejável  

---

## 2. Pré-Condições
- O usuário deve estar **autenticado** (logado) no sistema **MedControl**.  
- O usuário deve ter uma **receita médica válida**, previamente cadastrada ou validada.  
- A UBS selecionada deve possuir o medicamento desejado em estoque.  

---

## 3. Fluxo Principal
1. **Início:** O usuário acessa a funcionalidade *"Reservar Medicamento"*.  
2. **Seleção da Receita:** O sistema exibe receitas válidas associadas ao usuário, que escolhe uma.  
3. **Seleção dos Medicamentos:** O sistema mostra os medicamentos da receita; o usuário seleciona os desejados.  
4. **Consulta de Disponibilidade:** O sistema busca automaticamente UBSs próximas com os medicamentos em estoque.  
5. **Seleção da UBS:** O sistema apresenta um mapa/lista com UBSs disponíveis, endereços e horários.  
6. **Seleção de Data e Horário:** O usuário escolhe a data e o horário disponíveis.  
7. **Confirmação:** O sistema exibe um resumo (UBS, endereço, data, horário, medicamentos e paciente). O usuário confirma.  
8. **Finalização:** O sistema processa a reserva, debita temporariamente do estoque e gera protocolo/QR Code.  
   - O usuário recebe **notificação de confirmação** (e-mail, SMS ou push).  

---

## 4. Fluxos Alternativos e de Exceção

| Código | Condição | Ação do Sistema |
|--------|----------|-----------------|
| **FA01** | Nenhum medicamento disponível nas UBSs próximas. | Informa indisponibilidade e sugere tentar novamente ou consultar outras regiões. |
| **FA02** | Apenas parte dos medicamentos disponíveis na mesma UBS. | Informa os disponíveis e permite: (a) retirar só os disponíveis, ou (b) buscar outra UBS com todos os itens. |
| **FA03** | Tentativa de agendamento fora do horário da UBS. | Bloqueia seleção e informa horários válidos. |
| **FA04** | Usuário cancela em qualquer etapa. | Interrompe fluxo e retorna à tela inicial sem salvar informações. |
| **FE01** | Falha de comunicação na confirmação. | Exibe erro, informa que não concluiu e orienta a tentar novamente. Nenhuma alteração no estoque. |

---

## 5. Pós-Condições
- **Sucesso:**  
  - Novo registro de agendamento criado.  
  - Estoque da UBS atualizado.  
  - Notificação de confirmação enviada ao usuário.  

- **Falha/Cancelamento:**  
  - Estado do sistema permanece inalterado.  

---

## 6. Regras de Negócio
- **RN01:** Um agendamento só pode ser feito com receita válida e ativa.  
- **RN02:** Quantidade reservada ≤ quantidade prescrita.  
- **RN03:** Máximo de 3 agendamentos por usuário.  
- **RN04:** Cancelamento permitido até 2 horas antes.  
- **RN05:** não comparecimento → cancelamento automático após 24 horas, com devolução ao estoque.    
- **RN06:** Validação final da carteirinha do SUS e receita médica ocorre presencialmente na UBS.  

---

## 7. Estrutura de Dados

### Tabela: `Agendamento`
```json
{
  "id": "identificador_unico",
  "id_usuario": "chave_estrangeira_para_Usuario",
  "id_ubs": "chave_estrangeira_para_UBS",
  "id_receita": "chave_estrangeira_para_Receita",
  "data_hora_agendamento": "timestamp",
  "status": "ENUM('CONFIRMADO', 'CANCELADO', 'CONCLUIDO', 'NAO_COMPARECEU')",
  "protocolo": "string_unica_ou_qrcode",
  "data_criacao": "timestamp",
  "data_atualizacao": "timestamp"
}
```

### Tabela: Agendamento_Medicamentos
```json
{
  "id_agendamento": "chave_estrangeira_para_Agendamento",
  "id_medicamento": "chave_estrangeira_para_Medicamento",
  "quantidade_reservada": "inteiro"
}
```
## 8. Jornada do Usuário e Protótipo de Telas (Descrição)

1. Tela de Início: Botão "Reservar Medicamentos".

2. Tela de Seleção de Receita: Lista de receitas válidas (médico, data, medicamentos principais).

3. Tela de Detalhes e Seleção: Exibe medicamentos com caixas de seleção. Botão "Buscar Locais de Retirada".

4. Tela de Mapa e Lista de UBSs: Mapa com pinos das UBSs + lista com nome, endereço e distância.

5. Tela de Agendamento (Calendário): Seleção de dia e horário disponíveis.

6. Tela de Confirmação: Resumo do agendamento e botão "Confirmar".

7. Tela de Sucesso: Mensagem "Agendamento realizado com sucesso!" + QR Code/protocolo e detalhes.