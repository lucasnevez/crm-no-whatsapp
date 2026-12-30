# CRM no WhatsApp

Um CRM simples para quem atende pelo WhatsApp Web. Você conversa com o Claude, e ele usa a extensão do Chrome para trabalhar no WhatsApp que já está conectado no seu navegador. Ele lê as conversas que você escolher, sugere etiqueta e próxima ação, espera o seu ok, aplica, anota em uma planilha sua e marca o lembrete na sua agenda.

> **Nenhuma mensagem sai sem a sua aprovação.** O Claude mostra o contato e o texto exato, e só envia depois do seu "pode enviar".

> **Leia antes.** Os termos do WhatsApp restringem automação e extração automática de dados. Mesmo sem enviar mensagens, **o seu número pode ser suspenso**. Usar com você presente e em lotes pequenos reduz a exposição, mas não torna o uso autorizado. Enviar pelo Claude, mesmo com aprovação, pode aumentar o risco. Não use em um número que você não pode perder. Projeto independente, sem ligação com WhatsApp, Meta, Google ou Anthropic.

**Estado: versão 0.2, piloto.** O pacote foi validado e instalado no Claude Code. Falta testar o CRM dentro de um projeto, a instalação pela tela de plugins e o uso em um WhatsApp real.

## Como funciona
1. **Ler:** você escolhe as conversas.
2. **Sugerir:** o Claude mostra o que mudaria e por quê.
3. **Aprovar:** você aceita tudo, uma parte ou nada.
4. **Aplicar:** etiqueta, planilha e lembrete, em lotes de até 10.
5. **Resumir:** quem responder, quem rechamar, o que está parado.

Você também pode falar normalmente: "a Marina virou quente, visita na terça às 15h" ou "volta como estava".

## O que ele não faz
Não envia mensagem sem a sua aprovação do texto exato, não apaga nada, não dispara em massa, não roda sozinho e não abre conversas que você não escolheu.

## Comandos
| Digite `/` e escolha | Para |
|---|---|
| instalar | Configurar, começando em modo ensaio |
| demonstracao | Ver com contatos fictícios |
| dia | Organizar o dia |
| contato | Consultar, corrigir ou desfazer |
| lembretes | Marcar na Agenda Google |
| semana | Revisar e ver números |

## Instalar
Siga [INSTALAR.md](INSTALAR.md). Você cria um projeto no Claude (3 cliques) e cola um texto pronto dentro dele: o Claude guia o resto.

## Seus dados
A planilha e a agenda ficam na sua conta Google. O autor deste projeto não recebe nada. O que o Claude lê na tela pode ficar no histórico da sua conta do Claude. Você é responsável pelos dados dos seus contatos; guarde só o necessário.

## Para quem quer mexer
As regras estão em `plugins/crm-no-whatsapp/skills/crm/`. É tudo texto, sem programa. O encaixe para outros CRMs está em `encaixe/`, desligado.

Licença MIT.
