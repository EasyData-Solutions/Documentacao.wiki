# 🏷️ Versões Principais (Major Versions)

> Visão geral das **mudanças estruturais** por versão principal.  
> Para detalhes por versão menor/patch, consulte a página **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)** ou a Wiki de releases.

---

## 🟩 1.7 — Plataforma & Dispositivos
**O que mudou**
- 🔌 **Impressoras Não Fiscais**: troca/atualização da **biblioteca de comunicação**.
- 🧱 **Runtime**: atualização de plataforma para **.NET 9.0**.

**Impacto**
- Mais **estabilidade** e **compatibilidade** na impressão não fiscal.  
- Ganho de **performance** e recursos do .NET 9.

**Ações recomendadas**
- Atualizar **drivers**/firmware das impressoras quando aplicável.  
- Validar perfis de impressão em ambientes **PDV** e **retaguarda**.

---

## 🟨 1.6 — Tributação & Assinaturas
**O que mudou**
- 🏛️ **Reforma Tributária do Consumo**: ajustes de regras e campos fiscais.
- 🧑‍💼 **Planos/Módulos por Cliente**: controle por **plano contratado**.

**Impacto**
- Base fiscal preparada para novas exigências legais.  
- **Permissões** e recursos passam a respeitar o **plano** do cliente.

**Ações recomendadas**
- Revisar **parametrizações fiscais** (RTC/FCP/CFOP) e validar cenários-chave.  
- Conferir **perfis de acesso** e módulos habilitados por **plano**.

---

## 🟦 1.5 — Nova Identidade Visual
**O que mudou**
- 🎨 **Design do Sistema**: adoção de um **novo padrão visual** (telas e componentes).

**Impacto**
- Experiência mais **limpa** e **consistente**; melhorias de usabilidade.

**Ações recomendadas**
- Verificar **trechos customizados** (relatórios, impressões) para aderência ao novo padrão.

---

## 🟪 1.4 — Varejo & Documentos Fiscais
**O que mudou**
- 🛒 **PDV 2**: introdução de um **novo modelo de PDV**.
- 🧾 **CFe**: suporte ao **Cupom Fiscal eletrônico**.

**Impacto**
- Operação de frente de loja mais **ágil** e **robusta**; cobertura fiscal ampliada.

**Ações recomendadas**
- Homologar **impressoras fiscais** e validar rotinas do **PDV2**.

---

## 🟧 1.3 — Logística & Transporte
**O que mudou**
- 🚚 **CT-e**: criação do **Conhecimento de Transporte eletrônico**.

**Impacto**
- Emissão/gestão de **documentos de transporte** integrada ao ERP.

**Ações recomendadas**
- Parametrizar **transportadoras**, CFOP e **regras de frete**.

---

## 🟫 1.2 — Relatórios Sob Medida
**O que mudou**
- 📑 **Relatórios Personalizados**: novo **modelo** para composições sob demanda.

**Impacto**
- Mais **flexibilidade** em relatórios e impressões.

**Ações recomendadas**
- Mapear relatórios críticos e migrar para o **modelo personalizado**.

---

## 🟥 1.1 — Base Tecnológica
**O que mudou**
- 🧱 **Runtime**: atualização para **.NET 7.0**.

**Impacto**
- Melhora de **performance** e **segurança** de base.

**Ações recomendadas**
- Garantir compatibilidade de **plugins** e **extensões**.

---

## 📌 Notas
- **Compatibilidade**: versões principais podem exigir **validação** de integrações (API, impressoras, TEF, drivers).  
- **Releases menores/patches**: consulte o **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)** para correções e incrementos contínuos.

# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyData**.  
Fique por dentro e aproveite ao máximo os recursos! 🚀  

---
## **🚀 1.7.1363** – *03/11/2025*  
**Novidades & Melhorias**  
- 🧾 **Faturamento**: ao **processar a NF-e**, o sistema **não vincula o caixa** quando o **título já estiver vinculado** a outro caixa — evita duplicidade e inconsistências.
- 🔔 **Logs**: **reestruturação** do modelo de **logs**, deixando o acompanhamento técnico mais claro e confiável. 
- 🧾 **Pedido**: **correção** no **carregamento da Condição de Pagamento**, garantindo seleção e exibição corretas. 

---
## **🚀 1.7.1362** – *03/11/2025*  
**Novidades & Melhorias**  
- 🏭 **Ordem de Produção**: melhoria no **processo de carregamento** para a **finalização da ordem** (fluxo mais estável).
- 🧾 **Pedido**: **correção** no **carregamento do campo Condição de Pagamento**.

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

---

# 📅 Resumo de Atualizações (Setembro/2025)

> Consolidado das melhorias e correções publicadas em **setembro de 2025**.  
> Para detalhes completos, acesse as notas de cada versão nos links rápidos abaixo.

---
## **Novidades & Melhorias (destaques do mês)**

