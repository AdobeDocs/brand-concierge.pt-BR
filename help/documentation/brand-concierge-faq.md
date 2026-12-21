---
title: Perguntas frequentes
description: Obtenha respostas para perguntas frequentes sobre o Adobe Brand Concierge.
role: User,Admin
level: Beginner
TQID: https://experienceleague.adobe.com/R-s7wgJ5jtCXnBiLMVdW-6db7cTgSgaJwq4x6IlEJqY
product_v2:
  - id: b6ee73fe-bdc6-47d9-99a2-80194514dd40
    internal-label: Brand Concierge
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: c1f41fdeb2783cd45dbbffcddee5880464032315
workflow-type: tm+mt
source-wordcount: '2782'
ht-degree: 1%
---
# Perguntas frequentes

Leia esta seção para obter respostas a perguntas frequentes sobre o Brand Concierge.

## Geral

### Por que usar o Brand Concierge? Qual problema isso resolve?

O Adobe Brand Concierge é uma plataforma de conversação agênica que ajuda as marcas a engajarem compradores por meio de conversas personalizadas e os orienta desde a descoberta de produtos ou serviços até a próxima etapa da jornada de compra. Em vez de exigir que os compradores naveguem por várias páginas e conectem as informações eles mesmos, isso permite que descrevam suas necessidades, explorem opções e tomem ações relevantes dentro da conversa.

A Brand Concierge combina suas fontes de conhecimento configuradas com o contexto de conversa e os dados do cliente disponíveis por meio de integrações configuradas para tornar a experiência relevante para o comprador. Os visitantes podem fazer perguntas, comparar ofertas e continuar explorando com base em seus interesses e requisitos. Com as habilidades e integrações apropriadas configuradas, eles também podem adicionar produtos a um carrinho por meio da integração nativa do Adobe Commerce MCP (Model Context Protocol), preencher formulários por meio de uma integração padrão, marcar uma reunião ou conectar-se com um representante humano.

Sua equipe configura as fontes de conhecimento, a expressão de marca, as habilidades e as integrações que moldam essa experiência. A Brand Concierge também avalia conversas e recomenda atualizações para ajudar sua equipe a melhorá-las ao longo do tempo. O objetivo é simplificar a jornada de compra, conectando as ações de descoberta, tomada de decisão e conversão em uma experiência de conversação consistente e alinhada à marca.

### Qual é a diferença entre o Brand Concierge e os chatbots?

O Brand Concierge usa IA gerativa para responder perguntas do visitante a partir das fontes de conhecimento configuradas do concierge, em vez de depender de respostas fixas e com script ou resultados genéricos da Web. Para obter informações sobre como configurar o conteúdo usado para responder perguntas, consulte [Criar e gerenciar fontes de conhecimento para o Brand Concierge](knowledge-sources/knowledge-sources.md).

### Posso usar o Brand Concierge para B2C e B2B?

Sim. Os casos de uso incluem:

* **B2C:** descoberta de produtos, assistência a compras, suporte ao cliente e recomendações personalizadas.
* **B2B:** Avaliações guiadas, comparações de recursos, agendamento de reuniões, roteamento de representantes de vendas, agendamento de consultas.

### Quais setores podem usar o Brand Concierge?

O Brand Concierge pode ser usado em diversos setores, inclusive varejo e comércio eletrônico, viagens e hospitalidade, serviços financeiros, saúde (com controles de conformidade), mídia e entretenimento, e tecnologia e software. Basicamente, qualquer setor que ajude os clientes a encontrar informações e tomar decisões pode se beneficiar com a implementação do Brand Concierge.

### O Brand Concierge precisa estar no mesmo domínio do meu site?

Não. O Brand Concierge é independente de domínio — a instância não precisa corresponder ao domínio do site em que está implantada.

## Dados e privacidade

### Os dados do cliente estão seguros?

