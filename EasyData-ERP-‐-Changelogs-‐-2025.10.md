# 📅 Resumo de Atualizações (Outubro/2025)

> Destaques do mês para usuários finais — o que muda na sua rotina e por quê.

---

## 🚀 Principais destaques

- **Plataforma atualizada para .NET 9.0**: mais desempenho e segurança em todo o sistema. 
- **Impressão Não Fiscal**: biblioteca de comunicação atualizada — emissão mais estável.
- **Busca de Preços turbinada**: configuração para exibir preço unitário final, ampliar imagem e copiar link, além de ajuste no estoque por filial. 
- **MDFe & CT-e**: impressão do MDFe corrigida; CT-e ganhou filtro de “não autorizados” e correções em processamento em lote e financeiro. 
- **Pedidos/PDV**: bloqueios que evitam erros (importar orçamento já vinculado, desconto com pagamento já adicionado, substituição de itens no PDV não altera o pedido).
- **Logs & Governança**: modelo de logs reestruturado, envio para Telegram no update do banco, inclusão do PDV1 nos logs.
- **Planos & Módulos**: base para controle por assinatura, organização do menu por módulos e ajuste de mensagens de permissão.

---

## 🧾 Experiência de venda

- **Desconto total**: ao aplicar desconto pelo valor total, o sistema desconsidera descontos/acréscimos prévios.
- **PDV**: bloqueio de desconto ao finalizar com pagamento já lançado; no PDV1/PDV2, substituir itens não replica mais no pedido. 
- **Importação de Orçamento**: impedida quando já está vinculado a venda/pedido.

---

## 📦 Compras, Estoque e Conferência

- **Assistente de Compras**: filtro de código corrigido; histórico prioriza dados do pedido.  
- **Contagem de Estoque**: digitar quantidade e salvar sem tabular agora registra corretamente. 
- **Conferência**: etiqueta de pedido/bonificação corrigida; conferência rápida exibe volumes.

---

## 🚚 Fiscal (NF-e/NFC-e/MDFe/CT-e)

- **MDFe**: impressão corrigida.
- **CT-e**: filtro “não autorizados”, correções em processamento em lote e edição financeira.
- **NFC-e**: impressão em impressora não fiscal corrigida em casos de desconto; campo “Protocolo” ajustado.

---

## 🔐 Acesso, Licenças e Logs

- **Runtime .NET 9.0** (base técnica).
- **Licenças**: mudança na API e correções de bloqueio de versão liberada.
- **Logs**: reestruturação do modelo, melhorias de mensagens e envio para Telegram no update de banco.

---

## 🗄️ Banco de Dados (amostras)

- **Views atualizadas** durante o mês: `QS_ASSISTENTE_COMPRAS`, `VW_ORCAMENTOS`, `VW_USUARIO_PERMISSOES`, `VW_ORCAMENTOS_ITENS`, `QS_PREVENDA_GERAL_NAO_CANCELADOS`, `QS_CONFERENCIA`, `VW_MOV_ESTOQUE_SAIDA`. Consulte cada release para a lista completa.

---

## ✅ O que conferir com a sua equipe

- **Vendas/PDV**: novo comportamento de desconto total e bloqueios de fluxo.
- **Fiscal**: rotinas de MDFe/CT-e/NFC-e após as correções. 
- **Governança**: planos/módulos e permissões exibidas no menu.

> Fonte: página “EasyData ERP - Changelogs - 2025.10” (Wiki). Para ver cada release do mês com todos os detalhes, acesse a página original.


---