- 🧾 **Fiscal (NF-e / NFC-e / RTC)**
  - **FCP** (incl. **FCP ST**) integrado ao cálculo da **NFC-e** e ajustes no **Romaneio** para valores de FCP.
  - Inclusão de **novos campos de finalidade** na **NF-e** e parametrização para **Reforma Tributária** (destacar novos tributos).
  - Correção de **sobreposição de status** na **NFC-e** e ajuste da tag **`cMunFGIBS`**.
  - Atualização em lote das **regras de NCM** para **NF-e**.

- 💳 **Pagamentos & Integrações**
  - **PIX (BB)**: validação de **certificados** armazenados no banco de dados corrigida.
  - **Mercos Pay**: integração com **Pagamentos** do Mercos; no **Pedido Externo**, criado **status de pagamento integrado**.

- 💼 **Financeiro (CR/CP)**
  - **Contas a Receber**: bloqueio de **renegociação** para títulos **baixados** e vínculo automático do **terminal** ao título gerado pelo faturamento.
  - **Contas a Pagar**: baixa **parcial** corrigida (cenários sem usuário selecionado) e **cotação do dólar em tempo real** no módulo.

- 🛍️ **Pedido / Orçamento / Pedido Externo**
  - **Calculadora de M²** adicionada ao **Orçamento** e corrigida no **Pedido** (inclusive acionamento automático por código).
  - **Pedido Externo**: geração respeita **regras de cálculo condicional**; opção para **bloquear pedidos**; máscara no campo **Limite de Crédito**.
  - **Importações**: do **Orçamento → Faturamento** trazendo **metragem** e **observações**.

- 🧾 **Faturamento & Entrega**
  - Preparação para **controle de permissões por plano** e definição de **status padrão**.
  - **NF de entrega** considera **descontos proporcionais** à **quantidade parcial**; entrega parcial não impacta **estoque gerencial**.
  - **Conferência de Pedido**: mensagens e bloqueios lapidados (bloqueio só na finalização quando aplicável).

- 🛒 **PDV**
  - Motivo de **contingência offline** definido automaticamente (com validação de caracteres mínimos).
  - Correções no **vencimento do PIX** (prevenção de loop) e **bloqueio de desconto por cliente** (PDV1/PDV2).

- 🚚 **Romaneio & Entrega**
  - **Impressão em lote** de pedidos; correção na **impressão detalhada** do romaneio.
  - **Lotes habilitados** para produtos em **Entrada** e **Saída**.
  - **Bloqueio** para **excluir entrega faturada**; se excluir a entrega, o pedido é **liberado** para nova entrega.

- 👥 **Usuários & Acessos**
  - Exibição da **versão no login** (mesmo offline) e **aba “Vendas Externas”** nas configurações do usuário.
  - **Bloquear desconto na venda** por cliente, com **atualização em lote** (clientes).

- 📦 **Produtos & Busca de Preços**
  - Busca de preços com tabelas **D/E/F**, **imagem do produto** e exibição do **valor unitário** com **desconto máximo** do usuário.
  - Configuração para **não enviar “smartphone” por padrão** no cadastro.

---

## 🗄️ Banco de Dados & Infra

- **Atualizações/Migrações**: estabilidade reforçada nos **scripts de update**; correções em **CONFIG_LISTA**.
- **Views** (amostras relevantes do mês):  
  `VW_TRIBUTACAO_NCM_DESCRICAO`, `VW_TRIBUTACAO_REFORMA_TRIBUTARIA`,  
  `VW_FATURAMENTO_ITENS`, `VW_FATURAMENTO_GERAL_CALC`, `VW_CONTAS_PAGAR`,  
  `VW_ENTREGA_ITENS`, `VW_ENTREGA_PEDIDO`, `VW_ENTREGA_SALDO`,  
  `VW_PEDIDO_EXTERNO`, `QS_ASSISTENTE_COMPRAS`,  
  `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS`, `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS_TRANSACOES`,  
  `VW_ORCAMENTOS_ITENS`, `QS_CLIENTES_POSITIVADOS`, `QS_PREVENDA_LUCRATIVIDADE_GERAL`.

> Observação: a lista acima destaca as principais *views* alteradas; consulte cada release para a relação completa.

---

## 🧭 Recomendações rápidas

- Treinar equipe em **Entrega Parcial**, **impressão em lote** e **novos bloqueios** do fluxo de entrega.  
- Validar cenários de **NF-e/NFC-e** (campos de finalidade, **cMunFGIBS**, FCP) e **parametrização RTC**.  
- Revisar **perfis de desconto** por cliente e aplicar a **atualização em lote** quando necessário.  
- Para **Mercos Pay**, alinhar fluxo de **pedido externo + status financeiro** com a equipe de cobrança.

---

