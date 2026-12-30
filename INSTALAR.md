# Instalar

Depois de instalado, você cuida do WhatsApp **conversando com o Claude**. Ele usa a extensão no Chrome para ver o WhatsApp Web conectado no seu navegador.

**Nenhuma mensagem sai sem a sua aprovação.** O Claude mostra o contato e o texto exato, e só envia depois do seu "pode enviar".

Você precisa de um plano pago do Claude, Google Chrome com a extensão do Claude, WhatsApp Web e uma conta Google.

## Passo 1: crie o projeto do CRM

O CRM fica em um projeto só dele no Claude Code. Assim, as conversas e as regras do CRM não se misturam com outros assuntos. Este passo é seu: o Claude não consegue criar o projeto por você.

1. Abra https://claude.ai/code/projects/browse
2. Clique em **New project** (novo projeto).
3. Em **Name**, escreva `Meu CRM`. Deixe o resto vazio. Não precisa de GitHub.
4. Se aparecer a chave **Project coordinator**, deixe ligada. Clique em **Create project**.

Não apareceu o botão? O recurso está em fase de testes e pode não estar liberado na sua conta. Veja "Sem projeto", no fim.

## Passo 2: cole este prompt no projeto

```text
Este projeto é só para organizar o meu CRM no WhatsApp. Ele usa o plugin de https://github.com/lucasnevez/crm-no-whatsapp

Não sou programador. Me guie em português simples, um passo por vez, e espere minha resposta.

1. Me explique em poucas linhas: vou conversar com você aqui neste projeto, e você vai usar a extensão do Claude no Chrome para ver o WhatsApp Web conectado no meu navegador. O meu número corre risco de suspensão, porque o WhatsApp restringe automação. E nenhuma mensagem é enviada sem eu aprovar, antes, o contato e o texto exato.
2. Me mande abrir https://claude.ai/customize/plugins, clicar em Adicionar, depois em Adicionar marketplace, colar o endereço acima e instalar "CRM no WhatsApp". Espere eu dizer "pronto".
3. Guarde nas instruções deste projeto as regras abaixo, entre as linhas. Se não conseguir, me diga para colar em Project settings > General > Project instructions.
---
Projeto só do CRM no WhatsApp. Se eu trouxer outro assunto, avise que ele não é daqui.
Fale em português simples, com respostas curtas. Não sou programador.
Use sempre a habilidade "crm" do plugin CRM no WhatsApp e siga as regras dela.
Nenhuma mensagem é enviada sem eu aprovar, antes, o contato e o texto exato, na própria conversa em que ela será enviada.
Mudança de nome, etiqueta, planilha ou agenda: mostre o plano e espere o meu ok.
Só uma conversa por vez pode usar o WhatsApp Web. Continue na mesma conversa em vez de abrir outra em paralelo.
Não agende nada que abra o WhatsApp e não use o WhatsApp sem eu estar presente.
Não guarde na memória do projeto telefone, mensagem ou dado dos meus contatos. Eles ficam só na minha planilha.
---
4. Abra uma única conversa chamada "Instalar o CRM", que siga a rotina de instalação da habilidade "crm". Se ela disser que não achou o plugin, volte ao passo 2.

Não diga que instalou sem conferir. Não abra meu WhatsApp antes de eu aceitar o risco.
```

## Passo 3: configurar

Na conversa "Instalar o CRM", o Claude repete que nenhuma mensagem sai sem a sua aprovação, explica o risco, faz sete perguntas, cria a sua planilha, testa a tela com um contato e termina em **modo ensaio**, sem mudar nada.

Quer só ver? Peça "me mostre a demonstração do CRM". Não abre o WhatsApp.

## No dia a dia

Abra o projeto **Meu CRM** e escreva do seu jeito: "quem eu preciso responder hoje?". Deixe o computador ligado, com o Chrome e o WhatsApp Web abertos.

## Sem projeto

Funciona também sem o projeto. Instale o plugin em https://claude.ai/customize/plugins (Adicionar > Adicionar marketplace), abra o painel do Claude no Chrome com o WhatsApp Web aberto, digite `/` e escolha **instalar**, do CRM no WhatsApp.

## Sem GitHub

Baixe o arquivo `.zip` do plugin e use Personalizar > Plugins > Adicionar > Enviar plugin.
