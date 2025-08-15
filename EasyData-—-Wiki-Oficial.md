# 🏠 EasyData — Wiki Oficial

> **Bem-vindo!** Esta é a porta de entrada para tudo do **EasyData**. Comece pelos atalhos abaixo, explore os módulos, veja o que há de novo e encontre respostas rápidas.
>
> **Dica:** Use `Ctrl/⌘ + K` para abrir a busca do GitHub e localizar qualquer página desta wiki mais rápido.

---

## ⚡ Ações Rápidas

- ✅ **[[Primeiros Passos]]**
- ⚙️ **[[Instalação-e-Atualização|Instalação & Atualização]]**
- 🔗 **[[Integrações]]**
- 🧩 **[[Módulos]]**
- 🧾 **[[Faturamento]]** • 💳 **[[Financeiro]]** • 🛒 **[[Vendas]]** • 📦 **[[Estoque]]**
- 🔐 **[[Licenciamento-e-Usuarios|Licenciamento & Usuários]]**
- 🧠 **[[FAQ]]** • 🆘 **[[Troubleshooting|Soluções de Problemas]]**
- 🧪 **[[API-e-Webhooks|API & Webhooks]]**
- 🗓️ **[[Roadmap]]** • 📰 **[[Changelog]]**

---

## 🧭 Navegação por Tópicos

| 🚀 Introdução | 🧾 Backoffice | 📊 Relatórios & BI | 🔄 Integrações | 🧪 Tecnologia |
|---|---|---|---|---|
| [[Primeiros Passos]] · [[Instalação-e-Atualização|Instalação]] · [[Licenciamento-e-Usuarios|Licenças & Usuários]] | [[Faturamento]] · [[Financeiro]] · [[Vendas]] · [[Estoque]] | [[Relatorios|Relatórios]] · [[Dashboards]] · [[Indicadores]] | [[Mercos]] · [[Bancos-Boletos|Bancos & Boletos]] · [[NF-e-e-NFC-e|NF-e & NFC-e]] · [[MDFe]] | [[API-e-Webhooks]] · [[Ambiente|Ambiente]] · [[Seguranca|Segurança]] |

> **Observação:** Links em **negrito** indicam áreas mais acessadas. Links com `|` usam um título diferente do nome da página (ex.: `[[Página|Título Visível]]`).

---

## ✨ O que há de novo

