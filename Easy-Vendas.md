# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyVendas**.  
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


# 🏷️ Versões Principais (Major Versions)

> Visão geral das **mudanças estruturais** por versão principal.  
> Para detalhes por versão menor/patch, consulte a página **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)**.

---

## 🟥 1.0 — Base Tecnológica
**O que mudou**
- 🧱 **Runtime**: atualização para **.NET 7.0**.

**Impacto**
- Melhora de **performance** e **segurança** de base.

**Ações recomendadas**
- Garantir compatibilidade de **plugins** e **extensões**.

---

## 📌 Notas 
- **Releases menores/patches**: consulte o **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/EasyData-ERP#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)** para correções e incrementos contínuos.