## **🚀 1.6.1333** – *30/09/2025*  
**Novidades & Melhorias**  
- 🛍️ **Pedido Externo**: nova opção para **bloquear pedidos**, dando mais controle ao fluxo.  
- 🧾 **Faturamento**: inclusão de **status padrão** para faturamento, padronizando o processo.  
- 🤝 **Mercos Pay**: integração com a rota de **Pagamentos** do Mercos (pagamento integrado).  
- 🧍 **Pedido Externo**: criado **status de pagamento integrado** para acompanhar cobranças.  
- 👤 **Clientes**: **máscara** aplicada no campo **Limite de Crédito** (aba Financeiro) para evitar erros de digitação.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_PEDIDO_EXTERNO`  
  - `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS`  
  - `QS_PEDIDO_EXTERNO_PAGAMENTOS_INTEGRADOS_TRANSACOES`

---
## **🚀 1.6.1332** – *29/09/2025*  
**Novidades & Melhorias**  
- 🛒 **Assistente de Compras**: correção no **filtro de fornecedor**, retornando os resultados corretos.  
- 🧾 **NF-e / NFC-e**: ajuste na **tag `cMunFGIBS`** para emissão sem inconsistências.  
- 💵 **Contas a Pagar**: **cotação do dólar em tempo real** disponível diretamente no módulo.  
- 📦 **Movimento de Estoque – Saída**: **lotes habilitados** para produtos.  
- 📥 **Movimento de Estoque – Entrada**: **lotes habilitados** para produtos.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CONTAS_PAGAR`  
  - `QS_ASSISTENTE_COMPRAS`

---
## **🚀 1.6.1331** – *26/09/2025*  
**Novidades & Melhorias**  
- 🗄️ **Banco de Dados**: correção nas informações das **listas gerais (`CONFIG_LISTA`)**, garantindo dados consistentes nas telas e relatórios.

**Banco de Dados**  
- Atualizações nas *views*:  
  - *Sem alterações nesta versão.*  

---
## **🚀 1.6.1330** – *26/09/2025*  
- **Release Removida**
---
## **🚀 1.6.1329** – *26/09/2025*  
**Novidades & Melhorias**  
- 🗄️ **Banco de Dados**: correção no processo de **atualização/migração**, garantindo execução estável do update em todos os ambientes.

**Banco de Dados**  
- Atualizações nas *views*:  
  - *Sem alterações nesta versão.*  

---
## **🚀 1.6.1328** – *26/09/2025*  
**Novidades & Melhorias**  
- 🔐 **Permissões**: preparação para **controle por plano**, abrindo caminho para regras mais granulares.  
- 🧾 **NF-e**: inclusão de **novos campos de finalidade**.  
- 🚚 **EasyData Entregas**: **QR Code** atualizado para a **nova versão da API**, garantindo leitura sem falhas.  
- 🧰 **Mensagens de erro**: correção quando duas mensagens apareciam ao mesmo tempo (botões **OK/Cancelar** voltam a responder) e melhorias no padrão de exibição.  
- 💼 **Contas a Pagar**:  
  - ajuste na **baixa parcial** quando não há usuário selecionado ao adicionar o financeiro;  
  - melhoria no **fluxo de exclusão** quando o título possui **baixa parcial** (comportamento mais coerente).  
- 👥 **Usuários**: nova aba **Vendas Externas** para configurar parâmetros dos usuários vinculados ao módulo.  
- 🏛️ **Reforma Tributária (RTC)**: parametrização para **destacar os novos tributos** nas **NF-e/NFC-e**.  
- 🧾 **NFC-e**: correção da **sobreposição de texto** no campo **Status**.  
- 🧾 **NCM**: **atualização em lote** das regras de **NF-e** e **NFC-e** para agilizar ajustes massivos.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_TRIBUTACAO_REFORMA_TRIBUTARIA`  
  - `VW_FATURAMENTO_ITENS`  

---
## **🚀 1.5.1327** – *10/09/2025*  
**Novidades & Melhorias**  
- 🛍️ **Pedido Externo**: geração de vendas agora **respeita regras de cálculo condicional**, evitando diferenças nos totais.
- 🧾 **Faturamento**: correção no **bloqueio de desconto por cliente** — a regra passa a ser aplicada de forma consistente.
- 🧾 **Faturamento**: ao processar a **NF**, o sistema **vincula ao caixa aberto**, facilitando o controle de caixa. 
- 👤 **Clientes (Atualização em lote)**: incluído o campo **“Bloquear desconto”** para padronizar políticas comerciais em massa.
- 🧮 **Orçamento (Impressão)**: ajustes de impressão exibem corretamente **largura × altura × quantidade de peças**.
- 🚚 **Entrega (Impressão)**: melhoria na impressão para mostrar **largura × altura × quantidade de peças** sem distorções.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_ENTREGA_ITENS`  
  - `VW_ENTREGA_PEDIDO`  
  - `VW_ENTREGA_SALDO`

