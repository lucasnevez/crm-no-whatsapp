# Planilha "CRM no WhatsApp"

Fica no Google da própria pessoa. Se a etiqueta do WhatsApp e a planilha discordarem na etapa, **vale a etiqueta**.

**Aba Config** (duas colunas: chave, valor)
`versao`, `risco_aceito_em`, `assunto`, `etapas`, `tipos`, `origens`, `padrao_nome`, `prazos_retorno`, `tamanho_lote`, `fuso`, `hora_lembrete`, `agenda`, `modo` (ensaio ou piloto)

**Aba Contatos** (uma linha por telefone)
`telefone`, `nome`, `tipo`, `origem`, `etapa`, `interesse`, `vez_de_quem`, `proxima_acao`, `data_acao`, `id_lembrete`, `ultima_leitura`

**Aba Historico** (só acrescenta, nunca edita)
`data_hora`, `telefone`, `campo`, `de`, `para`, `motivo`, `aprovado_por`

- Telefone como texto, com país e DDD: `+55 45 90000-0000`. **Ao gravar, ponha um apóstrofo na frente:** `'+55 45 90000-0000`. Sem ele, o Google entende como conta e a célula vira `#ERROR!`. O apóstrofo não aparece. Leia de volta para conferir.
- Datas: `AAAA-MM-DD`.
- `interesse` é uma frase, não a conversa.
- Antes de acrescentar em Contatos, procure o telefone. Se já existe, atualize a linha.
- Mensagem enviada: `campo` = `mensagem`, `de` vazio, `para` = `enviada`, `motivo` em uma frase. Não copie o texto.
- Escreva no Historico logo depois de conferir cada mudança, não no fim do lote.