Sim. A Brand Concierge garante a segurança dos dados do cliente aderindo à conformidade com o GDPR e a CCPA, processando dados na infraestrutura segura da Adobe, fornecendo controle sobre o uso de dados e protegendo as conversas por meio de criptografia e registro de auditoria.

Todas as conversas ocorrem em suas propriedades, não em servidores de terceiros.

### Os dados do cliente ficam em minha região?

Sim. A Brand Concierge cria residência de dados, de modo que os dados pessoais coletados durante uma conversa — por exemplo, um nome, endereço de email ou endereço de mala direta — permaneçam locais, de acordo com os regulamentos regionais aplicáveis.

### Quais fontes de dados posso conectar?

Você pode conectar os seguintes tipos de fontes de dados ao Brand Concierge:

| Tipo de Source de dados | Origens/Detalhes Disponíveis |
|------------------|---------------------------|
| **Produto e conteúdo** | Catálogos de produtos<br>Sistemas de inventário<br>Bases de conhecimento e documentação<br>Conteúdo de site via upload de URL CSV<br>Conteúdo do Adobe Experience Manager<br>Dados do Adobe Commerce |
| **Dados do cliente** | Perfis do Adobe Experience Platform<br>Dados de comportamento do Adobe Analytics<br>Atributos de clientes próprios<br>APIs de terceiros (configurado) |
| **Formato de arquivo CSV** | Uma coluna contendo URLs de sites<br>A Brand Concierge rastrea URLs e extrai conteúdo automaticamente<br>Processando atualizações de status em tempo real<br>Vários arquivos CSV podem ser carregados para diferentes áreas de conteúdo |

Todos os dados seguem suas regras de governança.

### Os clientes podem recusar a personalização?

Sim. Os clientes que recusarem recebem respostas úteis sem personalização comportamental. Você configura o tratamento de recusa para corresponder às suas políticas de privacidade.

### Há implicações de consentimento ou privacidade?

Sim. **Dados de conversa:** Se a conversa incluir informações pessoais ou identificáveis, a coleção, o armazenamento e o uso deverão estar em conformidade com a sua política de consentimento e privacidade (por exemplo, GDPR, CCPA). **Analytics:** quando o Concierge envia eventos para o Experience Platform ou o Analytics, esses eventos podem estar sujeitos ao seu consentimento e governança existentes (por exemplo, cadeias de consentimento, rótulos de uso de dados). Recomendamos tratar o Concierge como qualquer outra experiência digital própria: certifique-se de que o banner de consentimento e as preferências do site abranjam dados e análises de conversação e chat, e alinhe os dados do evento à sua estratégia de consentimento. Realizar análise legal e de conformidade antes da ativação.

## Perfis e personalização

### Os visitantes podem continuar uma conversa quando se movem entre páginas?

As conversas adesivas permitem que os visitantes continuem uma conversa do Brand Concierge em páginas no mesmo domínio e sessão. Uma sessão termina após 30 minutos de inatividade, e uma alteração no dia do calendário inicia uma nova sessão. Essa continuidade não se estende entre domínios e é diferente da memória de conversação de longo prazo. Confirme a ativação da conversa adesiva para sua implantação antes de depender da continuidade entre páginas.

### O Concierge usa perfis de clientes (por exemplo, Real-Time CDP) para adaptar as respostas? E se o visitante estiver em uma jornada?

O Brand Concierge pode personalizar as respostas usando o contexto da conversa e os dados do cliente disponíveis por meio de integrações configuradas. Isso inclui pesquisa e personalização de perfis por meio de uma integração nativa com o Adobe Real-Time Customer Data Platform (Real-Time CDP). Os dados disponíveis do cliente dependem das integrações configuradas para a implantação. Atualmente, não há suporte para respostas sensíveis ao estado da jornada.

## Implantação e linha do tempo

### Normalmente, quanto tempo leva para entrar no ar?

