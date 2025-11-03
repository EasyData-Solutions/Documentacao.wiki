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
# 📅 Resumo de Atualizações (Agosto/2025)[https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP-%E2%80%90-Changelogs-%E2%80%90-08.2025]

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

