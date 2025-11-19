# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyData**.  
Fique por dentro e aproveite ao máximo os recursos! 🚀  

---
## **🚀 1.8.1370** – *15/11/2025*  
**Novidades & Melhorias**  
- 💵 **[Fechamento PDV]** Ajuste no tratamento de vendas realizadas no dia que geram **duplicata carteira** e são baixadas no mesmo dia.  
  Agora, nesses casos, o sistema registra corretamente como **recebimento**, evitando duplicidade e divergências no fechamento.

---
## **🚀 1.8.1369** – *14/11/2025*  
**Novidades & Melhorias**  
- 🏭 **[Ordem Produção]**: correção na baixa de estoque de matéria-prima para cada estoque (Gerencial e Contábil).  
- 💰 **[Faturamento]**: validação de estoque passa a considerar corretamente a **operação do CFOP**.  
- 📤 **[Movimento Saída]**: melhoria na definição do **CFOP** utilizado na operação de **Devolução**.  
- 📊 **[Fluxo Diário]**: reestruturação completa da tela e das impressões de **fechamento de PDV** e **fluxo diário**, garantindo melhor desempenho e legibilidade.  
- 🧮 **[NCM]**: correção no **carregamento da tela** de NCM.  
- 🚚 **[MDF-e]**: corrigido problema ao editar documentos no MDF-e — itens em edição agora são removidos corretamente.  
- 📦 **[Produtos]**: correção no **carregamento da tela de Produtos**, evitando inconsistências ao iniciar um novo registro.

**Banco de Dados**  
- Atualizações nas *views*:  
  - `VW_DEVOLUCAO`  
  - `VW_ESTOQUE`  
  - `VW_ESTOQUE_LOCAIS_UNION`  
  - `VW_ESTOQUE_LOCAIS_PCP_COMPOSICAO`  
  - `VW_ESTOQUE_PCP_COMPOSICAO`

---
## **🚀 1.8.1368** – *13/11/2025*  
**Novidades & Melhorias**  
- ⚙️ **[Configuração]**: corrigida função de salvar ao alterar dados de leitura de **código de barras selecionado**.  
- 🔗 **[Integração Mercos]**:  
  - Envio da **atividade principal do cliente** para o Mercos.  
  - Ajuste para **não enviar a referência do produto** nas observações do produto.  
- 💳 **[Retorno]**: integração com **retornos de cartão** implementada.  
- 🧾 **[Retornos]**: correção na **importação de retornos de cartões**.  
- 💰 **[Pedido]**: ao excluir financeiro, agora o sistema **limpa os dados de edição** do financeiro corretamente.  

**Padronização de Cadastro – Limpeza de Registros Filhos**  
Implementado ajuste geral para garantir que, ao **carregar um novo registro**, o sistema **limpe automaticamente os registros filhos em edição**, evitando inconsistências e dados residuais.  
A atualização abrange os seguintes módulos:  
- 🚗 **[Veículos]**  
- 📦 **[Transferência Locais Estoque]**  
- 🧾 **[Produtos]**  
- 🧾 **[Pedido]**  
- 🔗 **[Pedido Externo]**  
- 🧾 **[Pedido Administrativo]**  
- ⚙️ **[Ordem Produção]**  
- 📦 **[Ordem Fornecimento]**  
- 💰 **[Orçamento]**  
- 🧮 **[NCM]**  
- 📤 **[Movimento Estoque Saída]**  
- 📥 **[Movimento Estoque Entrada]**  
- 🚚 **[MDF-e]**  
- 🧾 **[Faturamento]**  
- 🔄 **[Devolução]**  
- 📑 **[CT-e]**  
- 📊 **[Contagem Estoque]**  
- 🚛 **[Conhecimento Frete]**

---
## **🚀 1.8.1367** – *12/11/2025*  
**Novidades & Melhorias**  
- 🧾 **[Pedido]**: corrigido comportamento ao alterar um pedido com **condição de pagamento**.  
  Agora, ao excluir a condição para adicionar uma nova forma de pagamento, o sistema remove corretamente o registro anterior antes de salvar o pedido, evitando inconsistências.  
- 🔢 **[Integração Mercos]**: correção no **limite de casas decimais** em valores importados da integração, garantindo maior precisão nos cálculos.

---
## **🚀 1.8.1366** – *11/11/2025*  
**Novidades & Melhorias**  
- 📄 **[Romaneio]**: criada impressão de **DANFE** no Romaneio (somente selecionados), seguindo a sequência do campo *ordem para impressão*.  
- 🧾 **[Romaneio]**: impressão de boletos passa a seguir a **sequência do campo ordem para impressão**.  
- 📦 **[Romaneio]**: impressão de pedidos ajustada para imprimir **somente os selecionados**.  
- 🔔 **[Devolução]**: adicionado **aviso** ao optar por abatimento em parcelas quando não houver nenhuma parcela em aberto.  
- 🔒 **[Pedido Externo]**: corrigida **permissão** para adicionar comentário vinculado ao módulo de pedido externo.  
- 🧩 **[Devolução]**: correção no campo de **número da NFe vinculada**.  
- 🧾 **[Devolução]**: adicionado campo para **NFe Emitida**.  
- 🧠 **[Funções SQL]**: incluído **bloqueio** para acesso às Funções SQL, permitindo uso apenas com **autenticação do usuário Suporte**.  
- ⚙️ **[Menu]**: criado **atalho F11** para abrir diretamente o módulo **Funções SQL**.  
- 🧹 **[Pedido]**: ao excluir financeiro, agora o sistema **limpa dados de edição** automaticamente.  
- 📋 **[Listagens]**: melhoria ao **copiar e colar listagens** do sistema, removendo quebras de linha indevidas.  
- 💰 **[Faturamento]**: corrigida importação de **devolução não vinculada à NFe ou NFCe**.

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

