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