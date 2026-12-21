# 📢 Novidades das Últimas Versões - Changelog
Acompanhe aqui tudo que chegou de novo, foi melhorado ou corrigido nas últimas atualizações do **EasyVendas**.  
Fique por dentro e aproveite ao máximo os recursos! 🚀  

## **🚀 1.2.156** – *18/12/2026*  
**Novidades & Melhorias** 
- 🎁 **[BONIFICAÇÃO]**: Implementação de nova funcionalidade de bonificação, rotina alternativa da criação de pedidos, com tipo de operação marcado como bonificação.
- 📱 **[LOGIN]**: Ajustes no login offline, trazendo fallback de problemas externos (falha na api) e ajuste de falha ao encontrar dados salvos de empresas.
- 👤 **[CLIENTES]**: Valida campo de razão social no cadastro de clientes, para impedir cadastros duplicados.

## **🚀 1.2.155** – *02/12/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Corrige problema de pedidos bloqueados no app, além de unificar validação de inconsistências no pedido, trazendo mais informações ao usuário.


## **🚀 1.2.154** – *27/11/2026*  
**Novidades & Melhorias** 
- 📱 **[LOGIN]**: Ao escolher a demonstração, o usuário deve confirmar se quer alterar os dados de acesso pelos dados de teste.
- 📱 **[SYNC]**: Corrige gatilhos que chamavam a sincronização em momentos errados. 


## **🚀 1.2.153** – *26/11/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Adicionado o campo de prazo de cancelamento, que controla o prazo limite de pedidos pendentes, ao passar desse prazo esses pedidos são excluídos.
- 📱 **[LOGIN]**: Funcionalidade de demonstração, ao clicar é digitado uma conta de teste ligada ao banco de teste. 

## **🚀 1.2.152** – *25/11/2026*  
**Novidades & Melhorias** 
- 📱 **[SYNC]**: Melhorias na sincronização, melhor organização de chamadas e consequentemente menor tempo para baixar as novas informações.
- 📱 **[SYNC]**: Mudanças na sincronização, valores, produtos e outros dados do histórico de pedidos são baixados em segundo plano, depois da sincronização, para evitar demora.

## **🚀 1.2.151** – *23/11/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Corrige valores da validação do desconto total do pedido, a partir do flex.
- 📱 **[SYNC]**: Ajusta sincronização forçada, trazendo sempre os dados atualizados de usuário/vendedor.  

## **🚀 1.2.150** – *18/11/2026*  
**Novidades & Melhorias** 
- 📱 **[LOGIN]**:  Corrige problemas de login ao tentar entrar sem internet/offline.
- 📦 **[PEDIDOS]**: Corrige cálculo de desconto ncm em produtos com algum desconto.
- 📦 **[PEDIDOS]**: Corrige comportamento de duplicação de pedido ao enviar.

## **🚀 1.2.149** – *11/11/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Corrige envio de campos incorretos no pedido.
- 📦 **[PEDIDOS]**: Corrige valor total do pedido, considerando acréscimos/descontos e o valor dos impostos, no canto inferior do novo pedido.

## **🚀 1.2.148** – *28/10/2026*  
**Novidades & Melhorias** 
- 📦 **[EMPRESA]**: Corrige login em determinada empresa, quando acontece algum problema na busca dos dados, seja por api ou internet, e loga com os dados salvos localmente.


## **🚀 1.2.147** – *27/10/2026*  
**Novidades & Melhorias** 
- 📱 **[DESIGN]**: Ajuste na bottom bar do aplicativo, corrige espaços e botões escondidos.


## **🚀 1.2.146** – *26/10/2026*  
**Novidades & Melhorias** 
- 📱 **[SYNC]**: Corrige chamadas na api e no banco de algumas etapas da sincronização, para melhorar o desempenho.
- 📦 **[PEDIDOS]**: Corrige logout do aplicativo.


