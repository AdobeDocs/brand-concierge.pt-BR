---
title: Gerenciar um concierge
description: Saiba como criar uma Brand Concierge a partir de um site, configurar suas integrações, habilidades, instruções, tom e estilo visual e testá-la antes da implantação.
toc: true
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
source-git-commit: 79bc10f81631c3a1bc6a99f5c0aa63b4aade8e5e
workflow-type: tm+mt
source-wordcount: '1955'
ht-degree: 1%
---

# Gerenciar um concierge

Um concierge é criado a partir de um site da marca e pode ser refinado com integrações, habilidades, instruções, configurações de tom e voz, estilos visuais e componentes de bate-papo. Use a visualização para testar as alterações antes de implantar deliberadamente o concierge para os visitantes.

## Visão geral

| Item | Detalhes |
|---|---|
| Usuário primário | Profissional de marketing que usa a configuração de autoatendimento |
| Suporte adicional | As integrações Commerce e B2B podem exigir códigos, chaves ou configuração de uma equipe de TI, comércio ou vendas |
| Tempo típico | Cerca de 5 minutos para criar um concierge de linha de base; é necessário um tempo contínuo para refinamento e teste |
| Implantação | Separado da criação; a criação de um concierge não o torna visível para os visitantes do site |

>[!NOTE]
>
>Uma sandbox pode conter vários concierges. Cada concierge tem sua própria configuração e as concierge podem ser excluídas da lista de concierge.

## Criar um concierge

Criar um concierge a partir de um único URL do site é o ponto de partida recomendado para um usuário pela primeira vez. O sistema cria uma linha de base de trabalho sem exigir configuração manual.

1. Insira a URL do site da marca e selecione **Criar**.

1. Revise a expressão de marca gerada. O sistema analisa o tom do site e propõe atributos como formalidade, calor, jovialidade e energia. Ajuste os valores conforme necessário e selecione **Continuar**.

1. Revise o perfil de marca gerado. O perfil pode incluir a meta da marca, os produtos e serviços, o público-alvo, os valores da marca, os principais diferenciais e os casos de uso comuns. Edite o perfil conforme necessário e selecione **Continuar**.

1. Revise as instruções de início, as medidas de proteção e as sugestões geradas. Por exemplo, as medidas de proteção podem excluir tópicos legais, tópicos de conformidade ou discussões de concorrentes, enquanto as sugestões podem fornecer ideias de prompt de acompanhamento. Edite o conteúdo conforme necessário e selecione **Salvar**.

1. Aguarde o sistema aplicar a configuração de linha de base. O sistema também cria um estilo visual padrão usando cores e fontes desenhadas no site e ativa habilidades e integrações de linha de base, como uma habilidade geral de pergunta e resposta conectada ao conteúdo do site.

1. Testar o concierge na visualização. As visualizações para desktop e dispositivos móveis estão disponíveis. Select **Novo** para reiniciar uma conversa de teste.

>[!IMPORTANT]
>
>Criar um concierge não o torna visível para os visitantes. A implantação é uma etapa separada e deliberada. Você pode revisar a configuração a qualquer momento antes da implantação.

## Entender o que é configurado automaticamente

Os seguintes itens são configurados automaticamente quando você cria um concierge:

| Item | Configuração |
|---|---|
| Conteúdo da knowledge base | Criado a partir das páginas principais do site por meio de um rastreo em segundo plano que é iniciado automaticamente |
| Integração da Pesquisa na knowledge base | Aponta automaticamente para o conteúdo rastreado |
| Habilidade do Site Advisory | Ativo por padrão, para que o porteiro possa responder a perguntas gerais imediatamente |

## Entender habilidades e integrações

O Composer, a interface usada para criar e configurar uma concierge, usa dois conceitos relacionados:

- **Integração:** uma conexão com uma fonte de dados, como conteúdo de site ou um catálogo de produtos em tempo real. Uma integração recupera informações, mas não toma decisões por si só.
- **Habilidade:** um comportamento que determina o que o porteiro faz, quando o faz e quais integrações ele pode usar.

