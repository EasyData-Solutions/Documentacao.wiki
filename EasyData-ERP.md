# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyData**.  
Fique por dentro e aproveite ao máximo os recursos! 🚀  

---
## **🚀 1.7.1364** – *04/11/2025*  
**Novidades & Melhorias**  
- 🧾 **Faturamento (NF-e)**: ao processar a NF-e, o sistema **não vincula o caixa** quando o **título já estiver vinculado** a outro — evita duplicidade.
- 🔔 **Logs**: **reestruturação** do modelo de logs para acompanhamento técnico mais claro.
- 🧾 **Pedido**: **correção** no **carregamento da Condição de Pagamento**.
- 🗑️ **Pedido — Excluir selecionados**: agora o sistema **valida todos os títulos** antes de efetivar a exclusão. 
- 💸 **Desconto**: tela atualizada para **mostrar o total de produtos sem impostos** (referência mais clara).
- 📥 **Pedido ↔ Pedido**: na **importação de pedido para pedido**, trazer as **informações de cálculo de m²**.
- 🛒 **Compras (XML)**: **vinculação de comandos** ao **plano** e **módulo** durante a importação.
- 🧰 **SQL**: melhoria na **exceção** com **detalhes para log**.
- 🏭 **Produção**: **tela de cadastro de etapas** aprimorada (usabilidade).
- 🛒 **PDV**: tratamento para **digitação incorreta** no **campo de leitura**.
- 🧾 **NFC-e (Contingência)**: ao processar, **exibir mensagem** e **atualizar o registro** em tela.
- 🔁 **Devolução**: **correção** na **listagem de Notas Referenciadas**.

**Banco de Dados**  
Atualizações nas *views*:  
- `VW_PCP_ETAPAS`  
- `VW_MOV_ESTOQUE_REF`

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

- [Outubro/2025](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP-%E2%80%90-Changelogs-%E2%80%90-2025.10)
- [Setembro/2025](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP-%E2%80%90-Changelogs-%E2%80%90-2025.09)
- [Agosto/2025](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP-%E2%80%90-Changelogs-%E2%80%90-2025.08)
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