## **🚀 1.2.145** – *23/10/2026*  
**Novidades & Melhorias** 
- 📱 **[HOME]**: Ajuste na bottom bar, remove espaço cinza e ajusta a barra de menu para harmonizar com o resto do aplicativo.
- 📦 **[PEDIDOS]**: Corrige totais e número de pedidos, na listagem de pedidos.
- 📦 **[EMPRESA]**: Ajustes na seleção de empresas, ao abrir a seleção a listagem é rolada até a empresa selecionada.


## **🚀 1.2.144** – *22/10/2026*  
**Novidades & Melhorias** 
- 📱 **[HOME]**: Corrige conflito de chamadas que causava erro ao buscar dados da empresa.
- 📦 **[PEDIDOS]**: Nova configuração de pedidos sincronizados, corte de pedidos sincronizados a partir de um limite de tempo.


## **🚀 1.2.143** – *20/10/2026*  
**Novidades & Melhorias** 
- 💵 **[FLEX]**: Mudanças nas informações mostradas na tela, remoção de sugestão de limite diário.
- 💵 **[LIMITES]**: Correção na barra de progresso dos limites de crédito do cliente, mostrando corretamente os valores e a progressão do uso desses créditos.
- 📦 **[PEDIDOS]**: Corrige comportamento ao trocar o cliente de um pedido em um orçamento já criado, se o cliente for inadimplente, o pedido passa a ficar bloqueado.


## **🚀 1.2.142** (BETA INTERNO) – *19/10/2026*  
**Novidades & Melhorias** 
- 💵 **[FLEX]**: Supervisores agora conseguem ver o extrato flex dos vendedores supervisionados.
- 📦 **[PEDIDOS]**: Corrige bloqueio de pedidos quando o valor total excede o limite de credito disponivel. 


---
## **🚀 1.2.141** (BETA INTERNO) – *16/10/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Corrige preço do cabeçalho do pedido enviado, mostrando valor correto considerando tributos


---
## **🚀 1.2.140** (BETA INTERNO) – *14/10/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Corrige pedidos bloqueados que apareciam na aba de enviados como cancelados.
- 📦 **[PEDIDOS]**: Corrige carregamento dos detalhes financeiros do cliente, na tela de novo pedido.


---
## **🚀 1.2.139** (BETA INTERNO) – *14/10/2026*  
**Novidades & Melhorias** 
- 👤 **[CLIENTES]**: Melhora filtragem e listagem de clientes, ajustando a performance em todas as telas.
- 📦 **[PEDIDOS]**: Corrige cálculo de desconto ao editar o produto.
- 📦 **[PEDIDOS]**: Corrige filtro de produtos na tela de pedidos, filtragem pelo nome fica disponível enquanto não avançar de tela.
- 📱 **[DESIGN]**: Corrige cores de textos no modo escuro, facilitando a leitura.


---
## **🚀 1.2.138** (BETA INTERNO) – *13/10/2026*  
**Novidades & Melhorias**  
- 📦 **[EMPRESA]**: Corrige configuração de ST Embutido, que desconsidera cálculo de ST quando ativado.
- 📦 **[EMPRESA]**: Correção de configuração de prazo inadimplência, ajustando a sincronização do valor e corrigindo lógica de dias.
- 📦 **[PEDIDOS]**: Corrige comportamento de desfoque no input de totais de um produto.


---
## **🚀 1.2.137** (BETA INTERNO) – *09/10/2026*  
**Novidades & Melhorias** 
- 📱 **[DESIGN]**: Corrige textos com mais de 1 linha, trazendo quebra de linha e ajuste refinado. (Razão social na tela de detalhes de clientes e campo de observações do detalhes do pedido)
- 👤 **[USUÁRIO]**: Corrige configuração de usuário que libera a criação de novos clientes.
- 💵 **[IMPOSTOS]**: Correção de cálculo de impostos em clientes com diferentes operações registradas.
- 📱 **[DESIGN]**: Correções de cores e fontes no modo escuro, para facilitar a visão e padronizar o aplicativo.


---
## **🚀 1.2.136** (BETA INTERNO) – *09/10/2026*  
**Novidades & Melhorias** 