Uma integração pode atender a várias habilidades, e uma habilidade pode usar várias integrações. Por exemplo, uma única conexão de catálogo de produtos pode dar suporte a vários casos de uso relacionados a produtos sem ser recriada para cada habilidade.

## Configurar integrações

**Procurar Integrações** do Select para exibir o catálogo de integração disponível.

| Integração | Finalidade | Notas |
|---|---|---|
| Pesquisa na knowledge base | Pesquisa o conteúdo do site | Configurado automaticamente quando o concierge é criado |
| Pesquisa com IA de conteúdo | Pesquisa conteúdo do AEM Sites | Relevante para clientes do AEM Sites as a Cloud Service |
| Vinculação de entidade | Resolve o produto ou as menções de marca na mensagem de um visitante para entidades de catálogo específicas | Integração de suporte, normalmente usada junto com uma integração de pesquisa em vez de sozinha |
| COMMERCE MCP | Conecta-se a um catálogo Adobe Commerce em tempo real para pesquisa de produtos, detalhes de produtos e comparações | Não habilitado por padrão; requer códigos ou chaves do comércio ou da equipe de TI |
| Reserva de Reunião | Permite aos visitantes reservar uma reunião com um representante de vendas | Exige configuração com o calendário de um representante de vendas. Consulte [Chat e reserva de reunião em tempo real](../sales-handoff/overview.md). |
| Bate-papo ao vivo | Conecta visitantes com um representante de vendas ao vivo | Exige configuração com a disponibilidade de um representante de vendas. Consulte [Chat e reserva de reunião em tempo real](../sales-handoff/overview.md). |

### Ativar e configurar uma integração

1. Abra o bloco de integração e selecione **Editar**.

1. Para a **Pesquisa na Base de Dados de Conhecimento**, selecione a fonte de conhecimento a ser pesquisada. Você pode renomear a conexão, por exemplo `Website content`.

1. Para o **Commerce MCP**, insira os seguintes valores fornecidos pelo Adobe Commerce ou pela equipe de TI e conecte:
   - ID do ambiente
   - Código do site
   - Armazenar código
   - Código de exibição da loja
   - Chave de API

1. Selecione **Salvar**. A integração é mostrada como conectada e pode ser visualizada, editada ou removida.

É possível adicionar mais de uma instância da mesma integração, como instâncias que apontam para diferentes fontes de conhecimento. Uma habilidade pode ser configurada para usar uma instância de integração específica.

## Configurar habilidades

As habilidades determinam o que um porteiro pode fazer pelos visitantes. **Procurar Habilidades** do Select para exibir o catálogo de habilidades disponível.

| Habilidade | Finalidade | Integração ou configuração necessária |
|---|---|---|
| Aviso do site | Responde perguntas gerais sobre a marca, incluindo perguntas frequentes, políticas, preços, instruções e tópicos de suporte | Conteúdo do site; ativo por padrão |
| Aviso do produto | Ajuda os visitantes a descobrir e pesquisar produtos por meio de cartões de produto baseados em nome e perguntas sobre produtos em prosa | Pesquisa na Base de Dados de Conhecimento, Vinculação de Entidade |
| Descoberta do catálogo Adobe Commerce | Pesquisa, pesquisa, filtra e recupera detalhes sobre produtos de um catálogo em tempo real | Integração do Commerce MCP |
| Comparação de produtos do Adobe Commerce | Fornece uma comparação lado a lado de produtos nomeados | Integração do Commerce MCP |
| Transmissão para vendas | Sugere e facilita um chat ao vivo com um representante de vendas ou uma reserva de reunião | Integração com o Live Chat, integração com a Meeting Booking |

### Ativar e configurar uma habilidade

1. Abra o bloco de habilidades e selecione **Modificar**.

1. Defina o nome, a descrição e as intenções da habilidade. Intenções são as frases ou os tópicos que devem disparar a habilidade, como `pricing` ou `compare products`. É possível adicionar várias intenções.

1. Se a habilidade exigir uma integração, anexe a integração necessária. Por exemplo, uma habilidade comercial exige Commerce MCP. Como alternativa, selecione **Usar recomendado** para permitir que o Composer selecione automaticamente uma integração apropriada.

1. Revise e edite as instruções iniciais da habilidade, conforme necessário.

