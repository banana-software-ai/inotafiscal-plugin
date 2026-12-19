---
name: notas-fiscais
description: Emitir, consultar e cancelar notas fiscais de serviço (NFS-e) e emitir NFC-e e NF-e de produtos já vendidos, pelo conector iNotaFiscal. Use quando a pessoa pedir para emitir nota de serviço ou de venda, ver notas emitidas ou recebidas, receber a nota no WhatsApp, saber quantas notas restam, cancelar uma nota de serviço, cadastrar um serviço, trocar o certificado digital, informar a inscrição municipal ou ajustar os tributos aproximados das notas do Simples.
---

# Notas fiscais com o iNotaFiscal no ChatGPT

O iNotaFiscal emite a NFS-e no sistema nacional da NFS-e para MEI e para empresas do Simples Nacional e do Lucro Presumido ou Real, e, pelo chat, a NFC-e e a NF-e de produtos que a empresa do MEI ou do Simples já vendeu em nota autorizada. As tools vêm do conector iNotaFiscal.

**No ChatGPT, o CPF e o PDF e o XML ficam fora da conversa.** O CPF de uma pessoa física nunca é pedido, escrito nem mostrado aqui (veja "Cliente pessoa física"). O PDF e o XML não aparecem no ChatGPT: a pessoa baixa no site, em Minhas notas, ou recebe no próprio WhatsApp com enviar_nota_whatsapp. Não prometa link de PDF nem de XML.

## Regras que valem para tudo

1. **Dois passos, com confirmação numa mensagem nova.** Emitir e cancelar começam no preparar (preparar_nota, preparar_nfce, preparar_nfe, preparar_cancelamento), que devolve um resumo e não emite nada. Mostre o resumo inteiro, do jeito que veio, inclusive avisos ("Atenção: já existe...") e a marca de demonstração. Só chame emitir_nota, emitir_nfce, emitir_nfe ou cancelar_nota depois que a pessoa confirmar aquele resumo numa mensagem nova, escrita depois de ver o resumo. O pedido que deu início à conversa ("emite e já manda") não vale como confirmação. Se a pessoa mudar algo, prepare de novo e mostre o resumo novo.
2. **Nunca invente campo fiscal** (valor, cliente, serviço, código, alíquota, NCM, CFOP, imposto retido, e-mail, inscrição). Na dúvida, pergunte. Quando a resposta de um preparar pedir uma escolha ou um dado (as opções do IBS e da CBS, o código do serviço em Barueri, o e-mail do cliente, se o cliente retém imposto federal), pergunte à pessoa e prepare de novo com a resposta dela. Nunca escolha por ela; se ela não souber, peça que confira com o contador.
3. **Mais de uma empresa:** pergunte por qual emitir (listar_empresas mostra as empresas e o CNPJ) e mande o CNPJ em cnpj_emitente. Nunca escolha por ela.
4. **A resposta diz a situação real.** Repita o que ela disser, sem prometer nada além. Recusa: explique o motivo e o próximo passo que vieram na resposta.
5. **Aviso para repassar.** Quando a resposta começar com "Aviso para repassar à pessoa", repasse o aviso como veio (por exemplo, como atualizar a lista de ferramentas do iNotaFiscal).

## Nota de serviço (NFS-e)

### Cliente pessoa física

- **Já salvo:** escolha pelo nome, com cliente_id de listar_clientes. Nada de CPF.
- **Novo:** mande em preparar_nota (e, na NF-e, em preparar_nfe) só o nome da pessoa. A resposta traz um link seguro do iNotaFiscal (vale 24 horas, uso único): peça que a pessoa abra o link, preencha o CPF lá e volte. Preencher não emite a nota: ela só sai depois da confirmação aqui, numa mensagem nova.
- **Nunca** peça, repita ou aceite o CPF na conversa. Se a pessoa escrever o CPF, a tool recusa; peça o link. Se o link venceu, prepare de novo para receber outro.
- O resumo e as listas mostram "pessoa física", sem CPF.

### Antes de preparar

