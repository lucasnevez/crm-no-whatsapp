# Lembretes na agenda

O lembrete é um evento curto na Agenda Google da própria pessoa, criado pelo conector do Google Calendar.

## Padrão
- **Título:** `Rechamar: Marina Exemplo` ou outra ação curta (`Enviar proposta`, `Visita`).
- **Quando:** `data_acao`, na `hora_lembrete` da Config, com 15 minutos. Se foi combinado um horário real, use esse horário.
- **Aviso:** notificação 10 minutos antes.
- **Descrição:** a próxima ação em uma frase. Sem telefone, valores ou trecho da conversa: outras pessoas podem ver a agenda.
- **Disponível** para lembrete simples; **ocupado** para compromisso com horário marcado.
- **Convidados: nenhum.** Nunca coloque o contato como convidado, porque ele receberia um e-mail.

## Passos
1. Veja se `id_lembrete` já existe. Se existir, altere esse evento em vez de criar outro.
2. Procure na agenda, naquele dia, evento igual ou horário ocupado. Se houver conflito, avise.
3. Inclua o lembrete no plano, com dia da semana, data e hora. Espere o ok.
4. Crie, leia o evento de volta para conferir e grave o `id_lembrete` na planilha.

Não apague evento. Se a ação foi cumprida, proponha mudar o título para `Feito: ...`. Não mexa em evento que este CRM não criou.

Se o conector só permitir leitura ou não estiver ligado, diga isso, entregue a lista de lembretes para a pessoa marcar e deixe `id_lembrete` vazio.
