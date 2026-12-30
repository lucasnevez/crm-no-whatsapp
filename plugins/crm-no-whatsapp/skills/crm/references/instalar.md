# Instalação

Faça uma etapa por vez e espere a resposta. A instalação pode parar e continuar depois.

## 0. Boas-vindas
Comece com estas palavras, ou mais simples:

> A ideia é você cuidar do seu WhatsApp conversando comigo, aqui no Claude. Você fala do seu jeito, por exemplo "quem eu preciso responder hoje?", e eu uso a extensão do Claude no Chrome para ver o WhatsApp Web que já está conectado no seu navegador.
>
> **Eu não envio nenhuma mensagem sem a sua aprovação.** Antes, mostro para quem vai e o texto exato. Só envio se você responder "pode enviar". Sem essa resposta, nada sai.

Pergunte se ficou claro antes de seguir.

Se esta conversa faz parte de um projeto do Claude Code só do CRM, diga que tudo do CRM fica aqui e que basta escrever neste projeto. Confira se as instruções do projeto já trazem as regras do CRM; se não, proponha guardar estas e peça ok: "Projeto só do CRM. Português simples. Use a habilidade crm. Nenhuma mensagem sai sem eu aprovar antes o contato e o texto exato. Nenhuma mudança sem o meu ok. Só uma conversa por vez usa o WhatsApp Web. Não guarde na memória dados dos meus contatos." Se não for um projeto, siga normalmente: o CRM funciona dos dois jeitos.

## 1. Explicar o risco, antes de tudo
Diga com estas palavras, ou mais simples:

> Este CRM usa o Claude para ler e etiquetar conversas no WhatsApp Web. Os termos do WhatsApp restringem automação e extração automática de dados. Mesmo com você presente, em lotes pequenos e sem enviar mensagens, o número pode ser suspenso. Enviar pelo Claude, mesmo com a sua aprovação, pode aumentar esse risco. O que aparecer na tela também pode ficar no histórico do seu Claude. Você entende e aceita testar neste número?

Só um "sim" claro da pessoa dona do número permite seguir. Se ela não aceitar ou tiver dúvida, ofereça a demonstração e pare. Outra pessoa não pode aceitar por ela.

## 2. Conferir o que já existe
- Google Chrome com a extensão do Claude. Se faltar, ajude a instalar e a entrar na mesma conta do Claude.
- WhatsApp Web aberto e conectado nesse mesmo Chrome. Se aparecer o QR code, a própria pessoa lê com o celular dela.
- Sugira deixar o WhatsApp Web aberto e o Claude ao lado: ela conversa e acompanha na tela o que acontece.
- Confira se você tem as ferramentas da extensão do Chrome nesta conversa. Se não tiver, diga isso e peça para ela seguir pelo painel do Claude no Chrome.
- O WhatsApp Web só funciona em uma aba por vez. Se aparecer "Usar nesta janela", pergunte antes de clicar.
- Conectores do Google ligados: planilhas (Sheets), arquivos (Drive) e agenda (Calendar). Se faltar, mande abrir Personalizar > Conectores.
- No painel do Chrome, peça para trocar o modo de permissão, no menu junto ao campo de mensagem, para **aprovar manualmente** durante o piloto. Ele costuma começar em aprovação automática. Em um projeto, essa opção pode não aparecer: o seu ok na conversa vale do mesmo jeito, e sem ele nada muda.

## 3. Perguntas
1. Qual é o seu negócio, em uma frase? Tem mais de um assunto no mesmo número?
2. O WhatsApp é Business? É o mesmo número da vida pessoal?
3. Que etiquetas ou listas você já usa?
4. Estas etapas servem? (mostre `etapas.md` resumido)
5. Quem são os seus contatos? (tipos) De onde eles vêm? (origens)
6. Em quantos dias costuma retomar quem não respondeu?
7. Quer lembretes na sua Agenda Google? Em que horário do dia?

Não apague nem renomeie etiqueta que já existe. Mostre como as antigas combinam com as novas e pergunte. Some as que existem e as novas: o limite mais citado no Business é 20; confira na tela.

## 4. Criar a planilha
Mostre o que vai criar e peça ok. Crie "CRM no WhatsApp" com as três abas de `registro.md` e preencha a Config, com `modo` = `ensaio`. Se já existir uma com esse nome, use-a; não crie outra.

## 5. Teste de tela, com um contato autorizado
Use um contato fictício ou de alguém que aceitou participar. Peça ok para o teste e confira cada item:
1. Ver a lista de conversas sem abrir nenhuma.
2. Achar o telefone do contato.
3. Aplicar uma etiqueta e pedir para a pessoa olhar no celular. Voltar como estava.
4. Editar o nome e olhar no celular. Voltar como estava.
5. Marcar a conversa como não lida.
6. Gravar uma linha no Historico.
7. Criar um lembrete de teste na agenda e ver se apareceu no celular.

Entregue uma tabela: funcionou, não funcionou, não testado. O que falhou fica desligado: diga isso e não tente contornar.

## 6. Criar etiquetas
Mostre a lista e peça ok. Crie só as que faltam.

## 7. Ensaio
Rode `dia.md` com até 5 contatos **sem aplicar nada**. Pergunte o que ela mudaria. Ajuste a Config. Repita a promessa: nenhuma mensagem sai sem ela aprovar o contato e o texto exato. Só depois que ela disser que está bom, mude `modo` para `piloto`.

## 8. Como usar
Termine mostrando `uso.md` e faça com ela o primeiro exemplo.