- 📦 **[PRODUTOS]**: Adiciona preço unitário promocional da tela de personalização de produtos, no pedido novo.
- 📱 **[DESIGN]**: Corrige a margem e espaços do card de saldo flex.
- 📱 **[DESIGN]**: Adiciona carrossel e compartilhamento de produtos, dentro da personalização do produto, em pedido novo.
- 📱 **[DESIGN]**: Corrige alguns espaços em branco na homepage do app. 
- 📦 **[EMPRESA]**: Corrige criação de tabelas ao limpar dados do aplicativo, depois da limpeza um erro de tabela não criada aparecia.


---
## **🚀 1.2.135** (BETA INTERNO) – *02/10/2026*  
**Novidades & Melhorias** 

- 📱 **[DESIGN]**: Corrige textos com mais de 1 linha, trazendo quebra de linha e ajuste refinado. (Razão social na tela de detalhes de clientes e campo de observações do detalhes do pedido)
- 📱 **[SYNC]**: Limite de 5 dias sem sincronização, ao abrir o app offline e for detectado mais de 5 dias de atraso na sincronização, o login vai ser bloqueado e vai ser avisado da necessidade de atualização dos registros.
- 📦 **[PEDIDOS]**: Correção do cálculo de imposto ICMS-ST em pedidos do mesmo estado.


---
## **🚀 1.2.134** (BETA INTERNO) – *01/10/2026*  
**Novidades & Melhorias** 

- 💵 **[IMPOSTOS]**: Correção nos valores do cálculo de ICMS-ST.
- 📦 **[PEDIDOS]**: Correção de bug que impedia a visualização de pedidos que foram feitos no força de vendas e no easydata.
- 📦 **[PEDIDOS]**: Ao enviar pedidos, bloquear demais botões para evitar conflitos e cliques acidentais.
- 📦 **[PEDIDOS]**: Ao editar os totais de um produto, aparecia um placeholder de 1% no campo de desconto/acréscimo.
- 📦 **[PEDIDOS]**: Filtro de vendedores, é possível filtrar por mais de um vendedor, na tela de pedidos e na tela de clientes.
- 👤 **[CLIENTES]**: Filtro de cidades, agora é possível filtrar clientes de cidades específicas.


---
## **🚀 1.2.133** (BETA INTERNO) – *25/09/2026*  
**Novidades & Melhorias** 

- 📦 **[PEDIDOS]**: Mais algumas mudanças dos filtros, na listagem de pedidos, agora vai ser possível selecionar qualquer combinação entre os filtros de status disponíveis.
- 📦 **[PEDIDOS]**: Correção de bug que não mostrava pedidos enviados, feitos pelo vendedor logado, quando ele é um supervisor.
- 📦 **[PEDIDOS]**: Corrige a visualização dos preços dos pedidos, considerando os preços vindos dos cálculos de tributos.
- 📦 **[PEDIDOS]**: Corrige aplicação de descontos da condição de pagamento, não adiciona desconto nos produtos em promoção.
- 📦 **[PRODUTOS]**: Correção de produtos novos, mostrando nos cards a medalha de produto novo.
- 📦 **[PRODUTOS]**: Adiciona mais algumas mudanças de design na tela de personalização de produto, dentro do pedido novo.


---
## **🚀 1.2.132** (BETA INTERNO) – *23/09/2026*  
**Novidades & Melhorias** 

- 📦 **[PRODUTOS]**: Correção de bug ao adicionar produtos com estoque negativo, com a configuração de controlar estoque ativo, que resultava no valor negativo no campo de quantidades do produto.
- 📦 **[PEDIDOS]**: Correção do comportamento do input de totais do pedido, ao ser desfocado ou alterando quantidades, não estava sendo refletido no valor total.
- 📦 **[PEDIDOS]**: Redesign do modal de personalização do produto.
- 📦 **[PEDIDOS]**: Correção ao enviar pedido na tela de detalhes do pedido, nenhum indicativo era apresentado.
- 📦 **[PEDIDOS]**: Refatoração dos filtros, na listagem de pedidos, agora vai ser possível selecionar qualquer combinação entre os filtros de status disponíveis.
- 📦 **[PEDIDOS]**: Correção de bug que não mostrava pedidos feitos pelo vendedor logado, quando ele é um supervisor.
- 📦 **[PEDIDOS]**: Correção do comportamento de input ao criar novo pedido, que não fechava ao transitar entre telas.
- 📦 **[EMPRESA]**: Nome da empresa atual sempre aparece no canto superior, priorizando o nome de exibição configurado.


