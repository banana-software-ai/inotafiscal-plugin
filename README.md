# iNotaFiscal para Claude

Plugin do iNotaFiscal: o conector MCP (`https://inotafiscal.com.br/mcp`) e uma skill que ensina o Claude a emitir, consultar e cancelar notas fiscais de serviço (NFS-e) e a emitir a NFC-e e a NF-e de produtos que a empresa já vendeu. Toda nota e todo cancelamento saem de um resumo que a pessoa confere e confirma antes.

Passo a passo completo, também para o ChatGPT e o Claude Code: https://inotafiscal.com.br/claude-e-chatgpt

## Quem pode usar

- **NFS-e:** MEI de qualquer município, e empresas do Simples Nacional (ME e EPP) e do Lucro Presumido ou Real de município conveniado ao padrão nacional da NFS-e. No Lucro Presumido ou Real, também empresas de Barueri (SP), com a nota emitida pela prefeitura.
- **NFC-e e NF-e:** MEI e Simples Nacional, com a empresa já habilitada na SEFAZ, só de produto que ela já vendeu em nota emitida pelo iNotaFiscal.

## Como conectar

1. Instale o plugin e toque em **Conectar**. Abre a janela do iNotaFiscal, em inotafiscal.com.br: confira o endereço antes de seguir.
2. Toque em **Abrir o WhatsApp**. O WhatsApp abre em outra guia: envie a mensagem pronta e volte para a janela do iNotaFiscal. Sem WhatsApp neste aparelho? A janela mostra a mensagem e o número para você mandar do celular.
3. Digite na janela o código de 6 dígitos que o iNotaFiscal responder. Ninguém do iNotaFiscal pede esse código.
4. Ainda não tem conta? Na mesma janela, envie o certificado digital A1 da empresa (o arquivo .pfx e a senha dele) e responda o que faltar do cadastro.
5. Marque as empresas que o Claude pode usar e toque em **Permitir**.

## O que dá para fazer

- Emitir NFS-e para cliente com CNPJ, com CPF ou sem identificação, com ISS retido, pedido de compra e, no Lucro Presumido ou Real, retenção de impostos federais e IBS e CBS.
- Emitir a NFC-e e a NF-e de produtos que a empresa já vendeu.
- Cancelar NFS-e emitida pelo iNotaFiscal.
- Consultar empresas, clientes, serviços, o saldo de notas, as notas emitidas (inclusive as NFS-e emitidas em outro sistema) e as NFS-e recebidas de fornecedores.
- Baixar o PDF e o XML da NFS-e (links válidos por 24 horas) ou receber a NFS-e no próprio WhatsApp.
- Cadastrar um serviço, pedir o link seguro para trocar o certificado digital, informar a inscrição municipal e ajustar o total aproximado de tributos das notas do Simples Nacional.

## Preço

A conta é a mesma do WhatsApp do iNotaFiscal: as mesmas notas do mês, pelo mesmo preço. Nada é vendido dentro do Claude. O iNotaFiscal emite documento fiscal: não faz pagamento nem transferência de dinheiro.

## Desconectar

Em https://inotafiscal.com.br/conexoes (Aplicativos conectados), toque em **Desconectar**: o acesso e os links de PDF e XML daquela conexão param na hora. Para entrar no site, mande **entrar** no WhatsApp do iNotaFiscal. Também dá para remover o iNotaFiscal dos conectores do Claude.

## Privacidade

Política de privacidade: https://inotafiscal.com.br/privacidade · Termos de uso: https://inotafiscal.com.br/termos

## Suporte

WhatsApp do iNotaFiscal: +55 35 3091-0939 · https://inotafiscal.com.br