---
## **🚀 1.5.1326** – *08/09/2025*  
**Novidades & Melhorias**  
- 🛒 **PDV**: prevenção de **loop** na mensagem de **vencimento do PIX**.  
- 🛒 **PDV**: bloqueio para **importar pedido cancelado** via atalho.  
- 💵 **Cabeçalho**: campo **Dólar** agora com **4 casas decimais**.  
- 👤 **Clientes**: habilitada a função **Bloquear desconto na venda** em **Pedido, Orçamento e Faturamento**.  
- 🧾 **Pedido**: **atalho de desconto** para agilizar concessões.  
- 🧾 **Orçamento**: **atalho de desconto** disponível.  
- 🧰 **Mensagens de erro**: correção quando há **duas mensagens** ao mesmo tempo (botões **OK/Cancelar** voltam a responder), com melhorias gerais.  
- 💼 **Contas a Pagar**: correção na **baixa parcial** quando **não há usuário selecionado** e validações ao adicionar financeiro.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_ORCAMENTOS_ITENS`  
  - `QS_CLIENTES_POSITIVADOS`  
  - `QS_PREVENDA_LUCRATIVIDADE_GERAL`  
  - `VW_FATURAMENTO_GERAL_CALC`


---
## **🚀 1.5.1325** – *04/09/2025*  
**Novidades & Melhorias**  
- 🧾 **Conferência de Pedido**: correção para **inserir itens após conferir todos os itens**; ajuste na **mensagem** ao tentar alterar **pedido faturado** (orientação mais clara).  
- 💳 **Cartões (Faturamento / Pedido / CT-e)**: **cálculo do 1º vencimento** agora considera os **dias do cartão selecionado**.  
- 💳 **Contas a Receber (Renegociação / Avulso)**: aplicado o mesmo **cálculo do 1º vencimento** com base nos **dias do cartão**.  
- 🚚 **Entrega Parcial**: **bloqueada a exclusão** quando a entrega **já estiver faturada**, preservando o fluxo fiscal.  

---
## **🚀 1.5.1324** – *04/09/2025*  
**Novidades & Melhorias**  
- 📦 **Contagem de Estoque**: importação de **arquivo de contagem**, agilizando o início das contagens.  
- 🛒 **PDV**: motivo de **contingência offline** definido automaticamente e **validação de mínimo de caracteres** ao finalizar em contingência.  
- 🧾 **NF-e / NFC-e (Cartões)**: correção do **CNPJ da operadora de cartão** no XML.  
- 🧩 **Contagem de Estoque**: suporte ao **cadastro de produtos novos com código zerado**.  
- ✅ **Conferência de Pedido**: bloqueio aplicado **somente na finalização** quando houver alterações em **pedido faturado** e no **Movimento de Estoque – Saída**.  
- 📄 **Romaneio**: correção na **impressão do romaneio detalhado**.  
- 🗃️ **Pedido (Impostos do Item)**: criado **índice único** para evitar duplicidades.  
- 👤 **Cliente**: adicionada opção de **IE isento** no cadastro.  
- 🚚 **Entrega**: bloqueio para **excluir entrega faturada**; ao excluir entrega, o pedido tem a flag **Entrega liberada** desmarcada.  
- 💳 **Cartões & Prazo/Parcelas**: ao selecionar **cartão**, os campos de **prazo/parcelas/intervalo** são **preenchidos automaticamente** e **desabilitados** em **Pedido, Faturamento, CT-e** e **Contas a Receber (Avulso/Renegociação)**.  
- 💸 **Cartões**: nova funcionalidade de **cartão antecipado**.  
- 💰 **Contas a Receber**: correção na **renegociação de títulos de filiais**.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CARTOES`

---
## **🚀 1.5.1323** – *02/09/2025*  
**Novidades & Melhorias**  
- 🧾 **Orçamento**: adicionada **Calculadora de M²** para facilitar o lançamento de itens que usam metragem (mais agilidade e menos erros).

---
## **🚀 1.5.1322** – *02/09/2025*  
**Novidades & Melhorias**  
- 🧾 **Pedido**: correção na **Calculadora de M²**, garantindo cálculos mais consistentes ao lançar itens.

---
## **🚀 1.5.1321** – *02/09/2025*  
**Novidades & Melhorias**  
- 🧾 **Faturamento / Contas a Receber**: ao processar a **NF-e**, o **terminal** utilizado passa a ser **vinculado automaticamente** ao título em **Contas a Receber** — facilita conciliação por terminal e relatórios financeiros. :contentReference[oaicite:0]{index=0}

