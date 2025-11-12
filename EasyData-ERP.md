# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyData**.  
Fique por dentro e aproveite ao máximo os recursos! 🚀  

---
## **🚀 1.8.1366** – *11/11/2025*  
**Novidades & Melhorias**  
- 💳 **[PDV / TEF PayGo]**: integração nativa com o **TEF PayGo**, permitindo processar pagamentos de **crédito**, **débito** e **PIX** diretamente pelo EasyData ERP. A comunicação foi implementada via **PayGoWeb**, garantindo maior estabilidade e conformidade com os padrões oficiais.  
- ⚙️ **[Comprovantes Automáticos]**: o sistema agora gera e vincula automaticamente o comprovante TEF à venda, com opção de impressão direta junto ao cupom fiscal.  
- 💬 **[PinPad]**: suporte a **mensagens personalizadas na tela do PinPad**, como “Aguardando cartão”, “Transação em andamento” e “Aguarde aprovação”, aprimorando a experiência do operador e do cliente.  
- 🔒 **[Segurança e Logs]**: implementação de logs detalhados e validação de status de transações para maior rastreabilidade e auditoria.  
- 🧠 **[Infraestrutura TEF]**: criada uma camada de abstração para futuras integrações com outras adquirentes, preparando o ambiente para novas formas de pagamento e manutenção simplificada.  
- 💡 **[UX PDV]**: ajustes visuais e de mensagens no fluxo de finalização de venda, deixando o processo mais claro e intuitivo ao operador.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_PAGAMENTOS_TEF`  
  - `VW_TRANSACOES_TEF_PAYGO`  
  - `VW_PDV_FECHAMENTO_CAIXA`


---
## **🚀 1.8.1365** – *11/11/2025*  
**Novidades & Melhorias**  
- 💳 **TEF PayGo**: adicionada **integração TEF** para ampliar as opções de pagamento no PDV.  
- 🔐 **Permissões**: nova função para **remover permissões obsoletas** que o sistema não usa mais.  
- 🔗 **Pedido Externo**: configuração para **importar pedidos já bloqueados** automaticamente (controle e revisão antes da venda).  
- 🔁 **Mercos (integração)**: no envio da **condição de pagamento**, agora o **valor mínimo é multiplicado pela quantidade de parcelas**.  
- 🗒️ **Pedido Externo → Atividades**: criada **aba de atividades/comentários** e, ao **gerar a venda**, essas atividades são **levadas para o pedido interno**.  
- 🔄 **Devolução (NF-e)**: na importação de NF-e, agora **lista apenas NF-e autorizadas**.  
- 🧾 **Faturamento**: **ajuste nas colunas** da **listagem de documentos referenciados** (leitura mais clara).  
- 🚚 **Romaneio (impressão)**: opção para **imprimir somente os pedidos selecionados** e **respeitar a sequência de ordem** definida nos pedidos.  
- 🧾 **Recibo**: correção para que o **campo de observação** possa **quebrar linha** em textos longos.  
- 🧾 **Faturamento NF-e**:  
  - **melhoria na marca d’água** do DANFE;  
  - ao **mudar a operação**, se **não houver DIFAL**, os valores de DIFAL são **zerados** automaticamente;  
  - **importar devolução** sem exigir **validação de estoque**.  
- 📋 **Copiar texto (listagens)**: correção no **CTRL+C** para listagens com **modelo de dados distinto**.

**Banco de Dados**  
Atualizações nas *views*:  
- `VW_FATURAMENTO_REF`  
- `QS_VENDAS_LUCRATIVIDADE_UNION`  
- `QS_VENDAS_LUCRATIVIDADE_GERAL`  
- `QS_PREVENDA_LUCRATIVIDADE_GERAL`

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
## 🟩 1.8 — TEF PayGo & Pagamentos Integrados

### O que mudou
- Integração nativa com **TEF PayGo** no PDV, permitindo transações de **crédito**, **débito** e **PIX** diretamente pelo EasyData ERP.  
- Comunicação via **PayGoWeb** com suporte a **pinpads homologados** (Gertec, Ingenico, Elgin, entre outros).  
- Retorno automático das **autorizações** e **comprovantes**, com vinculação direta ao documento de venda e ao caixa.  
- Padronização da camada de TEF para **futuras adquirentes**, ampliando a rastreabilidade das transações.

### Impacto
- Redução de erros de digitação de valores e divergências entre venda e pagamento.  
- Maior velocidade na finalização das vendas e **experiência mais fluida no PDV**.  
- Aumento da segurança e confiabilidade das operações, com **registros integrados** para conferência e auditoria.  
- Base preparada para **expansão de novos meios de pagamento** (carteiras digitais, PIX integrado ao fluxo do PDV, etc.).

### Ações recomendadas
- Validar junto à **EasyData** os requisitos para uso do **PayGoWeb** (contrato, infraestrutura e pinpad compatível).  
- Configurar o **TEF PayGo** nas estações de PDV seguindo o **passo a passo disponível na Wiki / Suporte EasyData**.  
- Realizar **testes de transação** (crédito, débito e PIX) em ambiente controlado antes de liberar em produção.  
- Orientar **operadores de caixa** sobre o novo fluxo integrado, evitando o uso paralelo de maquinetas não integradas.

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

