Plano de Gerência de Software  Sistema de Música \- Melofy

Version: Final  
10 de Dezembro de 2025  
Plano de Gerência.pdf

# **Histórico de Revisões** 

| Versão  | Autor  | Descrição  |   |   |   | Data |
| ----- | ----- | :---- | :---- | :---- | :---- | :---- |
| Draft  | Ariane, Camille, Maria Rita e Nathaly | Versão inicial gerência  | do | plano | de | 18/09/25 |
| Final | Nathaly Lopes | Versão final do plano |  |  |  | 09/12/25 |

 

 

# **1\.**  **Introdução** 

 

Este documento especifica o sistema Melofy, fornecendo aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação do sistema.

## **1.1.**  **Resumo do projeto** 

Este sistema é uma plataforma digital criada para conectar alunos que desejam aprender música a professores que têm conhecimento e paixão por ensinar. De forma simples, acessível e organizada, a plataforma permite que qualquer pessoa interessada em aprender um instrumento, técnica vocal ou teoria musical encontre o professor ideal para seu perfil e objetivos.

A utilização da plataforma é totalmente gratuita. No entanto, as aulas são pagas diretamente ao professor, com valores definidos por ele,  podendo ser contratadas por aulas avulsas ou por pacotes personalizados. A cada transação, uma pequena porcentagem é repassada à plataforma, de forma a sustentar sua manutenção e evolução. Abaixo, estão listada algumas funcionalidades:

 

●     Agendamento de aulas conforme a disponibilidade de aluno e professor;

● 	Chat integrado, facilitando a comunicação entre as partes antes e após as aulas;

● 	Sistema de avaliações mútuas, promovendo confiança, qualidade e transparência;

● 	Perfil do professor com informações, valores, especialidades e um link fixo para videoconferências (Google Meet, Zoom, etc.);

● 	Possibilidade de solicitar aulas presenciais, com taxa de deslocamento, quando houver acordo entre professor e aluno.

Um dos grandes diferenciais é que qualquer pessoa com conhecimento musical pode se cadastrar como professor, mesmo aquelas que, até então, encaravam a música apenas como hobby. Isso transforma a plataforma também em uma oportunidade de renda extra e valorização de talentos.

## **1.2.**  **Entrega de tarefas**

 

| Data | Marco | Tarefas desenvolvidas | Gerente |
| :---- | :---- | :---- | :---- |
| 26/09/2025 | A | Definição do processo de desenvolvimento (Plano de Gerência);  Documento de Requisitos; Diagrama de caso de uso e descrição dos mesmos; Diagrama de banco de dados; Prototipagem      	de   	Baixa Fidelidade; Estrutura inicial do FastAPI. | Maria Rita     |
| 29/09/2025 | B | Revisão     	de   	todos os documentos;  Conexão com o banco de dados MySQL; Backend: autenticação  Frontend: integração do React na arquitetura do projeto. | Nathaly Lopes  |
| 13/10/2025  | C | Backend: modelos e endpoints de perfil de professor (criação e agendamento de aulas, preços, modalidades, link de videoconferência); Backend: filtros de busca (instrumento, modalidade, localização) Integração com API de geolocalização (MapTiler) Proposta de interface de alta fidelidade; Frontend: página inicial, de cadastro e login Higienização e modularização  | Ariane Valeria |
| 27/10/2025 | D | Backend: Implementação da requisição e manipulação de dados para o cálculo de distância via API (MapTiler). Frontend: Desenvolvimento das interfaces da página de Instrumentos e da estrutura principal da Homepage (listagem de professores); Configuração e estilização do Mapa (MapLibre GL) e exibição do cálculo de distância. Higienização e modularização | Camille |