---
## **🚀 1.5.1320** – *01/09/2025*  
**Novidades & Melhorias**  
- 💳 **Contas a Receber**: correção na **renegociação de títulos**, evitando inconsistências.  
- 🧾 **Faturamento**: ajuste na **Nota Técnica** para títulos **à vista** com vencimento no **mesmo dia**.  
- 🧾 **Faturamento**: ajuste na **Nota Técnica** para títulos de **Cartão/PIX**, com envio da **tag `card`** conforme especificação.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CONTAS_RECEBER`  

---
## **🚀 1.5.1319** – *01/09/2025*  
**Novidades & Melhorias**  
- 💳 **PIX (Banco do Brasil)**: correção na validação de **certificados** armazenados no **banco de dados**, garantindo confirmações de pagamento sem falhas.  
- 🗃️ **Banco de Dados**: ajuste no **vínculo** entre a *view* de **pré-venda itens** e o **saldo de entrega**, evitando divergências nos totais.  
- 🖨️ **Impressão**: atalho **CTRL+P** corrigido para acionar a **impressão** imediatamente.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_PREVENDA_ITENS`  

---
## **🚀 1.5.1318** – *01/09/2025*  
**Novidades & Melhorias**  
- 🚚 **Romaneio**: correção nos valores de **FCP** ao gerar as notas. :contentReference[oaicite:0]{index=0}  
- 🧾 **NCM**: inclusão dos campos **FCP** e **FCP ST** para regras da **NFC-e**. :contentReference[oaicite:1]{index=1}  
- 🧾 **NFC-e**: cálculo dos campos de **FCP** e **FCP ST** implementado. :contentReference[oaicite:2]{index=2}  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_TRIBUTACAO_NCM_DESCRICAO`

---
# 📅 Resumo de Atualizações (Agosto/2025)

> Consolidado das melhorias e correções publicadas em **agosto de 2025**.  
> Para detalhes completos, acesse as notas de cada versão.

---
## ⭐ Destaques do mês (Novidades & Melhorias)

- 💼 **Faturamento**
  - Importação de **Entrega Futura** e **Entrega Parcial** diretamente no faturamento.
  - **Liberação automática** dos registros de entrega ao **cancelar/inutilizar** documentos.
  - Ajustes e melhorias de **status** (Cancelada, Denegada, Inutilizada, Devolvida) e estabilidade no **Pagamento Integrado** (agrupamento de parcelas / chamada TEF DLL).

- 🧾 **Pedido & Pedido Externo**
  - **Custos dos itens** corrigidos no Pedido Externo (margens mais fiéis).
  - **Observação do cliente** visível na tela de pedido.
  - **Calculadora de M²** adicionada e com comportamento reinicial por item; acionamento automático ao lançar por código (quando configurado).
  - Promoções aplicadas corretamente **dentro do período**.

- 🚚 **Romaneio & Entrega**
  - Nova **aba de Entregas** no Romaneio e **status** refinados (Iniciado/Finalizado/Faturado).
  - **Bloqueio de edição** quando a entrega já está **faturada**; ao **excluir** entrega, o **pedido é liberado** para nova entrega.
  - Correções nos **totalizadores**, **geração de NFs de entrega** e **impressão em lote**.

- 🚛 **CT-e & MDF-e**
  - Ação **Abrir XML** (CT-e/MDF-e) para conferência rápida.
  - Emissão CT-e (ex.: **CST 60**) e **importação de CT-e** mais estáveis; correções em cenários de **romaneio com movimento de estoque** para MDF-e.

- 🗃️ **Compras, Estoque & NCM**
  - **Contagem de estoque**: importar produtos, editar quantidade em linha e correções na exclusão de itens.
  - **Compras**: bloqueio para excluir **título já baixado** (histórico preservado).

- 💳 **Financeiro**
  - Fluxo de **crédito do cliente** (devolução/exclusão) reestruturado.
  - **Contas a Receber**: títulos **baixados** bloqueados para **renegociação**.

- 🔐 **Acesso & Usabilidade**
  - **Versão do sistema** exibida no **login** mesmo **sem conexão** com o banco.
  - Envio do **alias** das permissões e controle **“Bloquear edição do cliente”**.

---

## 🧩 Banco de Dados
**Atualizações nas *views* (amostra do mês):**  
`VW_PREVENDA_GERENCIAR`, `VW_FATURAMENTO_IMPORT_PREVENDA`,  
`VW_FAT_IMPORT_LISTA_ENTREGA_FUTURA`, `VW_FAT_IMPORT_LISTA_ENTREGA`,  
`VW_ENTREGA`, `VW_ENTREGA_ITENS`, `VW_ENTREGA_SALDO`, `VW_ENTREGA_ENTREGUE`, `VW_ENTREGA_PEDIDO`,  
`VW_ROMANEIO_ENTREGA_DATAS_ITENS`, `VW_ROMANEIO_LISTA_ENTREGA_DATAS`,  
`VW_PEDIDO_EXTERNO`, `VW_PREVENDA_ITENS`,  
`VW_NCM_DESCRICAO_NFE`, `VW_NCM_DESCRICAO`,  
`QS_COMISSAO_DEVOLUCAO`, `QS_CONFERENCIA`, `QS_LISTAGEM_UNION`,  
`VW_FATURAMENTO_GERAL`, `VW_FATURAMENTO_GERAL_CALC`, `VW_MDF_CTE_LISTA`, `VW_ESTOQUE_LOCAIS_GERENCIAR`, `VW_FICHA_INTEGRACAO_ENVIADAS`.

> Observação: a lista acima destaca as principais *views* alteradas; consulte cada release para a relação completa.

---

## 🧭 Próximos passos recomendados
- Revisar rotinas de **faturamento com entregas programadas** (Entrega Futura/Parcial).  
- Padronizar uso da **aba de Entregas** no Romaneio e treinar a equipe.  
- Validar integrações **CT-e/MDF-e** após as melhorias de importação/consulta de XML.  
- Atualizar procedimentos de **crédito do cliente** e **renegociação** conforme os novos bloqueios.


---
## **🚀 1.5.1317** – *30/08/2025*  
**Novidades & Melhorias**  
- 🚚 **Entrega**: ao **excluir a entrega**, o **pedido é liberado** novamente para uma **nova entrega**.  
- 🧾 **Faturamento**: **correção na importação de entregas**, evitando falhas e pendências no fluxo.  
- 📦 **Romaneio**: **correção na geração das notas de entrega**, garantindo emissão consistente.  

---
## **🚀 1.5.1316** – *29/08/2025*  
**Novidades & Melhorias**  
- 🧾 **Faturamento**: correção na importação de **Entrega Futura** e **Entrega**, garantindo o fluxo correto.  
- 🧾 **Faturamento**: ao **cancelar** um documento, os **registros de entrega** são liberados corretamente.  
- 🧾 **Faturamento**: ao **inutilizar** um documento, os **registros de entrega** são liberados corretamente.  
- 💳 **Contas a Receber**: bloqueio para **renegociação** quando o **título já está baixado**, evitando inconsistências.  
- 📦 **Contagem**: produtos **desativados** não aparecem mais na **importação de produtos**, mantendo a listagem limpa.  
- 🧾 **Pedido**: a **Calculadora de M²** agora **reinicia o cálculo** a cada item (não continua o histórico anterior).  
- 🧾 **Pedido**: ao **adicionar produto pelo código**, a **Calculadora de M²** é acionada automaticamente quando configurado.  

---
## **🚀 1.5.1315** – *29/08/2025*  
**Novidades & Melhorias**  
- 💳 **Contas a Receber**: títulos **baixados ficam bloqueados** para não entrarem em renegociação.  
- 🔐 **Login**: a **versão do sistema** é exibida mesmo **sem conexão** com o banco.  
- 📦 **Contagem de Estoque**: correção na **exclusão de itens**.  
- 👤 **Clientes**: envio da permissão **“Bloquear Edição do cliente”**.  
- 🛡️ **Permissões**: envio do **alias** das permissões para entendimento mais claro.  
- 🧾 **Pedido**: verificação quando houver **romaneio vinculado**; novas **mensagens de liberação** mais objetivas; inclusão da **calculadora de M²**.  
- 🚛 **CT-e**: correção na emissão com **CST 60**.  
- 🚚 **Romaneio**:  
  - ajuste nos **totalizadores de entrega** que apareciam zerados;  
  - correção para **geração das NFs de entrega**;  
  - **impressão** das entregas **em lote**;  
  - impressão do **romaneio simplificado/detalhado** com informações de entrega.  
- 🧾 **Faturamento**: melhora na visualização dos **status** (Cancelada, Denegada, Inutilizada, Devolvida).  
- 🧾 **NFC-e**: melhora na visualização dos **status** (Cancelada, Inutilizada).  
- 🚚 **MDF-e**: melhora na visualização dos **status** (Cancelado, Encerrado).  
- 🛍️ **Produtos**: **filtro** para exibir **itens promocionais** na tela de produtos.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `QS_LISTAGEM_UNION`  
  - `VW_ROMANEIO_ENTREGA_DATAS_ITENS`  
  - `VW_ENTREGA_SALDO`  
  - `VW_ENTREGA_ENTREGUE`  
  - `VW_ENTREGA_PEDIDO`  
  - `VW_PREVENDA_ITENS`  


---
## **🚀 1.5.1314** – *25/08/2025*  
**Novidades & Melhorias**  
- 🚚 **MDF-e**: correção na importação de **romaneio** para MDF-e quando há **Movimento de Estoque**, garantindo um fluxo consistente na expedição. 

---
## **🚀 1.5.1313** – *25/08/2025*  
**Novidades & Melhorias**  
- 🧾 **Pedido**: a **observação do cliente** agora aparece diretamente na tela do pedido — mais contexto na hora de atender.  
- 💳 **Crédito do Cliente**: mensagens de erro revisadas para comunicações mais claras e sem ruído.  
- 📂 **Conhecimento de Frete (CT-e)**: nova ação **Abrir XML**, facilitando a conferência rápida do arquivo.  
- 🚚 **MDF-e**: correção na importação de **romaneio** quando há **Movimento de Estoque**, garantindo consistência do fluxo.  
- 📦 **Romaneio**: **totalizadores** de movimento de estoque ajustados para refletirem os valores corretos.  

---
## **🚀 1.5.1312** – *25/08/2025*  
**Novidades & Melhorias**  
- 🚛 **CT-e**: bloqueio para **impedir reimportar XML** já importado — evita duplicidades no histórico.  
- 📂 **CT-e**: nova função **Abrir XML** para inspeção rápida do arquivo.  
- 🚚 **MDF-e**: correção na importação de **CT-e** quando as cidades de **carregamento/descarregamento** vinham **invertidas**.  
- 🔄 **MDF-e**: melhorias gerais na **importação de CT-e**, tornando o processo mais estável e consistente.  
- 📂 **MDF-e**: nova função **Abrir XML** para visualizar o conteúdo importado.  

---
## **🚀 1.5.1311** – *23/08/2025*  
**Novidades & Melhorias**  
- 🚛 **CT-e**: correção no **campo de valor do ICMS**, garantindo exibição/cálculo fiel nos conhecimentos de transporte.

---
## **🚀 1.5.1310** – *22/08/2025*  
**Novidades & Melhorias**  
- 💳 **Crédito do Cliente**: melhoria no fluxo de **exclusão de crédito**, tornando a operação mais segura e previsível.
- 🛒 **Compras**: correção na verificação de **títulos de Contas a Pagar baixados**, evitando operações inconsistentes.
- 🚚 **Entrega**: reforçado o **bloqueio de edição** quando já existe **NF emitida**, preservando a integridade fiscal.
- ✅ **Conferência de Pedido**: **reestruturação da “conferência rápida”**, deixando o processo mais direto e confiável.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `QS_COMISSAO_DEVOLUCAO`
  - `QS_CONFERENCIA` 

---
## **🚀 1.5.1309** – *21/08/2025*  
**Novidades & Melhorias**  
- 🧰 **Funções SQL**: adicionada função para criar usuários SQL.  
- 🔎 **Busca Preço**: correção na listagem de estoque no Busca Preço.  
- 📋 **Ficha de Estoque**: correção na listagem de **Entradas Filiais**.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_FICHA_INTEGRACAO_ENVIADAS`  
  - `VW_ESTOQUE_LOCAIS_GERENCIAR`  
  - `VW_MDF_CTE_LISTA`  
  - `VW_FATURAMENTO_GERAL_CALC`  
  - `VW_FATURAMENTO_GERAL`  
  - `VW_MDF_FATURAMENTO_GERENCIAR`  