## **🚀 1.7.1361** – *31/10/2025*  
**Novidades & Melhorias**  
- 🔑 **Ativação**: correção no **processo de ativação inicial** do sistema.  
- 🔐 **Permissões**: menu volta a **exibir o botão** correto quando o usuário **não possui** determinada permissão.  
- 📏 **Unidades**: campo passa a **aceitar mais de 3 caracteres**.  
- 🗃️ **Banco de Dados (CONFIG_LISTA)**: melhoria no **insert** para maior estabilidade dos cadastros.  
- 💸 **Descontos**: correção ao **digitar valor total** diretamente na **tela de desconto**.  
- 🧾 **Produtos**: **bloqueio** para inserir **código de barras de quantidade** antes de **salvar o produto**.  
- 🧾 **Pedido**:  
  - **bloqueio de exclusão** quando houver **itens importados para NFC-e**;  
  - ao **adicionar financeiro**, mantém a **condição de pagamento selecionada**;  
  - correção que evitava **retornar** para a condição anterior ao **inserir financeiro**;  
  - **bloqueio** de **alteração da tabela de preço** quando houver **produto sem preço** na tabela escolhida.

---
## **🚀 1.7.1360** – *30/10/2025*  
**Novidades & Melhorias**  
- 🧩 **Módulos & Planos**: ajustes na configuração de **módulos** e **planos** para aprimorar o controle por assinatura.
- 🔔 **Logs**: melhoria na **mensagem de log** para deixar o monitoramento mais claro.
- 🧰 **Menu / SQL (Funções)**: as funções **Recalcular Estoque** e **Recalcular Regras de Cálculo** foram **movidas** para a **aba Funções** na tela de **SQL**, organizando melhor as ações administrativas.  

---
## **🚀 1.7.1359** – *30/10/2025*  
**Novidades & Melhorias**  
- 🔐 **Licenças**: mudança na **API de licença**.
- 🔔 **Logs**: melhoria no **envio de logs**.
- 🛒 **PDV1**: ao substituir itens, as alterações **não são replicadas** para o **pedido**.
- 🛒 **PDV2**: ao substituir itens, as alterações **não são replicadas** para o **pedido**.
- 🔔 **Logs**: inclusão do **PDV1** nas **mensagens de logs**.

---
## **🚀 1.7.1358** – *29/10/2025*  
**Novidades & Melhorias**  
- 🔐 **Login**: correção na **obrigação de versão** ao autenticar.
- 🏷️ **Desconto**: ao aplicar **desconto pelo valor total**, o sistema **desconsidera descontos/acréscimos existentes** (tela de desconto corrigida).
- 🔗 **Integração Mercos**: criado **campo para limitar casas decimais** no envio via **API**.
- 🔐 **Permissões/Planos**: envio da **view de controle** de **módulos** e **planos** (base para governança por plano).
- 🧭 **Módulos**: **organização** dos **botões do menu** por módulo (navegação mais intuitiva).
- 🧮 **Funções SQL (Auditoria)**: criada **função** para **criar/excluir triggers de auditoria** do SQL.
- 💲 **Preço de Produtos**: quando a **tabela de preço** estiver **0**, o sistema **retorna preço 0** (padronização).
- 🧾 **Pedido/PDV1/PDV2**: **bloqueio** para **importar orçamento** já **vinculado** a um pedido/venda.
- 🧾 **Orçamento**: criada **função de importar orçamento** (fluxo mais direto).
- 🚚 **CT-e**:  
  - criado **filtro de “não autorizados”**;
  - correção ao **editar financeiro** alterando **data de vencimento**;
  - correção ao **processar CT-e em lote** (não travar fechamento do carregamento).