Confira as novidades mais recentes do EasyData. Para detalhes completos, veja **[[Changelog]]** ou as **[Releases](https://github.com/EasyData-Solutions/EasyData_Releases/releases)**.

<details>
<summary><strong>1.5.1303 — 15/08/2025</strong> (clique para ver)</summary>

- 📊 Otimização de *views* de banco para mais velocidade e precisão.  
- 🏦 Novo layout para importação OFX do **Banco do Nordeste**.  
- 🛠️ Importação OFX da **Caixa** corrigida.  
- 💰 **Contas a Pagar**: se o pagamento for maior que o título, escolha aplicar como **acréscimo** ou **multa**.  
- 🔗 Boletos **Sicredi**: ajuste no cálculo do Nosso Número.  
- 🌐 **Área do Cliente** corrigida.  
</details>

<details>
<summary><strong>1.5.1302 — 14/08/2025</strong></summary>

- 🔄 Integração **Mercos** com tratamento para segmentos não cadastrados.  
- 🛒 Orçamento: preço recalculado ao trocar o produto.  
- 🔍 **Pesquisa Avançada**: salvar filtros no Romaneio.  
- 🚚 Filtros de veículos ajustados.  
- 📏 `VENDAS_ITENS` com 4 casas decimais na quantidade.  
- 🛡️ Duplicidade de CNPJ/CPF em **Fornecedores** corrigida.  
- 🌐 **API Licença** sem duplicar clientes.  
- 🚛 **MDF-e**: novos campos + schemas atualizados.  
- 📦 **Pedido Externo** sincroniza mais dados com o Mercos.  
- 💳 **Remessa bancária** corrigida para alteração de vencimento.  
</details>

<details>
<summary><strong>1.5.1301 — 31/07/2025</strong></summary>

- 🏦 Integração **Sicredi** ajustada (alterações de títulos).  
- 📊 **Gerente Financeiro**: relatório de **demonstrativo financeiro**.  
- ⚖️ **Pedido / Pedido Externo**: *tooltip* no total de peso com **preço médio por KG**.  
- 📋 **Pedido Externo**: cancelar/ocultar corrigido; zoom na observação; geração de vendas considera a operação do cliente.  
- 🔄 **Transferências entre filiais** corrigidas.  
</details>

<details>
<summary><strong>1.5.1300 — 28/07/2025</strong></summary>

- 💲 Desconto como **preço final** ativado por padrão para quem já usa a regra.  
- 📦 **Pedido Externo** calcula **ICMS desonerado** automaticamente.  
- 🛒 **PDV**: desconto correto ao importar múltiplos pedidos.  
- 🔄 **Devolução**: cria entrega vinculada automaticamente quando necessário.  
</details>

<details>
<summary><strong>1.5.1299 — 24/07/2025</strong></summary>

- 💲 Faturamento: configuração separada para desconto como preço final.  
- 📦 Importação: opção para ignorar informações adicionais de produtos.  
- ✏️ **Pedido**: atualização em lote de dados adicionais.  
</details>

---

## 🧭 Jornadas de Uso (comece pelo seu perfil)

<details open>
<summary><strong>👩‍💼 Administração</strong></summary>

- Configurar **[[Licenciamento-e-Usuarios|usuários, perfis e permissões]]**  
- Definir **[[Ambiente|ambiente de produção & homologação]]**  
- Ativar integrações: [[Mercos]], [[Bancos-Boletos|Boletos]], [[NF-e-e-NFC-e|NF-e/NFC-e]], [[MDFe]]  
- Acompanhar **[[Relatorios|Relatórios]]** e **[[Dashboards]]**  
</details>

<details>
<summary><strong>💸 Financeiro</strong></summary>

- **[[Financeiro]]** (contas a receber/pagar, conciliação)  
- **[[Bancos-Boletos|Boletos & Remessa]]** (Caixa, Sicredi, BNB etc.)  
- **[[Gerente-Financeiro]]** (indicadores, demonstrativos)  
</details>

<details>
<summary><strong>🛒 Comercial & Vendas</strong></summary>

- **[[Vendas]]** (pedido, orçamento, romaneio)  
- **[[Pedido-Externo]]** (força de vendas / integração Mercos)  
- **[[Estoque]]** (transferências, custo médio, inventário)  
</details>

<details>
<summary><strong>🛠️ TI & Integração</strong></summary>

- **[[API-e-Webhooks]]** (autenticação, exemplos de payload)  
- **[[Ambiente|Requisitos & performance]]**  
- **[[Seguranca|Segurança & auditoria]]**  
</details>

---

## 🔎 Como encontrar rápido

- Use a busca do GitHub (atalho `Ctrl/⌘ + K`) e digite o que procura.  
- Procure por termos específicos como **“OFX”**, **“Sicredi”**, **“Romaneio”**, **“MDFe”**, **“Mercos”**.  
- Prefira páginas de **Guia** e **FAQ** para dúvidas comuns.

---

## 🗺️ Visão Geral (Mermaid)

```mermaid
flowchart LR
  A[Usuário] -->|Navega| B[Wiki EasyData]
  B --> C[Primeiros Passos]
  B --> D[Módulos]
  B --> E[Integrações]
  B --> F[API & Webhooks]
  D --> D1[Faturamento]
  D --> D2[Financeiro]
  D --> D3[Vendas]
  D --> D4[Estoque]
  E --> E1[Mercos]
  E --> E2[Bancos & Boletos]
  E --> E3[NF-e/NFC-e]
  E --> E4[MDFe]
```

---

## 🤝 Suporte & Comunidade

- Abra uma **[Issue](https://github.com/EasyData-Solutions/EasyData_Releases/issues/new/choose)** para relatar problemas.  
- Consulte as **[Releases](https://github.com/EasyData-Solutions/EasyData_Releases/releases)** para notas técnicas.  
- Sugira melhorias em **[[Roadmap]]** ou **[[Ideias]]**.  

> **Precisa de ajuda agora?** Veja **[[Troubleshooting|Soluções de Problemas]]** e **[[FAQ]]**.

---

### 📌 Padrões da Wiki
- Títulos em `Pascal Case` com hífens: `Instalação-e-Atualização`, `Licenciamento-e-Usuarios`.  
- Uma página por tópico. Conteúdos longos: seções divididas com sumário no topo.  
- Exemplos de API com trechos curtos e links para referências externas quando necessário.

> Se um link aparecer “vermelho”, a página ainda não existe. Clique para criá-la com base no modelo de seção correspondente.

---

<p align="center">Feito com 💙 pela equipe EasyData</p>