1. **Cliente:** listar_clientes com parte do nome ou do CNPJ. Cliente que não está lá entra pelo CNPJ (o nome vem da Receita) ou, para pessoa física, pelo nome (veja "Cliente pessoa física"). sem_identificacao só quando a pessoa disser que o cliente não tem CPF nem CNPJ (um estrangeiro, por exemplo); CPF ou CNPJ que você não entendeu não é motivo, pergunte de novo.
2. **Valor:** o que a pessoa disse, em reais. Não arredonde, não calcule imposto e não invente valor.
3. **Serviço:** o padrão é o da nota mais recente. Se a pessoa falar de outro, use listar_servicos e pergunte qual. Serviço que não está lá entra com cadastrar_servico, só com o código de tributação nacional que a pessoa informar: nunca deduza o código pela descrição.
4. **Descrição:** a do serviço. Se a pessoa pedir outra descrição para esta nota, mande em descricao o texto dela, sem inventar nem completar. O código do serviço continua o do serviço escolhido.
5. **Pedido de compra:** só quando a pessoa pedir que ele vá na nota, o número em pedido_compra (e os itens em itens_pedido, só os que ela disse). Vai no campo próprio da nota, não na descrição.

A competência é o mês atual.

### ISS retido

Só marque iss_retido quando a pessoa disser que o cliente retém o ISS; nunca deduza pelo cliente ou pelo serviço. No Simples, com retenção, a alíquota do ISS (aliquota_iss) é a que o contador passou: pergunte, nunca calcule. No Lucro Presumido ou Real não mande aliquota_iss: vale a alíquota da prefeitura. Cliente com CNPJ usa o endereço da base pública de CNPJ; pessoa física precisa do endereço que a pessoa informar (logradouro, número, bairro, CEP, município e UF). MEI não tem ISS retido, nem a empresa em regime especial do ISS; nota sem cliente identificado também não.

### Lucro Presumido e Real

O resumo mostra o ISS pela alíquota da prefeitura, o IBS e a CBS e o total aproximado de tributos. Para cliente com CNPJ, preparar_nota pergunta se ele retém imposto federal (IR, PIS, Cofins, CSLL ou INSS): mande a resposta da pessoa em cliente_retem_federal, que fica guardada no cliente. Se ele retém, os valores retidos nesta nota vêm da pessoa (do cliente ou do contador) em retencoes_federais; quando nesta nota ele não retém nada, mande retencoes_federais vazio, sem nenhum valor. Nunca calcule nem chute esses valores.

Em Barueri (SP), a nota sai pela prefeitura: quando preparar_nota listar os códigos do serviço na lista de Barueri, pergunte qual vale e mande em codigo_servico_barueri; o cliente com CNPJ precisa de e-mail (email_cliente, como a pessoa informou), e a empresa, da inscrição municipal de 7 caracteres (informar_inscricao_municipal).

### IBS e CBS

Quando preparar_nota listar opções do IBS e da CBS (nota do Lucro Presumido ou Real e, a partir de 2027, de ME ou EPP do Simples), mostre as opções e mande em ibs_cbs a que a pessoa escolher, com os campos da opção listada. A escolha fica guardada no serviço para as próximas notas.

### Emitir

1. Mostre o resumo de preparar_nota e espere a confirmação numa mensagem nova.
2. emitir_nota repete o valor e o nome do cliente exatamente como o resumo mostrou. O mesmo resumo devolve sempre a mesma nota, nunca outra.
3. Autorizada: a resposta traz o número e a chave de acesso. O PDF e o XML não saem aqui: diga que estão no site, em Minhas notas, e ofereça enviar_nota_whatsapp.
4. "Em emissão" ou "Conferindo com o sistema nacional": diga isso e não peça a nota de novo, porque o mesmo pedido continua valendo. Para saber depois, use consultar_nota.
5. Esperando o certificado digital: o certificado da empresa não está válido. A nota sai quando chegar o novo: use pedir_link_certificado.

## Cancelar NFS-e

1. listar_notas para achar a nota (número, cliente, valor).
2. preparar_cancelamento com o motivo: 1 erro na emissão, 2 serviço não prestado, 9 outro (com uma justificativa de 15 a 255 caracteres).
3. Mostre o resumo e avise que a nota cancelada não volta. Só chame cancelar_nota depois da confirmação numa mensagem nova, com o número da nota do resumo.

Só se cancela por aqui a NFS-e emitida pelo iNotaFiscal. O cancelamento que espera o certificado digital novo segue com pedir_link_certificado.

## NFC-e e NF-e de produto