1. Select **Salve** e teste a alteração na pré-visualização ao vivo.

>[!TIP]
>
>Se duas habilidades puderem responder à mesma pergunta, o roteamento poderá se tornar inconsistente. Mantenha acionadores de habilidades distintos e específicos em vez de usar intenções sobrepostas.

## Adicionar instruções de concierge

Use o campo de instruções do concierge para manter as respostas alinhadas às diretrizes da marca. As instruções podem definir:

- Uso da marca comercial
- Estrutura de resposta
- Tópicos a serem evitados

Digite as instruções diretamente no campo de texto. Quando você salva as instruções, o concierge atualiza automaticamente seu comportamento. Teste o resultado imediatamente na pré-visualização ao vivo.

A mesma área também inclui o seguinte conteúdo editável:

- **Medidas de proteção:** comportamentos ou tópicos que o concierge deve evitar.
- **Sugestões:** Acompanhe as ideias do prompt que podem ser mostradas após uma resposta.

## Melhorar respostas usando conversas e avaliações

Use conversas com visitantes e feedback para identificar onde o Brand Concierge precisa de conteúdo de origem mais claro ou instruções mais específicas. Isso conecta a revisão contínua com as ferramentas de configuração e teste no Composer.

Para uma concierge já ativa, valide as alterações em um ambiente de teste antes de aplicá-las à produção.