---
## **🚀 1.2.131** (BETA INTERNO) – *18/09/2026*  
**Novidades & Melhorias** 

- 📱 **[HOME]**: Utilização do nome exibição na tela inicial, caso esteja disponível, no lugar do nome fantasia.
- 📱 **[SYNC]**: Corrige comportamento de erro na sincronização, quando acontece erros nos módulos, ele continua com dados salvos ou volta para a tela de login, evitando registros errados. 

---
## **🚀 1.2.130** (BETA INTERNO) – *17/09/2026*  
**Novidades & Melhorias** 

- 📦 **[PRODUTOS]**: Correção na visualização dos nomes de produtos, quebra de linha quando o nome do produto é grande.
- 📦 **[PRODUTOS]**: Adicão de filtro de grupos na listagem de produtos.
- 📦 **[PRODUTOS]**: Adição de preço unitário por embalagem, em itens que possuem embalagem.
- 📦 **[PRODUTOS]**: Adiciona estoque por quantidade de itens que possuem embalagem.
- 💵 **[IMPOSTOS]**: Ajuste do icms st, considerando o st embutido da empresa escolhida. 
- 📦 **[PEDIDOS]**: Adiciona os valores de tributação na tela de detalhes do pedido.
- 📦 **[PEDIDOS]**: Retira o valor de produtos cancelados do totais do pedido.
- 📦 **[PEDIDOS]**: Adiciona funcionalidade de edição de total de um produto.
- 👤 **[CLIENTES]**: Filtro de adimplentes/inadimplentes na listagem de clientes.
- 📱 **[SYNC]**: Ajuste na sincronização da tabela de tributação (ncm) e ajustes para diminuir a demora e lentidão pós sincronização.


---
## **🚀 1.2.129** (BETA INTERNO) – *11/09/2026*  
**Novidades & Melhorias** 

- 💵 **[IMPOSTOS]**: Nova funcionalidade de cálculo de tributos, agora ao selecionar produtos é possível acompanhar os impostos que incidem no respectivo item.
- 📦 **[PEDIDOS]**: Mudanças de layout para melhor visualização dos totais dos pedidos listados.
- 📦 **[PRODUTOS]**: Correção de bug que atrapalhava a visualização da lista de produtos, principalmente em situações com muitos produtos.
- 📦 **[PRODUTOS]**: Correção de bug que mostrava valor promocional em produtos fora do período de promoção.

---
## **🚀 1.2.128** – *09/09/2026*  
**Novidades & Melhorias** 

- 💵 **[LIMITES]**: Correção de bug que mostrava limites de 100% quando não havia descontos/acréscimos configurados.
- 👤 **[PERFIL]**: Ajustes nos textos da tela de perfil
- 💵 **[FLEX]**: Ajustes em pedidos utilizando desconto flex, casos sem saldo flex disponível e que excedem o desconto flex, agora podem ser aprovados pelo supervisor


---
## **🚀 1.2.127** – *08/09/2026*  
**Novidades & Melhorias** 

- 📦 **[EMPRESA]**: Nome da empresa atual sempre aparece no canto superior, para melhorar o suporte e evitar confusões na hora de fazer pedidos. 
- 📦 **[PEDIDOS]**: Ajustes na visualização de totais de pedidos, voltando a mostrar os valores totais dos pedidos filtrados e mostrados na tela.


---
## **🚀 1.2.126** – *04/09/2026*  
**Novidades & Melhorias** 

- 📦 **[PEDIDOS]**: Ajuste no acréscimo percentual, corrigindo o valor enviado para o EasyData.
- 📦 **[PEDIDOS]**: Ajustes visuais na tela de novos pedidos e detalhes de pedidos.
- 📦 **[PEDIDOS]**: Nova funcionalidade de desconto automático de clientes.