Com trabalho paralelo e colaboração ativa, muitas implementações entram em funcionamento em cerca de 6 a 9 semanas. O preparo pode começar rapidamente assim que suas entradas (URLs, catálogo, diretrizes de marca) estiverem prontas. Após a configuração do acordo e da produção, você passa pelo ajuste de qualidade e por uma implantação controlada (por exemplo, 5% e, em seguida, dimensionando para 100% em cerca de uma semana).

## Configuração e controle

### A adição de um URL de site inclui todas as páginas vinculadas e o PDF?

Não. Uma fonte de conhecimento de Links de site rastrea os URLs fornecidos individualmente, em um arquivo CSV ou por meio de um mapa de site. Ele não assimila automaticamente todos os links em uma página adicionada. Para incluir uma PDF vinculada a partir dessa página, forneça também o URL do PDF. Esse escopo se aplica aos Links do site, não ao índice de IA de conteúdo do AEM conectado. Consulte [Criar uma fonte de conhecimento de Links de Site](knowledge-sources/knowledge-sources.md#create-a-website-links-knowledge-source).

### O Brand Concierge repetirá uma resposta de perguntas frequentes aprovada palavra por palavra?

Não necessariamente. O Brand Concierge compõe respostas de suas fontes de conhecimento configuradas; incluindo uma seção de Perguntas frequentes, fornece informações, não um script fixo de resposta. Não trate a assimilação de perguntas frequentes ou instruções de resposta como garantia de redação textual. Consulte [Criar e gerenciar fontes de conhecimento para o Brand Concierge](knowledge-sources/knowledge-sources.md).

### Posso melhorar as respostas sem reimplantar o código do meu site?

Sim. Revise conversas e feedback, identifique informações de origem ausentes ou lacunas de instrução e salve a fonte de conhecimento ou as alterações de instrução correspondentes no Composer. Permitir que o processamento de origem necessário seja concluído e, em seguida, testar as alterações salvas nos conjuntos de pré-visualização e avaliação. Para uma concierge já ativa, valide em um ambiente de teste antes de aplicar alterações à produção. Essas alterações de configuração salvas não exigem reimplantação do código do site; as alterações no cliente da Web ou no código de integração são separadas. Consulte [Melhorar respostas usando conversas e avaliações](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Como as consultas de pesquisa no site podem ajudar a melhorar minha concierge?

Revise manualmente as consultas de pesquisa de site desidentificadas para identificar as informações de que os visitantes precisam e as lacunas no conteúdo. As consultas dos representantes da Select são perguntas de avaliação e fornecem as respostas esperadas com base em suas fontes de conhecimento. Use os resultados para refinar o conteúdo original ou as instruções e testar novamente. Consulte [Melhorar respostas usando conversas e avaliações](concierge-management/concierge-management.md#improve-responses-using-conversations-and-evaluations).

### Como controlar a voz da marca?

Você pode controlar a voz da marca diretamente na interface do usuário configurando elementos como tom (formal a casual), idioma (simples a técnico) e personalidade (por exemplo, útil, entusiasmado ou profissional). Além disso, você pode definir padrões de resposta usando modelos e exemplos, e estabelecer medidas de proteção para aplicar regras de conformidade e limites. Comece com os prompts de referência da Adobe e personalize essas configurações para refletir a identidade exclusiva de sua marca.

### Existem medidas de proteção de segurança integradas além do que eu configuro?

Sim. As medidas de proteção de segurança, juntamente com filtros de conteúdo e profanação, são aplicadas no nível do sistema, independentemente de sua própria configuração. Qualquer item específico da sua marca ou setor pode ser distribuído em camadas por meio das instruções que você configurar.

### O que acontece quando o Brand Concierge não pode responder uma pergunta?

Você pode configurar comportamentos de fallback para determinar como o Brand Concierge responde quando não consegue responder uma pergunta. As opções incluem exibir uma mensagem elegante &quot;Não posso ajudar com isso&quot;, sugerir perguntas alternativas, vincular a recursos de autoatendimento ou encaminhar automaticamente a consulta a um agente humano. Escolha o que funciona melhor para sua marca.

### Posso personalizar o design visual?

Sim. Personalizar todos os elementos visuais, incluindo:

* Cores e marcas
* Fontes e tipografia
* Estilos de botão
* Posicionamento do widget
* Layouts de cartão
* Formatação de resposta

Os SDKs fornecem componentes padrão e opções de personalização completas.

### Quanto tempo leva a configuração?

A duração da configuração pode depender do seu tipo de implementação. Uma implementação básica que inclui um catálogo de produtos existente, conteúdo de perguntas frequentes padrão e configurações padrão pode levar de 3 a 5 dias para ser configurada. Por outro lado, implementações avançadas com integrações personalizadas, personalização abrangente, fluxos de trabalho complexos e regras de conformidade personalizadas podem levar de 2 a 4 semanas para serem concluídas.

### Como funcionam a pré-visualização e o teste?

O Brand Concierge inclui ferramentas de teste integradas:

| Ferramenta de teste | Recursos |
|--------------|----------|
| **Modo de visualização** | Simular conversas com o cliente<br>Ajustar configurações em tempo real<br>Ver alterações instantaneamente<br>Compartilhar links de visualização com a sua equipe |
| **Modo de Exibição de Testador** | Classifique as respostas com miniaturas para cima/para baixo<br>Forneça feedback estruturado em 4 categorias<br>Adicione comentários detalhados<br>Rastreie feedback no painel |

Todos os testes acontecem antes da implantação para os clientes.

### Os clientes podem agendar reuniões com nossa equipe?

Sim. Os clientes podem agendar reuniões com sua equipe ou iniciar um chat ao vivo com um representante usando a habilidade **Transmissão para vendas** com as integrações da **Reserva de Reunião** e do **Chat ao Vivo**. Os representantes conectam seu calendário e definem sua disponibilidade no Adobe Marketo Qualifier. Você escolhe como os visitantes são encaminhados para eles, ativa a habilidade no Composer e define as intenções que o acionam. Após a configuração, os clientes podem solicitar uma reunião ou um chat ao vivo durante uma conversa sem sair do chat. Consulte [Chat e reserva de reunião em tempo real](sales-handoff/overview.md).

### Como são gerados os pares iniciais de perguntas e respostas da minha base de conhecimento?

No modo de geração automática, o Brand Concierge usa o conteúdo removido do seu próprio site para gerar um conjunto inicial de pares de perguntas e respostas. A partir daí, você revisa e edita as perguntas e respostas geradas com base em sua própria experiência antes que elas entrem em vigor.

### Minha base de conhecimento permanece atualizada à medida que meu site muda?

Sim. O conteúdo pode ser atualizado regularmente ou manualmente a qualquer momento, de modo que o conteúdo removido ou desatualizado — como links corrompidos, páginas removidas, alterações de preços ou produtos descontinuados — pode ser apagado da base de conhecimento.

### Quem gerencia a engenharia de prompts?

Os consultores da Adobe lidam com a engenharia de prompts em segundo plano:

1. Você responde às perguntas de configuração na página Habilidades.
1. Forneça conhecimento sobre o produto, regras de negócios e evite palavras-chave.
1. Envie suas entradas.
1. Os consultores da Adobe usam suas respostas para elaborar prompts otimizados.
1. As alterações são refletidas automaticamente no seu concierge.

Isso garante que seu concierge use padrões de prompt de IA de práticas recomendadas, mantendo os requisitos específicos da sua marca.

## Expressão e tom da marca

### Se eu definir &quot;lúdico e entusiasmado&quot; no Brand Expression, a IA vai exagerar?

Ele pode. Alguns clientes relataram que a IA tende a exagerar o entusiasmo quando definida como &quot;lúdico e entusiasmado&quot;, por exemplo, pontos de exclamação duplos ou superlativos fortes. Para públicos regulamentados ou médicos (por exemplo, farmacêutica, nutrição no início da vida), recomendamos diminuir o entusiasmo e a brincadeira enquanto mantemos o tom conversacional e casual. Use configurações moderadas e ajuste com base no feedback; para os setores regulamentados, eles tendem a ter uma &quot;conversa&quot; em vez de uma &quot;entusiasmo&quot;.

## Desempenho e análise

### Como medir o sucesso?

É possível medir o sucesso usando o painel do Brand Concierge. Use o painel para rastrear métricas como:

| Métrica | O que rastreia |
|--------|----------------|
| **Engajamento** | Volume de conversa, duração da sessão |
| **Satisfação** | Pontuações do sentimento, classificações de feedback |
| **Conversão** | Taxas de compra para os serviços assistidos vs. não assistidos |
| **Tópicos** | Perguntas e solicitações mais comuns |
| **Transferência** | Taxas de escalonamento e motivos |
| **Desempenho** | Precisão da resposta, tempo de resolução |

Também é possível integrar o com o Adobe Analytics para fazer uma análise mais profunda.

### Com que velocidade a Brand Concierge responde a um visitante?

O tempo de resposta típico é de aproximadamente 2 a 3 segundos.

### O que devo fazer se o sentimento cair?

Se você notar uma queda no sentimento, investigue as causas subjacentes revisando consultas com falha recentes, verificando lacunas de conteúdo, analisando feedback negativo, testando o tom apropriado e verificando quaisquer problemas técnicos. Depois que as causas raiz forem identificadas, resolva-as imediatamente e continue a monitorar melhorias.

## Integração e suporte técnico

### Por que o concierge funciona na visualização do Composer, mas não aparece no meu site?

Uma visualização funcional do Composer não substitui a configuração da superfície de implantação. Adicione e salve as regras de domínio e caminho desejadas para que elas incluam a página do site que você está testando. Verifique também o script instalado e a configuração de sequência de dados desejada. Uma resposta HTTP bem-sucedida sozinha não estabelece que o concierge foi selecionado para a página. Consulte [Configurar a superfície](deployment/deployment.md#configure-the-surface) e [Verificar a implantação](deployment/deployment.md#verify-the-deployment).

### Como devo avaliar o carregamento de scripts e seu impacto no meu site?

Meça páginas representativas com e sem o Brand Concierge Web SDK e o Web Client, incluindo visitas iniciais e repetidas. Compare os bytes de script transferidos, a capacidade de resposta da página e o tempo decorrido entre a abertura da concierge e o estado de pronto. Se estiver avaliando o carregamento durante um período de inatividade ou na primeira interação, compare a capacidade de resposta da página com a espera adicional quando o visitante abrir o concierge. Preserve o script documentado, a configuração e a ordem de inicialização; não presuma um tamanho de pacote fixo, latência ou configuração de atraso. Consulte [Instalação do Web SDK e do Web Client](developer-customization-guide.md#installation).

### A integração nativa do Commerce requer uma exportação de catálogo?

Não. O caminho de descoberta nativo do Adobe Commerce usa o Serviço de catálogo e o Live Search por meio do Commerce MCP. Quando uma habilidade chama a integração, ela pesquisa informações por meio dos serviços conectados da Commerce em vez de usar um fluxo de trabalho de exportação/importação de catálogo. Configure a conexão relevante do Commerce e anexe-a às habilidades que precisam de acesso ao catálogo. As informações retornadas refletem os dados disponíveis por meio desses serviços, incluindo a indexação e o processamento de atualizações; uma pesquisa em tempo real não garante que uma alteração de upstream já esteja disponível. Consulte [Configurar integrações](concierge-management/concierge-management.md#configure-integrations).

### O Brand Concierge pode realizar transações específicas de negócios?

As ações específicas das empresas dependem das integrações e dos recursos de back-end disponíveis para a concierge. Se o serviço necessário não estiver disponível por meio de uma integração existente, será necessária assistência de engenharia para conectá-lo por meio de uma API, MCP ou integração de agente, como A2A. Configure a habilidade relevante para usar essa integração. Adicionar uma instrução de cancelamento ou reembolso por si só não cria o recurso de backend ou estabelece suporte nativo para essa transação. Consulte [Recursos e limites](skills-and-integrations.md#capabilities-and-limits-the-self-serve-boundary).

### O Brand Concierge pode funcionar como um sistema de geração aumentada de recuperação (RAG) em meu conteúdo e meus dados?

Sim. O Brand Concierge cria uma camada RAG a partir do conhecimento que assimila. Quando uma fonte de conhecimento é criada a partir de URLs ou de um mapa de site, o Brand Concierge recupera o conteúdo e cria um banco de dados vetorial a partir dele nos bastidores.

### Preciso de outros produtos da Adobe?

Não, mas elas melhoram o desempenho:

| Opção de integração | Recursos |
|-------------------|--------------|
| **Independente** | Funciona com seu catálogo de produtos e conteúdo |
| **Com Adobe Experience Platform** | Perfis de clientes unificados<br>Personalização avançada<br>Consistência entre canais |
| **Com Adobe Commerce** | Estoque em tempo real<br>Histórico de pedidos<br>Integração com o carrinho |
| **Com Adobe Experience Manager** | Gerenciamento de conteúdo<br>Atualizações dinâmicas<br>Suporte a vários sites |

### Como funciona a integração do Adobe Commerce, e ela é compatível com o Commerce as PaaS?

O Brand Concierge se conecta ao Adobe Commerce por meio do Adobe Commerce MCP (Model Context Protocol). Isso inclui suporte nativo para clientes que executam o Commerce as PaaS, cobrindo uma variedade de casos de uso básicos de autoatendimento; variações mais complexas ou personalizadas podem precisar de trabalho adicional de back-end.

### O Brand Concierge oferece suporte a compras além da navegação no catálogo e de recomendações?

A Brand Concierge oferece suporte à descoberta de produtos e à adição de produtos a um carrinho por meio da integração nativa do Adobe Commerce MCP (Model Context Protocol). As habilidades relevantes e a integração do MCP do Commerce devem ser configuradas para a implantação. O check-out é uma melhoria planejada para o futuro.

### E se meu site não estiver no Adobe?

O Brand Concierge funciona com qualquer plataforma. O JavaScript SDK é integrado a qualquer site, e os SDKs móveis funcionam com qualquer back-end de aplicativo.

### Como funciona a transferência do agente?

Quando a entrega do agente é acionada, a Brand Concierge transfere o histórico completo da conversa, o perfil e a ID do cliente, a intenção identificada, os detalhes dos produtos discutidos e todas as tentativas de resolução para o agente. Isso garante que os agentes tenham um contexto completo e possam continuar a conversa perfeitamente, sem exigir que os clientes repitam as informações.

### Posso oferecer suporte a vários idiomas?

O Brand Concierge oferece suporte a 10 idiomas de resposta de texto: inglês, espanhol, francês, alemão, italiano, português brasileiro, chinês simplificado, chinês tradicional, japonês e coreano. Select o idioma de resposta ao criar o concierge. Esta lista descreve respostas de texto, não suporte a linguagem de voz. Consulte [Recursos multilíngues](../getting-started/multilingual-capabilities.md).

### É possível rastrear eventos personalizados do Brand Concierge em minha própria análise?

Sim. O concierge expõe as funções de retorno de chamada do lado do cliente que são acionadas quando um visitante interage com ele, de modo que depende de você quais eventos escolher acionar ou rastrear.
