# Reserva do Campo de Futebol — Condomínio IV Centenário

Aplicação web estática para agendamento do campo de futebol do **Condomínio IV Centenário**, com controle de disponibilidade, limite diário por responsável/unidade, lista de convidados externos para a portaria, disparo de mensagem formatada para o WhatsApp da zeladoria e painel protegido por PIN para o zelador.

## Estrutura do Projeto

- `index.html`: interface completa da aplicação (aba de reserva para moradores e aba de controle para o zelador), conectada ao Supabase via SDK e funções RPC.
- `4centenario.png`: logotipo do condomínio exibido no cabeçalho e como ícone da aba (`favicon`).
- `README.md`: documentação de configuração, regras de uso e publicação.

## Regras Configuradas

- **Maioridade:** exigência de confirmação de que o responsável pela locação é maior de 18 anos.
- **Limite diário:** máximo de **2 horas por dia** por responsável/unidade.
- **Convidados não moradores:** campo em texto livre para informar nome e documento (RG/CPF) para liberação na portaria.
- **Notificação no WhatsApp:** após registrar a reserva no banco, abre o link do WhatsApp com a mensagem montada para o número configurado da zeladoria.
- **Painel do zelador:** protegido por PIN validado no banco via funções RPC para consultar reservas por data e liberar horários.

## Banco de Dados (Supabase)

O projeto utiliza uma tabela `public.reservas_campo` (com restrição única por `data_reserva` + `horario` e RLS habilitado) e funções `RPC` no schema `public`:

- `horarios_ocupados_data(data_consulta date)`: retorna os horários já ocupados na data selecionada.
- `horas_reservadas_dia(data_consulta date, email_consulta text, unidade_consulta text)`: soma as horas já reservadas no dia para validar o limite de 2 horas.
- `listar_reservas_zelador(data_consulta date, pin_acesso text)`: valida o PIN e retorna as reservas do dia.
- `cancelar_reserva_zelador(reserva_id uuid, pin_acesso text)`: valida o PIN e remove/libera o horário.

Para alterar o PIN do zelador ou a grade de horários, edite a função correspondente no **SQL Editor** do Supabase e/ou o array `GRADE_HORARIOS` no `index.html`.