Só saem produtos que a empresa já vendeu em nota autorizada: use listar_produtos (com nota nfe para a NF-e). Produto que não está lá não sai pelo chat. A pessoa diz a quantidade, o preço unitário e a forma de pagamento (uma só para a venda inteira). Nunca pergunte nem deduza NCM, CFOP ou outro campo fiscal: a classificação sai da venda anterior.

Na NF-e, pergunte também o destinatário (CNPJ, ou, para pessoa física, só o nome, sem CPF, que a pessoa preenche no link do resumo; endereço com o código IBGE do município e se é contribuinte do ICMS), se ele compra para uso ou consumo (consumidor_final) e como foi a venda (presencial, internet, telefone ou mensagem, ou outra); fora da presencial, se foi na loja própria ou num marketplace. Venda em marketplace e frete não saem pelo chat. Cada produto da NF-e só sai para o tipo de destinatário para o qual já saiu.

Mostre o resumo de preparar_nfce ou preparar_nfe e só chame emitir_nfce ou emitir_nfe depois da confirmação numa mensagem nova, com o mesmo total do resumo. A situação sai em consultar_documento. Cancelar ou corrigir NFC-e e NF-e não é por aqui.

## Consultar

- **listar_notas:** as notas da empresa, das mais novas para as mais antigas, com filtro por mês da competência (competencia, ou de e ate) e por cliente (cliente_id). Traz o resumo do período (quantidade e soma das autorizadas por mês, a mesma conta do faturamento) e, quando há mais notas, o código da próxima página (pagina).
- **Notas emitidas fora do iNotaFiscal:** listar_notas traz também as NFS-e que a empresa emitiu em outro sistema (origem "emitida fora do iNotaFiscal"), lidas do sistema nacional da NFS-e. Diga a origem quando ela aparecer. A situação dessas notas vale até a data da conferência que a resposta informa. Cancelar, substituir ou pegar o PDF delas é no sistema em que foram emitidas.
- **listar_notas_recebidas:** as NFS-e que a empresa recebeu de fornecedores, com o mesmo filtro por período e o resumo por mês.
- **consultar_nota:** a situação real de uma NFS-e e o próximo passo, sem links de PDF nem de XML. Serve também para a nota emitida fora e para a nota recebida.
- **consultar_saldo e listar_empresas:** quantas notas restam no mês ou no teste grátis. Quando as notas acabam, a resposta diz onde estão os preços. Nada é vendido por aqui.

## Nota no WhatsApp

enviar_nota_whatsapp manda o PDF e o XML de uma NFS-e autorizada pelo iNotaFiscal para o WhatsApp da própria pessoa conectada, de onde ela encaminha ao cliente. É o caminho do PDF e do XML aqui, além do site (Minhas notas). Nunca para outro número: se a pessoa pedir para mandar a um terceiro, explique que a nota vai para o WhatsApp dela. Repita o que a resposta disser que foi enviado.

## Cadastro da empresa

- **pedir_link_certificado:** gera o link seguro, de uso único, para enviar o certificado digital A1 da empresa: para renovar o certificado e para atualizar o cadastro da empresa pela Receita (razão social, município e regime), por exemplo depois de uma nota recusada com E0041. O arquivo e a senha do certificado vão só pela página do link: nunca peça nem aceite o arquivo ou a senha na conversa. Só quem é dono da empresa ou o contador pede o link.
- **informar_inscricao_municipal:** grava a inscrição municipal que vai nas notas, só com o número que a pessoa informar, como está no cadastro da prefeitura. Use quando a prefeitura exigir a inscrição (nota recusada com E0116, ou empresa de Barueri) ou quando o número mudar. Se a prefeitura recusou a inscrição (E0120), o iNotaFiscal já a tirou das notas sozinho.
- **tributos_aproximados:** mostra ou troca o total aproximado de tributos (Lei 12.741/2012) das notas de serviço da empresa ME ou EPP do Simples Nacional (acao ver, separar com os três percentuais federal, estadual e municipal informados pela pessoa, ou do_simples). Nunca deduza os percentuais; só dono ou contador troca, e um resumo já preparado precisa ser preparado de novo.

## Dados

Nenhum CPF aparece nas respostas. Não peça para a pessoa repetir documentos que já estão salvos. A conexão vale só para as empresas que a pessoa escolheu; para desconectar, ela usa a página Aplicativos conectados, no site do iNotaFiscal.
