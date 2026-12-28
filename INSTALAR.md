# Instalar

Depois de instalado, você cuida do WhatsApp **conversando com o Claude**. Ele usa a extensão no Chrome para ver o WhatsApp Web conectado no seu navegador.

**Nenhuma mensagem sai sem a sua aprovação.** O Claude mostra o contato e o texto exato, e só envia depois do seu "pode enviar".

Você precisa de um plano pago do Claude, Google Chrome com a extensão do Claude, WhatsApp Web e uma conta Google.

## Passo 1: cole este prompt no Claude

```text
Quero instalar o CRM no WhatsApp, que está em https://github.com/lucasnevez/crm-no-whatsapp

Não sou programador. Me guie em português simples, um passo por vez, e espere minha resposta.

1. Leia o README desse repositório e me explique em poucas linhas o que ele faz e qual é o risco para o meu número.
2. Veja se o plugin "crm-no-whatsapp" já está instalado. Se não estiver:
   - se você estiver no Claude Code, me peça ok e instale com: claude plugin marketplace add lucasnevez/crm-no-whatsapp e depois claude plugin install crm-no-whatsapp@crm-no-whatsapp
   - em qualquer outro lugar, me mande abrir https://claude.ai/customize/plugins, clicar em Adicionar, depois em Adicionar marketplace, colar o endereço do repositório e instalar "CRM no WhatsApp". Eu aviso quando terminar.
3. Me peça para abrir uma conversa nova no painel do Claude no Chrome, com o WhatsApp Web aberto, digitar / e escolher "instalar", do CRM no WhatsApp.

Deixe claro para mim, logo no começo: vou conversar com você aqui no Claude, e você vai usar a extensão do Chrome com o WhatsApp Web conectado no meu navegador. E nenhuma mensagem pode ser enviada sem eu aprovar, antes, o contato e o texto exato.

Não diga que instalou sem conferir. Não abra meu WhatsApp nesta etapa e não mude nada sem o meu ok.
```

Por que há cliques: no aplicativo e no site do Claude, quem adiciona um plugin é você, na tela de plugins. O prompt guia; ele não instala sozinho.

## Passo 2: configurar

No painel do Claude no Chrome, digite `/` e escolha **instalar**, do CRM no WhatsApp. Ele explica como vocês vão conversar, repete que nenhuma mensagem sai sem a sua aprovação, explica o risco, faz sete perguntas, cria a sua planilha, testa a tela com um contato e termina em **modo ensaio**, sem mudar nada.

Quer só ver? Escolha **demonstracao**. Não abre o WhatsApp.

## Sem GitHub

Baixe o arquivo `.zip` do plugin e use Personalizar > Plugins > Adicionar > Enviar plugin.