---
## **🚀 1.5.1308** – *20/08/2025*  
**Novidades & Melhorias**  
- 📦 **Contagem de Estoque**: adicionada função de **importar produtos**, acelerando o início das contagens.  
- ✏️ **Contagem de Estoque**: agora é possível **editar a quantidade** diretamente na listagem de itens.  
- 🛒 **Compras**: bloqueio para **excluir título de Contas a Pagar baixado**, evitando perdas de histórico financeiro.  
- 💳 **Faturamento (Pagamento Integrado)**: **agrupa parcelas vinculadas**, simplificando a baixa e a conferência.  
- 🧩 **Faturamento (Pagamento Integrado)**: chamada ao **TEF DLL** ajustada para maior estabilidade.  
- 🚚 **Entrega**: bloqueio de **edição em entrega já faturada**, garantindo integridade fiscal.  
- 🧾 **NCM**: novo **filtro** para visualizar **NCMs vinculados ou não vinculados**, facilitando conferências.  
- 💰 **Contas a Receber**: bloqueio para **excluir registros com remessa já enviada**.  
- 🛍️ **PDV**: nova **configuração** para **impedir importar pedido com entrega liberada**.  
- 💼 **Faturamento**: **configuração** para **impedir importar pedido com entrega liberada**, mantendo o fluxo sob controle.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_NCM_DESCRICAO_NFE`  
  - `VW_NCM_DESCRICAO`  
  - `VW_PEDIDO_EXTERNO`  
  - `VW_FAT_IMPORT_LISTA_PREVENDA`  

--- 
## **🚀 1.5.1306** – *19/08/2025*  
**Novidades & Melhorias**
- 🚚 **Romaneio**: nova aba para incluir **entregas** direto no romaneio, agilizando a expedição.  
- 📦 **Entrega**: novo status **Faturado** e correções nos status **Iniciado** e **Finalizado** para refletir o progresso real.  
- 💳 **Crédito do Cliente**: fluxo de **devolução de crédito** reestruturado — mais simples e confiável.  
- 🧾 **Pedido**: ao importar um **Orçamento**, a **condição de pagamento** passa a constar na observação.  
- 👤 **Cliente**: correção no carregamento do campo **Atividade**.  
- 🛒 **Compras**: correção para carregar o **fornecedor** ao abrir a tela.  
- 🛍️ **Pedido Externo**: correção na marcação de **produto em promoção** quando estiver dentro do período promocional.  

**Banco de Dados**  
- Atualizações nas *views*: 
  - `VW_ROMANEIO_ENTREGA_DATAS_ITENS`  
  - `VW_ROMANEIO_LISTA_ENTREGA_DATAS`  
  - `VW_ENTREGA`

---
## **🚀 1.5.1305** – *15/08/2025*  
**Novidades & Melhorias**
- 🛒 **Pedido Externo**: correção no registro de custos nos itens, garantindo margens mais precisas e relatórios confiáveis.  
- 💼 **Faturamento**: possibilidade de **importar pedidos de Entrega Futura**, facilitando o faturamento de negociações programadas.  
- 📦 **Faturamento**: opção de **importar Entrega Parcial**, permitindo faturar apenas o que já foi entregue e manter controle do saldo pendente.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_FAT_IMPORT_LISTA_ENTREGA_FUTURA`  
  - `VW_FAT_IMPORT_LISTA_ENTREGA`  
  - `VW_ENTREGA_ITENS`  
  - `VW_PREVENDA_GERENCIAR`  
  - `VW_FATURAMENTO_IMPORT_PREVENDA`  

