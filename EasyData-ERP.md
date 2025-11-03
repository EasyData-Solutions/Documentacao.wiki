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

# 📅 Histórico de Versões


# 📅 Resumo de Atualizações (Setembro/2025)[https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP-%E2%80%90-Changelogs-%E2%80%90-09.2025]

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

---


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


---




---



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