1. [Revise as transcrições e os comentários da conversa](../analytics/analytics.md#review-conversation-transcripts) para entender o que os visitantes perguntam e onde as respostas precisam ser aprimoradas. Procure perguntas recorrentes, informações ausentes ou respostas que não sigam as instruções desejadas.

1. Identifique se a lacuna está na informação disponível para o concierge ou em como ele deve responder. Atualize a [fonte de conhecimento](../knowledge-sources/knowledge-sources.md) relevante quanto a conteúdo ausente ou impreciso, ou refine as instruções de concierge para estrutura de resposta, diretrizes de marca e tópicos a serem evitados.

1. Salve as atualizações da fonte de conhecimento e das instruções no Composer. Salvar essas alterações não requer a reimplantação do código do site. Permita que qualquer processamento de fonte de conhecimento necessário seja concluído antes de testar as respostas que dependem do conteúdo atualizado. Esta orientação se aplica às alterações na fonte de conhecimento e na instrução, não às alterações no cliente da Web ou no código de integração.

1. Teste as alterações salvas na visualização ao vivo e use [conjuntos de avaliação](../evaluation/evaluation.md) para comparar as respostas com as esperadas. Inclua perguntas representativas das conversas analisadas, revise os resultados sinalizados e refine, salve e teste novamente a configuração, conforme necessário.

>[!TIP]
>
>Se sua equipe tiver consultas de pesquisa no site disponíveis, revise consultas não identificadas manualmente para identificar as informações de que os visitantes precisam e as lacunas no conteúdo. As consultas dos representantes da Select são perguntas de avaliação e fornecem as respostas esperadas com base em suas fontes de conhecimento.

## Configurar tom e voz

As configurações de tom e voz controlam o comprimento da resposta e os atributos de tom, incluindo:

- Formal ou casual
- Quente ou neutro
- Brincalhão ou sério

As seleções são salvas automaticamente. Teste o resultado na pré-visualização ao vivo depois de fazer as alterações.

## Configurar o estilo visual

As configurações de estilo visual controlam a aparência do concierge, incluindo, mas não limitado a:

- Cores
- Fontes
- Texto da mensagem de boas-vindas
- Texto do aviso legal
- Cores do cartão

Edite as configurações na interface do usuário e use a pré-visualização ao vivo para revisar as alterações. Select **Salve** para tornar as alterações permanentes.

## Configurar componentes do chat

Os componentes de Chat controlam os elementos individuais que os visitantes veem na janela de chat. Select um componente na interface do usuário para abrir as configurações em um painel lateral.

| Componente | O que ele controla |
|---|---|
| Bolha de bate-papo | A aparência das mensagens do visitante e das mensagens de concierge |
| Iniciar aviso ou avisar pílulas | Perguntas de abertura sugeridas, especialmente as mostradas em dispositivos móveis |
| Sugestões de acompanhamento | Próximas perguntas sugeridas após uma resposta |
| Barra de entrada | A caixa de mensagem que os visitantes usam para inserir uma pergunta |
| Citações | Se e como as referências de origem aparecem em uma resposta |
| Feedback | O controle de classificação de miniatura ou miniatura mostrado após cada resposta |
| Cartão do produto | O layout e o estilo dos cartões de produto, incluindo cores e botões |

## Configurar a reserva da reunião e o chat ao vivo

A Reserva de Reunião e o Bate-papo ao Vivo permitem que os visitantes agendem reuniões com os representantes de vendas ou iniciem um bate-papo ao vivo com um representante. Esses recursos são fornecidos por um produto complementar chamado [!DNL Adobe Marketo Qualifier] e são oferecidos aos visitantes por meio da habilidade **[!UICONTROL Transferência para vendas]**.

### Funções e responsabilidades

- **Profissional de marketing:** Configura a habilidade e as integrações na Brand Concierge.
- **Representante de vendas:** conecta seu próprio calendário e configura a disponibilidade em [!DNL Adobe Marketo Qualifier].

### Configurar a Reserva da Reunião ou o Bate-papo ao Vivo

Para obter o procedimento completo, consulte [Chat ao vivo e reserva de reunião](../sales-handoff/overview.md). A configuração tem quatro partes:

1. [Configurar representantes no Adobe Marketo Qualifier](../sales-handoff/representative-setup.md) — conecte um calendário, defina o email de confirmação e defina o calendário e a disponibilidade do chat ao vivo.

1. [Rotear conversas para representantes](../sales-handoff/routing-rules.md) — escolha round robin, um agente direto ou regras de roteamento personalizadas.

1. [Ativar chat ao vivo e reserva de reunião](../sales-handoff/configure-in-composer.md) — conecte as integrações da **[!UICONTROL Reserva de Reunião]** e do **[!UICONTROL Chat ao Vivo]** e ative a habilidade **[!UICONTROL Transmissão para vendas]**.

1. Select **Simular** para testar a experiência completa. Insira uma pergunta de exemplo e confirme se ela é direcionada para o fluxo correto de habilidades e engajamento.

### Comportamento após a implantação

Quando os recursos estiverem ativos:

- Os bate-papos de entrada ao vivo aparecem para representantes disponíveis em tempo real na [caixa de entrada do chat](../sales-handoff/chat-inbox.md).
- As reuniões marcadas são exibidas em uma exibição de reunião, e um Relatório de Desempenho de Reunião está disponível no Analytics. Consulte [Monitorar reuniões e chats ao vivo](../sales-handoff/monitor.md).
- Envolvimentos de reunião e chat são enviados para a Marketo como atividades, junto com dados de atividade existentes. Consulte [dados do Brand Concierge no Marketo Engage](../sales-handoff/marketo-activities.md).

## Compartilhar um link de visualização

Um link de visualização compartilhável permite que as partes interessadas revisem e interajam com uma concierge sem acesso ao Composer e sem implantar a concierge em um site ativo.

1. Na tela de visualização do concierge, gere um link de visualização compartilhável.

1. Compartilhe o link com revisores.

1. Os revisores podem interagir com a concierge por meio do link sem fazer logon no Composer.

## Testar antes da implantação

Use a experiência de visualização ou simulação após cada alteração significativa de configuração. No mínimo, verifique o seguinte:

- O concierge responde a perguntas gerais do conteúdo do site desejado.
- Cada habilidade responde somente aos acionadores desejados.
- As integrações necessárias estão conectadas e apontam para a fonte de dados correta.
- As pesquisas e comparações de produtos usam a instância do MCP ou do Catálogo de produtos do Commerce pretendida.
- Reserva de reunião e rota de bate-papo ao vivo para os representantes pretendidos.
- Tom, voz, instruções, medidas de proteção e sugestões produzem as respostas esperadas.
- Estilos visuais e componentes de bate-papo são exibidos corretamente em visualizações móveis e de desktop.
- As partes interessadas podem revisar a experiência por meio do link de visualização compartilhável, se usado.