---
## **🚀 1.5.1304** – *15/08/2025*  
**Novidades & Melhorias** 
- 🔄 Integração Mercos: agora ficou mais limpa — o campo “Exibir B2B” foi removido da integração de produtos.

---
## **🚀 1.5.1303** – *15/08/2025*  
**Novidades & Melhorias** 
- 📊 **Banco de Dados**: *views* otimizadas para mais velocidade e precisão.  
- 🏦 Novo layout para importação de extratos OFX do **Banco do Nordeste**.  
- 🛠️ Importação de OFX da **Caixa Econômica Federal** corrigida.  
- 💰 No **Contas a Pagar**, se o valor pago for maior que o título, escolha aplicar como **acréscimo** ou **multa**.  
- 🔗 Ajuste na integração de boletos Sicredi (cálculo do Nosso Número).  
- 🌐 Área do Cliente corrigida para acesso sem falhas.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_PREVENDA_GERENCIAR`  

---
## **🚀 1.5.1302** – *14/08/2025*  
**Novidades & Melhorias**
- 🔄 Integração Mercos: tratamento para segmentos não cadastrados.  
- 🛒 Orçamento: preço recalculado automaticamente ao alterar produto.  
- 🔍 Pesquisa Avançada: agora é possível **salvar filtros** no Romaneio.  
- 🚚 Filtros de veículos ajustados.  
- 📏 Mais precisão: `VENDAS_ITENS` com 4 casas decimais na quantidade.  
- 🛡️ Aviso de duplicidade de CNPJ/CPF de fornecedores corrigido.  
- 🌐 API de Licença sem duplicar clientes.  
- 🚛 MDF-e: novos campos para transportadoras e schemas atualizados.  
- 📦 Pedido Externo sincronizando mais dados com o Mercos.  
- 💳 Remessa bancária corrigida para alteração de vencimento.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CONTAS_RECEBER_EVOLUCAO`  
  - `VW_ROMANEIO_MOV_ITENS`  
  - `VW_MDF_FATURAMENTO_GERENCIAR`