- 🧾 **Faturamento / Pedido**: correção ao **editar financeiro** alterando **data de vencimento**; validação quando **condição/forma de pagamento** não estiver liberada para o cliente.
- 🔔 **Logs**: criada **função de logs para Telegram** no processo de **atualização do banco**.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_USUARIO_PERMISSOES`  
  - `VW_ORCAMENTOS`

---
## **🚀 1.7.1357** – *27/10/2025*  
**Novidades & Melhorias**  
- 🏷️ **Conferência**: correção no **arquivo de etiqueta** para **impressão de pedido/bonificação**. 
- 🗃️ **Banco de Dados**: adicionada a coluna **Total Unitário**. 
- 🧾 **Faturamento (NF-e)**: **ordenação por vencimento** na listagem de **duplicatas**.
- 📑 **Relatórios**: impressão corrigida em relatórios com dependência de **Windows.Forms**.
- 🧾 **Extrato Bancário**: ajuste no **texto de exclusão** de selecionados (mensagem mais clara).
- 🧩 **Planos & Módulos**: criado **vínculo no banco de dados do cliente** (base para controle por plano). 
- 📋 **Listagens**: ajuste no **copiar** para resolver erro ao colar no **Excel**.
- 🔎 **Pesquisa Avançada**: **tela ampliada** para melhor visualização.
- 🧾 **NFC-e**: correção na **consulta** quando a NFC-e **não possui dados de IBS/CBS**.
- 🗂️ **Scripts**: **separação do script de NCM** (organização/manutenção).  
- 🧾 **Faturamento**: ao **importar Orçamento**, trazer **Informação Adicional do produto** conforme a **configuração**.
- 🏷️ **Conferência (Saída)**: correção da **conferência rápida** para **exibir os volumes** na etiqueta.
- 🔐 **Licença**: correção ao **registrar pela tela de login** digitando o **CNPJ**.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `QS_PREVENDA_GERAL_NAO_CANCELADOS`  
  - `QS_CONFERENCIA`  
  - `VW_MOV_ESTOQUE_SAIDA`

---
## **🚀 1.7.1356** – *23/10/2025*  
**Novidades & Melhorias**  
- 🏷️ **Formação de Preço**: correção na **mensagem de confirmação ao salvar**, evitando ambiguidades no fluxo. 
- 📝 **Orçamento**: ajuste na **view de itens** para exibir os dados corretamente.

**Banco de Dados**  
Atualizações nas views:  
- `VW_ORCAMENTOS_ITENS`.

---
## **🚀 1.7.1355** – *23/10/2025*  
**Novidades & Melhorias**  
- 🏷️ **Busca Preço**: correção no **carregamento do estoque** do **primeiro produto** selecionado ao aplicar filtro.
- 💰 **Formação de Preço**: ao alterar dados, a **mensagem de confirmação** passa a aparecer **acima da tela** corretamente.
- 📦 **Contagem de Estoque**: ao **digitar a quantidade** do item na listagem e **salvar sem tabular**, o valor agora **fica registrado**.
- 📝 **Orçamento**: criada **função de informação adicional** nos itens.
- 🔄 **Pedido**: na **importação do orçamento**, trazer as **informações adicionais** dos itens.
- 🛒 **PDV**: **bloqueio de desconto** ao **finalizar a venda** quando já houver **pagamento adicionado**.
- 🧾 **Extrato Bancário**: criada **função para excluir registros**.

**Banco de Dados**  
Atualizações nas *views*:  
- `VW_ORCAMENTOS_ITENS`.

---
## **🚀 1.7.1354** – *22/10/2025*  
**Novidades & Melhorias**  
- 🚚 **CT-e**: correção para que, ao **adicionar NF-e manualmente**, o documento **seja levado ao XML** do CT-e. 
- 🔁 **Transferência entre Filiais**: ajuste na **listagem** para **impedir geração incompleta** das transferências.
- 🧮 **Comissão**: criado **módulo de permissão** dedicado.
- ✉️ **E-mail**: **removido o timer** que atualizava o **status dos e-mails** no cabeçalho do sistema (**teste de desempenho**).

**Banco de Dados**  
- Atualizações nas views:  
  - `QS_MOV_ESTOQUE_SAIDA_INTEGRACAO`.

---
## **🚀 1.7.1353** – *22/10/2025*  
**Novidades & Melhorias**  
- 🧾 **Pedido**: correção na **exclusão de pedido** quando **não há cliente informado**.  
- 🔐 **Login**: mensagem ajustada para o caso de **sem conexão com o banco de dados**.  
- 🚚 **Romaneio**: correção na **emissão de notas** para informar corretamente o **peso bruto**.  
- 🧾 **NFC-e**: correção na **impressão em impressora não fiscal** quando existe **desconto** no documento.

---
## **🚀 1.7.1352** – *22/10/2025*  
**Novidades & Melhorias**  
- 🚚 **MDFe**: **correção na impressão** do Manifesto Eletrônico de Documentos Fiscais, garantindo emissão e conferência sem falhas.

---
## **🚀 1.7.1351** – *21/10/2025*  
**Novidades & Melhorias**  
- 🧱 **Runtime**: atualização da plataforma para **.NET 9.0**, trazendo ganhos de performance, segurança e compatibilidade para os módulos do sistema.

---
## **🚀 1.7.1350** – *21/10/2025*  
**Novidades & Melhorias**  
- 🔎 **Busca Preço**: correção no **carregamento do estoque de filiais** na consulta. 
- 🏷️ **Busca Preço**: nova configuração para **exibir ou não o preço unitário final**.
- 🖼️ **Busca Preço**: adicionadas as funções de **expandir a imagem do produto** e de **copiar o link da imagem** — facilitando conferência e compartilhamento.
- 🛒 **Assistente de Compras**: **correção no filtro de código**, garantindo resultados precisos. 

**Banco de Dados**  
Atualizações nas views:  
- `QS_ASSISTENTE_COMPRAS`.


---
## **🚀 1.7.1349** – *21/10/2025*  
**Novidades & Melhorias**  
- 🖨️ **Impressão Não Fiscal**: atualização da **biblioteca de comunicação** com impressoras não fiscais.
- 🛒 **Assistente de Compras**: busca de histórico passa a **priorizar os dados do pedido**. 
- 🔐 **Licenças**: correção no **bloqueio de versão liberada**.
- 🛒 **Assistente de Compras**: **correção no filtro de fornecedor** e inclusão do **filtro “Fornecedor Razão”**.
- 🧾 **NFC-e**: **correção no campo “Protocolo”** para emissão estável.

**Banco de Dados**  
Atualizações nas views:  
- `QS_ASSISTENTE_COMPRAS`  
- `VW_VENDAS_GERAL`  
- `VW_VENDAS_EVOLUCAO`  
- `VW_PREVENDA_GERAL`  
- `VW_PREVENDA_EVOLUCAO`

---
## **🚀 1.6.1348** – *16/10/2025*  
**Novidades & Melhorias**  
- ✉️ **E-mails**: melhoria no **gerenciamento de memória** do serviço de **lista de e-mails**, tornando o envio mais estável. 
- 🏷️ **Ajustar Preço**: nova configuração para aplicar o **ajuste** como **desconto** ou **acréscimo**, conforme a sua política comercial.

---
## **🚀 1.6.1347** – *14/10/2025*  
**Novidades & Melhorias**  
- 🧾 **NF-e (BA)**: alteração da **comunicação de assíncrona para síncrona** para o **estado da Bahia**, tornando o retorno da autorização mais direto e previsível.

---
## **🚀 1.6.1346** – *13/10/2025*  
**Novidades & Melhorias**  
- 🧾 **NFC-e**: quando o **FCP** for **zero**, os **campos não são enviados** no **XML**, evitando rejeições por informação indevida.

---
## **🚀 1.6.1345** – *13/10/2025*  
**Novidades & Melhorias**  
- 🧾 **Faturamento**: enviados **novos campos** na tabela de faturamento (estrutura de dados preparada para os próximos recursos de emissão/integração).

---
## **🚀 1.6.1344** – *13/10/2025*  
**Novidades & Melhorias**  
- 🌐 **Área do Cliente**: correção na **função que obriga versão mínima** para o cliente, garantindo compatibilidade e bloqueio adequado quando a versão instalada está abaixo do requerido.

**Banco de Dados**  
- *Sem alterações nesta versão.*  

---
## **🚀 1.6.1343** – *10/10/2025*  
**Novidades & Melhorias**  
- 📦 **MDe**: **correção do schema** da **Manifestação do Destinatário**, garantindo validação e envio sem rejeições.

---
## **🚀 1.6.1342** – *10/10/2025*  
**Novidades & Melhorias**  
- 🧾 **Relatórios**: criada a função para **editar arquivo de relatório personalizado**.
- 🧾 **Faturamento**: adicionados os campos **Tipo NF Débito** e **Tipo NF Crédito**.
- 📦 **MDe**: **correção de schema** da **Manifestação do Destinatário**.
- 🧾 **Pedido**: **correções** no fluxo de **alteração da tabela de preço**.
- 🧾 **Orçamento**: **correções** no fluxo de **alteração da tabela de preço**.

---
## **🚀 1.6.1341** – *10/10/2025*  
**Novidades & Melhorias**  
- 🧾 **Pedido**: bloqueio para **alterar cliente** quando a **tabela de preço** é diferente.
- 🧾 **Orçamento**: bloqueio para **alterar cliente** com **tabela de preço** distinta.
- ⚙️ **Permissões (Pedido/Orçamento)**: criada **permissão específica** para o **campo “Tabela de Preço”**.
- 🔄 **Pedido/Orçamento**: criada **função de alteração** da **tabela de preço**.
- 🔗 **Integração Mercos**: definido **limite de 10 casas decimais**.
- 🧾 **NF-e — Schemas**: correção no **schema da Carta de Correção**.
- 🛒 **PDV (TEF)**: correção na chamada do **TEF** para **cartão de crédito e débito**.
- ✉️ **E-mails**: melhoria na **notificação** da lista de e-mails, **contando apenas os pendentes**. 

---
## **🚀 1.6.1340** – *09/10/2025*  
**Novidades & Melhorias**  
- 🛒 **Compras**: ao **importar XML** usando **cadastrar em lote**, o sistema agora **vincula o código do fornecedor** quando cria o produto.
- 🧾 **NFC-e**: **corrigido** o **filtro de contingências**.
- 🧾 **NFC-e**: **criado** filtro para **“inutilizadas”**, facilitando auditoria.  
- 📎 **Anexos**: **novos campos** adicionados para atender o **EasyData Entregas**.
- 🧾 **Fiscal**: **correções de schemas** para emissão mais estável.
- 💵 **Contas a Pagar**: na **baixa parcial**, ao **registrar**, os **campos de preenchimento** são **limpos automaticamente**.

---
## **🚀 1.6.1339** – *09/10/2025*  
**Novidades & Melhorias**  
- ✉️ **E-mails**: criação de **fila de envio em 2º plano** para evitar concorrência; adicionado **bloqueio** para não fechar o sistema enquanto houver envios pendentes.  
- 🛒 **PDV1**: correção para que **atalhos não funcionem** quando o **caixa estiver fechado**.  
- 💵 **Contas a Pagar**: **bloqueada a baixa parcial** quando o título é em **dólar** e a **cotação** não foi informada.  
- 🧾 **NFC-e (RTC)**: atualização dos **tributos da Reforma Tributária** ao **processar contingência**.  
- 🧾 **NF-e / NFC-e**: preenchimento dos campos **`vItem`** e **`vNF`** **somente** quando houver **regras da RTC** aplicáveis.  

---
## **🚀 1.6.1338** – *08/10/2025*  
**Novidades & Melhorias**  
- 🔐 **Licenças**: correções no **gerenciamento de licenças**. 
- 🧾 **NFC-e**: ajuste nas **mensagens de rejeição**. 
- 🧾 **Faturamento**: ao **importar o pedido**, o **vendedor do pedido** passa a ser carregado automaticamente na tela.
- 🧾 **Faturamento**: ao **inserir o financeiro**, o **vendedor selecionado** é vinculado ao **título gerado**. 
- 💵 **Contas a Pagar**: melhoria na **visualização dos campos de dólar**. 
- 👤 **Usuários**: correção para **carregar a senha web** ao abrir o cadastro.  
- 👤 **Usuários**: correção no **filtro “permitido/negado”** nas permissões. 

**Banco de Dados**  
Atualizações nas views:  
- `VW_CONTAS_PAGAR`.

---
## **🚀 1.6.1337** – *08/10/2025*  
**Novidades & Melhorias**  
- 🚚 **CT-e**: correção no **cancelamento** do conhecimento de transporte.
- 👤 **Usuários**: criado **campo de senha web** com **criptografia específica** para uso em apps via **API Oficial**; correção ao abrir o cadastro quando o **webservice não está configurado**. 
- 🚚 **Conhecimento de Frete**: ajuste no **número de parcelas**.  
- 💵 **Contas a Pagar**:  
  - vínculo da **conciliação** na **baixa parcial** corrigido;  
  - correção no **cálculo do dólar** em baixas parciais;  
  - vínculo do **usuário** ao gerar títulos nas telas **NF-e de Entrada, CTe, Mov. de Estoque (Entrada) e Ordem de Fornecimento**.
- 🧾 **Faturamento**: na **importação de Entrega Futura**, itens passam a **não impactar o estoque gerencial**. 
- 🧮 **Tributação (Entrada)**: quando a **alíquota personalizada** vem **sem base no XML**, o sistema **calcula a base** de acordo com o tributo.
- 🔐 **API de Licenças**:  
  - busca de **informativos** ajustada para a **nova API**;  
  - **bloqueio de permissões por plano**;  
  - função para **baixar configs por MAC** na instalação;  
  - **bloqueio de dispositivo por CNPJ**;  
  - **exceção** para máquinas com acesso a **todos os CNPJs**.
- 📷 **EasyData Scan**: alterado o **padrão do QR Code**.

---
## **🚀 1.6.1336** – *03/10/2025*  
**Novidades & Melhorias**  
- 🏷️ **Busca Preço**: ao abrir, o **campo de imagem** não aparece indevidamente.  
- 💳 **PDV**: integração chama o **TEF** para pagamento **PIX**.  
- 🧾 **Faturamento**: **aviso** ao tentar emitir **NF fora do prazo**.  
- 🧾 **Faturamento**: incluído o **CSAT 150** para **autorização de NF-e**.  
- 👤 **Usuários**: correção na **mensagem de permissões** ao editar e salvar.  
- 🚚 **Conhecimento de Frete**: adicionado **campo “Forma de pagamento”**.  
- 📥 **Nota Fiscal de Entrada**: inclusão correta do **plano de contas** no **Contas a Pagar**.  
- 🧾 **Pedido**: **bloqueio** para evitar **duplicar entrega** ao liberar o pedido.  
- 📦 **Produtos**: mantida a regra para **não enviar “smartphone”** por padrão.  
- 🚚 **Conhecimento de Frete**: correções no **vínculo de categorias e subcategorias de despesas**.  
- 🧮 **NF-e / NFC-e**: correção do **cálculo do `vItem`**.  
- 💵 **Contas a Pagar**: na **baixa parcial**, quando **dólar zerado**, existe **botão** para **trazer cotação**.  
- 💵 **Contas a Pagar**: correção no **cálculo do “Valor Corrigido Dólar”** (view).  
- 🧾 **Ordem de Fornecimento**: ao digitar **produto desativado/inexistente**, exibe **mensagem** informativa.  
- 🛒 **Compras**: ao criar **novo** com um registro já aberto, a **aba Financeiro** agora **atualiza**.  
- 🧾 **Orçamento**: ao trocar item com **desconto existente**, mantém o **percentual** e **recalcula** o **R$**.  
- 🛒 **PDV**: correção no **bloqueio de desconto** ao **selecionar cliente** com desconto aplicado.  
- 🚚 **Entrega**: ajustes nas **edições de itens** em **entrega parcial**. 

**Banco de Dados**  
Atualizações nas views:  
- `VW_CONTAS_PAGAR`. 


---
## **🚀 1.6.1335** – *02/10/2025*  
**Novidades & Melhorias**  
- 💵 **Contas a Pagar**: correções quando a **cotação do dólar** vinha **zerada** (na geração e na baixa) e ajuste no **totalizador** da listagem.
- 💵 **Contas a Pagar**: melhoria na visualização dos **valores em dólar** no detalhe do título.
- 🛑 **Cancelamento Automático**: agora verifica se **existe entrega parcial** antes de cancelar. 
- 📦 **Produtos**: correção para **não enviar “smartphone”** por padrão. 
- 🧾 **Ordem de Fornecimento**: se informar um **produto desativado**, o sistema **limpa o código** em edição.  
- 🧾 **Contas a Pagar**: inclusão do **plano de contas** ao gerar o título. 
- 🧾 **Pedido**: ao **cancelar/excluir** o pedido, a **entrega** vinculada é **excluída** corretamente. 
- 🛒 **PDV**: bloqueio de **desconto** passa a **validar** quando o cliente é alterado após aplicar desconto nos itens. 
- 📝 **Orçamento**: respeita a configuração para **não permitir itens repetidos**. 
- 🏷️ **Lotes**: cálculo passa a considerar **movimentos de estoque** (entrada/saída) e permite **criar novos lotes** na **entrada**. 
- 🗺️ **Cidades**: adicionada **Balneário Rincão – SC**.  

**Banco de Dados**  
Atualizações nas views:  
- `VW_PREVENDA_ITENS`  
- `QS_PREVENDA_LUCRATIVIDADE_GERAL`  
- `QS_VENDAS_LUCRATIVIDADE_GERAL`  
- `QS_FATURAMENTO_LUCRATIVIDADE_GERAL`  
- `QS_FATURAMENTO_LUCRATIVIDADE_GERAL_UNION`  
- `QS_LOTES_MOV_ESTOQUE_ENTRADA`  
- `QS_LOTES_MOV_ESTOQUE_SAIDA`  
- `QS_LOTES_ESTOQUE_UNION`

---
## **🚀 1.6.1334** – *01/10/2025*  
**Novidades & Melhorias**  
- 🗄️ **Banco de Dados**: correção no processo de **atualização**, garantindo execução estável.  
- 📦 **Produtos**: nova configuração para **não enviar “smartphone” por padrão** no cadastro do produto.  
- 🧾 **Ordem de Fornecimento**: ao **editar um item**, a **descrição, unidade e valor** são atualizados corretamente.  
- ✉️ **Pedido Externo**: **correção no envio de e-mail** pela impressão do pedido.  
- 🖨️ **Tela de Impressão Geral**: **tratamento ao enviar e-mail** quando o relatório **não tem nome definido**.  
- 🚚 **Romaneio**: possibilidade de **imprimir pedidos em lote**.  
- 🔎 **Busca Preço**:  
  - adicionadas tabelas de preço **D, E e F**;  
  - campo para **imagem do produto**;  
  - exibição do **valor unitário** de cada tabela com o **desconto máximo do usuário** já aplicado.  
- 🧾 **Pedido**:  
  - na **importação do orçamento**, trazer as **informações de metragem** dos produtos;  
  - na **importação do orçamento**, trazer também a **observação** do orçamento;  
  - **bloqueada a exclusão/cancelamento** do pedido quando houver **entregas parciais vinculadas**.  
- 🛒 **PDV**: aplicada corretamente a regra de **bloqueio de desconto** por cliente (PDV1 e PDV2).  
- 🧾 **Faturamento**:  
  - **importar mais de um orçamento** para o faturamento;  
  - **NF-e de entrega** passa a considerar os **descontos** de acordo com a **quantidade parcial** entregue;  
  - **entrega parcial** não contabiliza **estoque gerencial**;  
  - correção na **geração de parcelas** quando houver **formas de pagamento diversas com valores diferentes**.  
- 🧮 **CFOP**: configuração para **definir cálculo de DIFAL**.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_ENTREGA_ITENS`  
  - `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS_TRANSACOES`  
  - `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS`  
  - `VW_PEDIDO_EXTERNO`