| 24/11/2025  | E |  Backend: Implementação de endpoints e schemas específicos para avaliações; Correções nos processos de autenticação com distinção por tipo de usuário; Ajuste da lógica de destinatário no chat; Criação de rotas específicas para edição de perfil; Padronização do banco de dados e inserção de novos registros estruturados. Frontend: Implementação do sistema de avaliações; Exibição do histórico real de conversas e redirecionamento para o chat privado; Exibição correta de informações nos perfis (imagem, dados e vínculo); Criação dos modais de edição de dados e cadastro de instrumentos; Implementação do menu lateral e padronização de estilos; Criação da página de erro específica; Ajustes de responsividade e aderência visual ao layout planejado.  Logging Testes e depuração Higienização e modularização | Ariane Valéria |
| :---- | :---- | :---- | :---- |
| 08/12/2025  | F | Backend: Criação das tabelas e schemas específicos para configuração de professores; Implementação de endpoint para pacotes de aulas; Salvamento de valor por hora, modalidade e link do Google Meet; Agendamento de aula; Atualização do banco com campo ativo para controle de disponibilidade; Ajustes no uso de UUID no fluxo de chat. Frontend: Desenvolvimento da lógica do Dashboard do professor; Exibição dos pacotes reais cadastrados; Implementação da edição de pacotes; Ajuste visual para feedback correto de “Modalidade”; Exibição do valor corrente por hora; Ajustes no toggle de modalidade; Ajustes estruturais no card de opções de aula; Estilizações adicionais no agendamento (largura dos botões, identificação dos dias da semana). Higienização e modularização Testes na interface Testes de usabilidade (frontend) e performance (backend) Avaliação  	de   	qualidade do código Roteiro de apresentação do projeto Ajustes finais | Camille |
| 10/12/2025  | Banca  | Apresentação | \- |

 


## **1.3.**  **Documentos** 

Os documentos desenvolvidos estarão disponíveis na Wiki do repositório no Github.

# **2\.**  **Organização do Projeto**

 

## **2.1.**  **Processo** 

O processo utilizado para o desenvolvimento do projeto será o SCRUM que é  uma metodologia de desenvolvimento ágil. A equipe é composta por 4 (quatro) pessoas,  são elas: Ariane Valéria, Camile Eloá, Nathaly Lopes e Maria Rita.  O projeto foi dividido em ciclos quinzenais chamados de marcos (*milestones* ou *sprints*)  onde cada integrante da equipe será gerente (*scrum master*) de 1 (um) marco.  

No início de cada marco, foi realizada uma reunião na qual a equipe selecionou as atividades passíveis de serem desenvolvidas durante o período que se iniciava. Ao finalizar uma tarefa ou ao identificar algum impedimento para sua conclusão, o membro responsável fez um breve relatório e informou os demais integrantes por meio da ferramenta de gerenciamento Trello.

## **2.2.**  **Histórico de tarefas**