---
## **🚀 1.5.1301** – *31/07/2025*  
**Novidades & Melhorias**
- 🏦 Integração Sicredi ajustada para alterações de títulos.  
- 📊 **Gerente Financeiro**: novo relatório de **demonstrativo financeiro**.  
- ⚖️ Pedido e Pedido Externo: *tooltip* no total de peso com **preço médio por KG**.  
- 📋 Pedido Externo:  
  - Função de cancelar/ocultar corrigida.  
  - Zoom na observação para facilitar leitura.  
  - Geração de vendas considerando operação do cliente.  
- 🔄 Transferências entre filiais corrigidas.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CONTAS_RECEBER_EVOLUCAO`  
  - `VW_CONTAS_PAGAR_EVOLUCAO`.

---
## **🚀 1.5.1300** – *28/07/2025*  
**Novidades & Melhorias**
- 💲 Desconto como preço final ativado por padrão para clientes que já usam essa regra.  
- 📦 Pedido Externo calcula **ICMS desonerado** automaticamente.  
- 🛒 PDV corrige desconto ao importar múltiplos pedidos.  
- 🔄 Devolução: entrega vinculada criada automaticamente quando necessário.  

---
## **🚀 1.5.1299** – *24/07/2025*  
**Novidades & Melhorias**
- 💲 Configuração separada para aplicar desconto como preço final no faturamento.  
- 📦 Opção para ignorar informações adicionais de produtos na importação.  
- ✏️ Atualização em lote de dados adicionais no Pedido.  

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_CAIXA`

---