---
## **🚀 1.2.125** – *02/09/2026*  
**Novidades & Melhorias** 

- 📱 **[HOMEPAGE]**: Botão de voltar da opção de trocar empresa, desloga do vendedor atual.
- 📦 **[PEDIDOS]**: Novo alerta de pedidos em aberto fora do período do filtro ativo.
- 📦 **[PEDIDOS]**: Ajustes de cálculos de pedidos, mudanças na ordem de cálculos de descontos/acréscimos, para englobar os ajustes de condição de pagamento.
- 💵 **[PAGAMENTO]**: Mudanças na abordagem de troca de condição, os descontos não são mais zerados, e sim recalculados se baseando na nova condição de pagamento.
- 👤 **[CLIENTES]**: Correção de bug que impossibilitava a sincronização de clientes de vendedores supervisionados.
- 📦 **[FILTROS]**: Input de pesquisa nos dropdowns de filtros, nas telas de listagem de cliente e listagem de pedidos.  
- 📦 **[PRODUTOS]**: Ajustes nos itens e informações da tela de detalhes dos produtos.
- 📱 **[DESIGN]**: Nova Splash Screen e ícones.
- 📱 **[DESIGN]**: Animações nos ícones de filtros.


---
## **🚀 1.2.124** – *01/09/2026*  
**Novidades & Melhorias** 
- 📦 **[PEDIDOS]**: Novo alerta de pedidos em aberto fora do período do filtro ativo.
- 👤 **[CLIENTES]**: Correção de bug que impossibilitava a sincronização de clientes de vendedores supervisionados.
- 📦 **[PRODUTOS]**: Ajustes nos itens e informações da tela de detalhes dos produtos.
- 📱 **[DESIGN]**: Nova Splash Screen e ícones.


---
## **🚀 1.2.123** (BETA INTERNO) – *28/08/2026*  
**Novidades & Melhorias** 
- 📱 **[DESIGN]**: Melhorias visuais e de layout, para melhor usabilidade e visualização do aplicativo
  - Novo Header com input de busca adaptável, e com opções de filtro, menor e aproveitando melhor o espaço utilizado.
  - Novas visualizações de produtos, com as mesmas informações, porém ajustado para mais tamanhos de telas e de forma mais agradável.
  - Home page ajustada, para melhor aproveitamento do espaço disponível em telas.
  - Ajustes na listagem dos clientes, e na disposição das informações no detalhamento do cliente.
  - Correção de alguns cards e estilos no modo escuro, que impossibilitava ou atrapalhava a leitura das informações.


---
## **🚀 1.2.122** (BETA INTERNO) – *25/08/2026*  
**Novidades & Melhorias** 
- 👤 **[CLIENTES]**: Correção de bug que não **removia clientes** de vendedores que não são mais supervisionados.
- 💵 **[PAGAMENTO]**: Funcionalidade que mostra as porcentagem de **desconto/acréscimo** de cada **condição de pagamento** na tela de informações adicionais
- 📦 **[PRODUTOS]**: Melhoria na exibição de produtos, a partir do **estoque** disponível.
- 📦 **[PRODUTOS]**: Remoção de **filtros** de estoque e fotos dos produtos.
- 👤 **[CLIENTES]**: Filtragem de **clientes** a partir do vendedor, quando o aplicativo é usado por um **supervisor**.
- ⚙️ **[CONFIGURAÇÕES]**: Nova configuração de exibição de produtos apenas com **estoque positivo**.
- ⚙️ **[CONFIGURAÇÕES]**: Nova configuração de **bloqueio** na criação de clientes.
- 📦 **[PEDIDOS]**: Correção de bug que não **removia pedidos** de vendedores que não são mais supervisionados e de supervisores sem acesso a visualização de pedidos de vendedores supervisionados.
---