| Data | Tarefa | Poderá haver mudanças? | Entregue ao cliente? | Autor |
| :---- | :---- | :---- | :---- | :---- |
| 11/05/25 | \[Documentação\] Diagrama UML de casos de uso | Sim | Sim | Maria Rita e Nathaly |
| 08/08/25 | \[Documentação\] Planejamento inicial de identidade visual | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 09/08/25 | \[Prototipagem\] Protótipo de Baixa Fidelidade | Sim | Sim | Camille e Nathaly |
| 12/08/25 | \[Documentação\] Documento de Requisitos | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 11/09/25 | \[Documentação\] Valores | Não | Sim | Camille |
| 11/09/25 | \[Documentação\] Criação de Pitch | Não | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 12/09/25 | \[Backend\] Modelagem do banco de dados | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 16/09/25 | \[Documentação\] Plano inicial de gerência (Draft) | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 17/09/25 | \[Backend\] Rotas iniciais do FastAPI | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 17/09/25 | \[Backend\] Definição inicial dos esquemas dos de dados com SQLModel | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 17/09/25 | \[Backend\] Query de criação de banco de dados no MySQL | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 29/09/25 | \[Frontend\] Integração do React na arquitetura do projeto | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 24/10/25 | \[Backend\] Autenticação Login Auth | Não | Sim | Camille e Maria Rita |
| 30/10/25 | \[Frontend\] Página Inicial | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 30/10/25 | \[Frontend\] Página  de cadastro | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 30/10/25 | \[Frontend\] Página de Login | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 18/11/25 | \[Database\] Conexão com o banco de dados MySQL | Sim | Sim | Camille |
| 18/11/25 | \[Backend\] Cadastrar Usuário funcional | Sim | Sim | Camille |
| 19/11/25 | \[Backend\] Login funcional | Sim | Sim | Camille |
| 20/11/25 | \[Backend\] Refatorar rota/classes/funções do backend relacionadas a config e autenticação | Sim | Sim | Camille |
| 20/11/25 | \[Documentação\] \[Frontend\] \[Backend\] Readme sobre como rodar os ambientes | Sim | Sim | Camille |
| 22/11/25 | \[Fronted \+ Backend\] Consertar mapa de localização | Sim | Sim | Camille |
| 22/11/25 | \[Backend\] Implementar cálculo de distância em Localização | Sim | Sim | Camille |
| 23/11/25 | \[Frontend\] Página de cadastro | Sim | Sim | Ariane e Nathaly |
| 23/11/25 | \[Frontend\] Página de Login | Sim | Sim | Ariane e Nathaly |
| 23/11/25 | \[Frontend\] Página de Inicial | Sim | Sim | Ariane e Nathaly |
| 23/11/25 | \[Frontend\] Página Home | Sim | Sim | Ariane, Camille e Nathaly |
| 30/11/25 | \[Backend\] Privação de rotas | Sim | Sim | Maria Rita |
| 01/12/25 | \[Backend\] Realização de logout | Sim | Sim | Maria Rita |
| 01/12/25 | \[Backend\] Diferenciação de usuários | Sim | Sim | Maria Rita |
| 01/12/25 | \[Backend\] Página de feedback | Sim | Sim | Camille e Maria Rita |
| 02/12/25 | \[Frontend\] Pop-up de notificações | Sim | Sim | Ariane |
| 02/12/25 | \[Frontend\] Página de feedback | Sim | Sim | Ariane e Nathaly |
| 02/12/25 | \[Geral\] \[Frontend\] Organização da pasta de assets | Sim | Sim | Nathaly |
| 03/12/25 | \[Backend\] Professor selecionar instrumento | Sim | Sim | Maria Rita |
| 03/12/25 | \[Frontend\] Modal Página de Cadastro | Sim | Sim | Nathaly |
| 05/12/25 | \[Backend\] Página de feedback | Sim | Sim | Maria Rita |
| 05/12/25 | \[Fix\] Usuário não deveria acessar /cadastro, apenas se tiver o "role" (Professor ou Aluno) escolhido | Sim | Sim | Nathaly |
| 06/12/25 | \[Frontend\] Cadastro de pacote de aula | Sim | Sim | Nathaly |
| 06/12/25 | \[Frontend\] Correção de gaps da Página home | Sim | Sim | Maria Rita |
| 06/12/25 | \[Frontend\] Modal de Agendar Aula | Sim | Sim | Nathaly |
| 06/12/25 | \[Refactor\] Refatorar Profile.jsx | Sim | Sim | Camille e Nathaly |
| 06/12/25 | \[Frontend\] Página not found | Sim | Sim | Ariane e Nathaly |
| 06/12/25 | \[Frontend\] Página de localização | Sim | Sim | Ariane |
| 06/12/25 | \[Backend\] Profile individual (perfil) \+ Editar Perfil (bio, telefone, desc) | Sim | Sim | Camille |
| 06/12/25 | \[Frontend\] Seção de Avaliações | Sim | Sim | Nathaly |
| 07/12/25 | \[Frontend\] Adição de botão de chat em todas as telas | Sim | Sim | Ariane |
| 07/12/25 | \[Frontend\] Adição de footer nas telas | Sim | Sim | Ariane e Nathaly |
| 07/12/25 | \[Frontend\] Barra de navegação | Sim | Sim | Ariane, Camille, Maria Rita e Nathaly |
| 07/12/25 | \[Frontend\] Chat privado | Sim | Sim | Ariane |
| 07/12/25 | \[Frontend\] Exibição de pop-up para Página de Localização | Sim | Sim | Ariane |
| 07/12/25 | \[Frontend\] Botões de cadastrar/logar com redes sociais | Sim | Sim | Ariane |
| 07/12/25 | \[Backend\] Página de Instrumentos | Sim | Sim | Camille e Maria Rita |
| 07/12/25 | \[Backend\] Avaliações | Sim | Sim | Camille |
| 07/12/25 | \[Frontend\] Padronização do site | Sim | Sim | Ariane e Nathaly |
| 07/12/25 | \[Frontend\] \[Backend\] Badge mostrando média de avaliações no perfil | Sim | Sim | Camille |
| 07/12/25 | \[Backend\] Página Home | Sim | Sim | Camille e Maria Rita |
| 07/12/25 | \[Frontend\] Página de Usuário | Sim | Sim | Ariane e Nathaly |
| 08/12/25 | \[Backend\] Chat privado | Sim | Sim | Camille |
| 08/12/25 | \[Backend\] Cadastrar Pacotes de Aulas | Sim | Sim | Camille |

 

 