## **🚀 1.2.121** (BETA INTERNO) – *20/08/2026*  
**Novidades & Melhorias** 
- 💵 **[PAGAMENTO]**: Funcionalidade de **desconto/acréscimo** a partir da **condição de pagamentos**.
- 📦 **[PRODUTOS]**: **Prazo personalizado** para exibição de produtos novos
- 📦 **[PEDIDOS]**: Correção de bug que permitia envios de pedidos com **desconto maior que o permitido**.
- 👤 **[CLIENTES]**:  Correção de **validação do formulário** de cadastro de novos clientes, agora as mensagens são mais diretas, mostrando o que é obrigatório ou que está faltando.
- 👤 **[CLIENTES]**: Correção de clientes **bloqueados/inativos**, mostrando apenas o necessário e impedindo pedidos de clientes bloqueados.


---
## **🚀 1.2.120** – *12/08/2026*  
**Novidades & Melhorias**  
- 📦 **[PEDIDOS]**: Nome da empresa na tela de novo pedido, para **melhor visualização** e menos confusão.
- 📦 **[PEDIDOS]**: **Número de registro** do cliente na listagem de clientes, para facilitar a busca e visualização.
- 📦 **[PEDIDOS]**: **Checkbox** de seleção de pedidos sempre aparece na listagem.
- 📦 **[PEDIDOS]**: Criação de funcionalidade de **envio de pedidos** diretamente da tela de detalhes.


---
## **🚀 1.2.119** – *07/08/2026*  
**Novidades & Melhorias**  
- 👤 **[Clientes]**: Correção de bug que impossibilitava a **sincronização dos clientes** ao limpar dados da aplicação


---
## **🚀 1.2.118** – *06/08/2026*  
**Novidades & Melhorias**  
- 👤 **[Clientes]**: Correção de **bloqueios** (Cliente inativo e cliente bloqueado) na listagem de clientes.


---
## **🚀 1.2.117** – *04/08/2026*  
**Novidades & Melhorias**  
- 💵 **[FLEX]**: Corrigindo **mensagens de erro** de Saldo Flex indisponível em contas sem Flex ativo.
- 📦 **[PEDIDOS]**: Implementação de **reversão de liberações** de supervisor, caso alguma liberação de desconto/acréscimo esteja incorreta é possível reverter esse registro.
- 📦 **[PEDIDOS]**: Mensagem de bloqueio/liberação de supervisor agora mostra o **nome do supervisor responsável**.


---
## **🚀 1.2.116** – *03/08/2026*  
**Novidades & Melhorias**  
- 🗑️ **[LIMPEZA DE DADOS]**: Ferramenta de **limpeza de dados** integrada ao aplicativo não fecha mais o app, apenas desloga a conta do usuário/vendedor.
- 📄 **[PDF]**: Geração de PDF de pedidos quando a empresa não possui um modelo de impressão salvo, **modelo padrão** é acionado.
- 📦 **[PRODUTOS]**: **Carrossel** de fotos em produtos com múltiplas imagens.


---
## **🚀 1.2.115** – *31/07/2026*  
**Novidades & Melhorias**  
- 📦 **[NOVO PEDIDO]**: Data de **inadimplência** no resumo financeiro do cliente.
- 👤 **[PERFIL]**: Data de **inadimplência** nas informações de perfil do usuário.
- 📦 **[PEDIDO]**: Validação de **inadimplência**, liberar o usuario com venda inadimplente liberada, mesmo que exceda os dias de bloqueio definidos pela empresa


# 🏷️ Versões Principais (Major Versions)

> Visão geral das **mudanças estruturais** por versão principal.  
- **Releases menores/patches**: consulte o **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/Easy-Vendas#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)** para correções e incrementos contínuos.
---

## 🟥 1.0 — Base Tecnológica
**O que mudou**
- 🧱 **Runtime**: atualização para **React Native**.

**Impacto**
- Melhora de **performance** e **segurança** de base.

**Ações recomendadas**
- Garantir compatibilidade de **plugins** e **extensões**.

---

## 📌 Notas 
- **Releases menores/patches**: consulte o **[Changelog](https://github.com/EasyData-Solutions/Documentacao/wiki/Easy-Vendas#-novidades-das-%C3%BAltimas-vers%C3%B5es---changelog)** para correções e incrementos contínuos.