**2.3. Estrutura Organizacional**

|   | Marco “A” |  |
| :---- | :---- | :---- |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Desenvolvedor  | Documentação e modelagem inicial |
| Camille Eloá | Desenvolvedor  | Documentação e modelagem inicial |
| Maria Rita | Gerente | Documentação e modelagem inicial |
| Nathaly Lopes | Desenvolvedor |   Documentação e modelagem inicialI |
|   | **Marco “B”** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Desenvolvedor  | Banco de dados e Backend |
| Camille Eloá | Desenvolvedor  | Banco de dados, Backend e Prototipagem |
| Maria Rita | Desenvolvedor  |   Prototipagem e Frontend |
| Nathaly Lopes | Gerente | Prototipagem e Frontend |
|   | **Marco “C”** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Gerente  | Frontend |
| Camille Eloá | Desenvolvedor | Backend |
| Maria Rita | Desenvolvedor | Backend |
| Nathaly Lopes | Desenvolvedor  | Frontend |
|   | **Marco “D”** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Desenvolvedor | Frontend |
| Camille Eloá | Gerente | Backend |
| Maria Rita | Desenvolvedor  | Backend |
| Nathaly Lopes | Desenvolvedor  | Frontend |
|   | **Marco “E”** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Gerente  | Frontend |
| Camille Eloá | Desenvolvedor | Backend |
| Maria Rita | Desenvolvedor  | Backend |
| Nathaly Lopes | Desenvolvedor  | Frontend |
|   | **Marco “F”** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Desenvolvedor | Frontend |
| Camille Eloá | Gerente | Backend |
| Maria Rita | Desenvolvedor | Frontend |
| Nathaly Lopes | Desenvolvedor | Frontend |
|   | **Apresentação Banca** |  |
| **Integrante**  | **Função**  | **Responsabilidades** |
| Ariane Valéria | Apresentador | Apresentação para a banca |
| Camille Eloá | Apresentador | Apresentação e gravação de mídia para a banca |
| Maria Rita | Desenvolvedor  | Testes e correção de possíveis erros |
| Nathaly Lopes | Desenvolvedor | Testes e correção de possíveis erros |

 

 

# **3\.**  **Processo Gerencial**  

 

## **3.1.**  **Objetivos e prioridades**

A plataforma é um ambiente digital intuitivo e acessível que conecta alunos interessados em aprender música (teoria, técnica vocal ou instrumentos) a professores qualificados. Nosso objetivo é que o aluno encontre facilmente um profissional alinhado ao seu perfil e objetivos. As principais funcionalidades incluem: organização de horários e agendamento, canal de comunicação integrado, sistema de avaliação mútua para garantir transparência, e perfis de professores detalhados com especialidades, preços e link fixo para videochamadas. Também oferecemos flexibilidade para aulas presenciais, e um grande diferencial é a abertura para que qualquer pessoa com conhecimento musical possa atuar como professor, valorizando habilidades informais e gerando oportunidades de renda.

O acesso à plataforma é gratuito para os usuários. No entanto, o custo das aulas é definido e cobrado diretamente pelo professor (que oferece aulas individuais ou pacotes). Para assegurar o funcionamento e melhorias contínuas do sistema, um percentual simbólico de cada pagamento efetuado é destinado à plataforma.

 

# **4\.**  **Processo Técnico** 

## **4.1.**  **Métodos, Ferramentas e Técnicas** 

O projeto foi desenvolvido com Python no backend em conjunto com FastAPI; React e JavaScript no frontend; API de geolocalização do MapTiler; MySQL como banco de dados; Lucidchart para  criação de diagramas UML; Google Docs para documentação e ferramenta de acompanhamento de tarefas Trello.

## **4.2.**  **Artefatos** 

Os artefatos gerados no desenvolvimento do projeto são:

● 	Plano de gerência de software

● 	Diagrama de banco de dados 

● 	Documento de Requisitos

● 	Diagrama de caso de uso 

● 	Cenários de casos de uso 

● 	Interfaces 

● 	Códigos-fonte 

