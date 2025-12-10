# **Documento de Requisitos**  {#documento-de-requisitos}

**Melofy**

Versão 3.0 \- Caicó, Dezembro de 2025

## **Ficha Técnica** {#ficha-técnica}

---

**Equipe Responsável pela Elaboração**

	Ariane Valéria da Costa Santos  
	Camille Eloá Maia Dantas  
	Maria Rita Lucena Santos  
	Nathaly Lopes de Almeida  
---

**Público Alvo**

Este manual destina-se à docente Maíra Andrade, responsável pela disciplina de Projeto de Desenvolvimento de Sistemas para Internet, bem como aos demais avaliadores e integrantes da equipe de desenvolvimento que necessitem compreender os requisitos do sistema proposto.

---

 Versão 3.0 \- Caicó, Dezembro de 2025  
---

## **Sumário** {#sumário}

[**Documento de Requisitos	1**](#documento-de-requisitos)

[**Ficha Técnica	2**](#ficha-técnica)

[**Sumário	3**](#sumário)

[**Introdução	6**](#introdução)

[Visão geral deste documento	6](#visão-geral-deste-documento)

[Convenções, termos e abreviações	6](#convenções,-termos-e-abreviações)

[Identificação dos Requisitos	6](#identificação-dos-requisitos)

[Prioridades dos Requisitos	7](#prioridades-dos-requisitos)

[**Descrição geral do sistema	8**](#descrição-geral-do-sistema)

[Abrangência e sistemas relacionados	8](#abrangência-e-sistemas-relacionados)

[Escopo negativo	9](#escopo-negativo)

[Sistemas relacionados e integrações	9](#sistemas-relacionados-e-integrações)

[Descrição dos usuários	9](#descrição-dos-usuários)

[Professor	10](#professor)

[Aluno	10](#aluno)

[**Requisitos funcionais (casos de uso)	12**](#requisitos-funcionais-\(casos-de-uso\))

[1\. Autenticação	12](#1.-autenticação)

[\[RF001\] Cadastrar usuário no sistema	12](#[rf001]-cadastrar-usuário-no-sistema)

[\[RF002\] Enviar e-mail de confirmação	12](#heading=h.afok8sbkvpze)

[\[RF003\] Logar no sistema	13](#[rf003]-logar-no-sistema)

[\[RF004\] Deslogar no sistema	13](#[rf004]-deslogar-no-sistema)

[\[RF005\] Autenticar por redes sociais	14](#[rf005]-autenticar-por-redes-sociais)

[2\. Gerenciamento de Conta	14](#heading=h.jfya928x0tea)

[\[RF001\] Editar perfil	14](#[rf001]-editar-perfil)

[\[RF002\] Desativar conta do sistema	15](#heading=h.ls93xh302go9)

[\[RF003\] Excluir conta do sistema	15](#heading=h.ccjd9ffdtma7)

[\[RF004\] Entrar em modo férias	16](#heading=h.51cvhn99lddf)

[\[RF005\] Ativar aula presencial	16](#[rf005]-ativar-aula-presencial)

[\[RF006\] Definir raio de aula presencial	17](#[rf006]-definir-raio-de-aula-presencial)

[3\. Filtragem	17](#3.-filtragem)

[\[RF001\] Filtrar por categoria de instrumento musical	17](#[rf001]-filtrar-por-categoria-de-instrumento-musical)

[\[RF002\] Listar professores cadastrados	18](#[rf002]-listar-professores-cadastrados)

[\[RF003\] Ocultar professores em modo férias	18](#heading=h.u5xaxx7u3o5v)

[\[RF004\] Filtrar por aulas presenciais	18](#4.-agendamento-de-aulas)

[4\. Agendamento de Aulas	19](#heading=h.b4selr7t8k4d)

[\[RF001\] Listar horários de aulas disponíveis	19](#[rf001]-listar-horários-de-aulas-disponíveis)

[\[RF002\] Solicitar agendamento de aula	19](#[rf002]-solicitar-agendamento-de-aula)

[\[RF003\] Solicitar mudança no horário e data de aula	20](#heading=h.75jfkteqi2tq)

[\[RF004\] Aprovar ou recusar solicitações de aula	20](#[rf004]-aprovar-ou-recusar-solicitações-de-aula)

[\[RF004\] Aprovar ou recusar solicitações de aula	21](#[rf004]-solicitar-cancelamento-de-aula)

[5\. Videoconferência	22](#5.-videoconferência)

[\[RF001\] Direcionar para plataformas de videoconferência	22](#[rf001]-direcionar-para-plataformas-de-videoconferência)

[\[RF002\] Editar link de direcionamento para videoconferência	22](#[rf002]-editar-link-de-direcionamento-para-videoconferência)

[6\. Pagamento	23](#6.-pagamento)

[\[RF001\] Realizar pagamento com múltiplos métodos através de API	23](#heading=h.8f2ju1bs83e)

[\[RF002\] Definir valor de hora/aula	23](#[rf002]-definir-valor-de-hora/aula)

[\[RF003\] Editar valor de hora/aula	24](#[rf003]-editar-valor-de-hora/aula)

[\[RF004\] Apagar valor de aula individual	24](#[rf004]-apagar-valor-de-aula-individual)

[\[RF005\] Adicionar pacote de aula	25](#[rf005]-adicionar-pacote-de-aula)

[\[RF006\] Remover pacote de aula	25](#[rf006]-remover-pacote-de-aula)

[\[RF007\] Definir taxa de deslocamento	26](#[rf007]-definir-taxa-de-deslocamento)

[7\. Avaliações e comentários	26](#7.-avaliações-e-comentários)

[\[RF001\] Avaliar professor	26](#[rf001]-avaliar-professor)

[\[RF002\] Avaliar aluno	27](#[rf002]-avaliar-aluno)

[\[RF003\] Exibir avaliações de usuário	28](#[rf003]-exibir-avaliações-de-usuário)

[8\. Geolocalização	28](#8.-geolocalização)

[\[RF001\] Exibir pop-up de “Permissão para acessar localização”	28](#[rf001]-exibir-pop-up-de-“permissão-para-acessar-localização”)

[\[RF002\] Definir pinos de localização	29](#[rf002]-definir-pinos-de-localização)

[\[RF003\] Calcular distância	29](#[rf003]-calcular-distância)

[10\. Notificação	30](#10.-notificação)

[\[RF001\] Enviar notificação de mensagem	30](#[rf001]-enviar-notificação-de-mensagem)

[\[RF002\] Notificar usuário sobre alterações de aulas	30](#[rf002]-notificar-usuário-sobre-alterações-de-aulas)

[11\. Suporte e comunicação	31](#11.-suporte-e-comunicação)

[\[RF001\] Enviar mensagem	31](#[rf001]-enviar-mensagem)

[\[RF002\] Apagar mensagem individual	31](#heading=h.tmyardxm5cec)

[\[RF003\] Apagar histórico de mensagens (local)	32](#heading=h.8j93vj6ydchg)

[\[RF004\] Criar grupo de chat com múltiplos usuários	32](#[[rf006]-enviar-feedback)

[\[RF005\] Sair de grupo de chat	32](#heading=h.dk7qjwut3mvj)

[\[RF006\] Enviar denúncia para canal de suporte para problemas técnicos	33](#heading=h.nc29wmowano)

[**Requisitos Não Funcionais	34**](#requisitos-não-funcionais)

[1\. Desempenho	34](#1.-desempenho)

[\[NF001\] O sistema deve carregar a página em até 3 segundos	34](#[nf001]-o-sistema-deve-carregar-a-página-em-até-3-segundos)

[\[NF002\] O tempo de resposta das buscas deve ser inferior a 2 segundos.	34](#[nf002]-o-tempo-de-resposta-das-buscas-deve-ser-inferior-a-2-segundos.)

[2\. Escalabilidade	34](#2.-escalabilidade)

[\[NF001\] O sistema deve suportar múltiplos acessos simultâneos sem perda de desempenho.	34](#[nf001]-o-sistema-deve-suportar-múltiplos-acessos-simultâneos-sem-perda-de-desempenho.)

[\[NF002\] A arquitetura deve permitir fácil expansão para novas funcionalidades.	34](#[nf002]-a-arquitetura-deve-permitir-fácil-expansão-para-novas-funcionalidades.)

[3\. Segurança	35](#3.-segurança)

[\[NF001\] O sistema deve criptografar dados sensíveis (senhas, informações de pagamento).	35](#[nf001]-o-sistema-deve-criptografar-dados-sensíveis-\(senhas,-informações-de-pagamento\).)

[\[NF002\] A arquitetura deve permitir fácil expansão para novas funcionalidades.	35](#[nf002]-a-arquitetura-deve-permitir-fácil-expansão-para-novas-funcionalidades.-1)

[4\. Usabilidade e Acessibilidade	35](#4.-usabilidade-e-acessibilidade)

[\[NF001\] O sistema deve possuir interface responsiva para dispositivos móveis e desktops.	35](#[nf001]-o-sistema-deve-possuir-interface-responsiva-para-dispositivos-móveis-e-desktops.)

[\[NF002\] O sistema deve implementar recursos de acessibilidade (leitores de tela, contraste, navegação por teclado).	35](#heading=h.fdjhogdmdm9y)

[\[NF003\] O sistema deve fornecer feedback visual claro para ações do usuário (confirmações, erros)	36](#[nf003]-o-sistema-deve-fornecer-feedback-visual-claro-para-ações-do-usuário-\(confirmações,-erros\))

[6\. Manutenibilidade	36](#6.-manutenibilidade)

[\[NF001\] O código-fonte deve ser documentado e modular.	36](#[nf001]-o-código-fonte-deve-ser-documentado-e-modular.)

[\[NF002\] O sistema deve registrar logs detalhados para monitoramento e diagnóstico.	36](#heading=h.88sp12yl8dbf)

[\[NF003\] O sistema deve possuir testes automatizados para garantir qualidade.	36](#heading=h.l8v730l0kwz6)

[8\. Privacidade	36](#8.-privacidade)

[\[NF001\] O sistema deve permitir que usuários gerenciem suas informações pessoais e preferências de privacidade	36](#[nf001]-o-sistema-deve-permitir-que-usuários-gerenciem-suas-informações-pessoais-e-preferências-de-privacidade)

[\[NF002\] O sistema deve solicitar consentimento explícito para coleta e uso de dados pessoais.	37](#[nf002]-o-sistema-deve-solicitar-consentimento-explícito-para-coleta-e-uso-de-dados-pessoais.)

## 

## **Introdução**  {#introdução}

### **Visão geral deste documento** {#visão-geral-deste-documento}

Esta introdução fornece as informações necessárias para fazer um bom uso deste documento,explicitando seus objetivos e as convenções que foram adotadas no texto, além de conter uma lista de referências para outros documentos relacionados. As demais seções apresentam a especificação do sistema Melofy e estão organizadas como descrito abaixo:

* **Capítulo 1** – Descrição geral do sistema: apresenta uma visão geral do sistema,  
* caracterizando qual é o seu escopo e descrevendo seus usuários.  
* **Capítulo 2** – Requisitos funcionais (casos de uso): especifica todos os requisitos  
* funcionais do sistema, descrevendo os fluxos de eventos, prioridades, atores, entradas e saídas de cada caso de uso a ser implementado  
* **Capítulo 3** – Requisitos não funcionais: especifica todos os requisitos não funcionais do sistema, divididos em requisitos de desempenho, escalabilidade, segurança, usabilidade e acessibilidade, manutenção e privacidade. 


### **Convenções, termos e abreviações** {#convenções,-termos-e-abreviações}

A correta interpretação deste documento exige o conhecimento de algumas convenções e termos específicos, que são descritos a seguir.

#### **Identificação dos Requisitos** {#identificação-dos-requisitos}

Por convenção, a referência a requisitos é feita através do nome da subseção onde eles estão descritos, seguido do identificador do requisito, de acordo com o esquema abaixo:

\[nome da subseção.identificador do requisito\]

Por exemplo, o requisito \[Autenticação.RF016\] está descrito em uma subseção chamada “Autenticação”, em um bloco identificado pelo número \[RF016\]. Já o requisito não funcional \[Confiabilidade.NF008\] está descrito na seção de requisitos não funcionais de Confiabilidade, em um bloco identificado por \[NF008\].

#### **Prioridades dos Requisitos** {#prioridades-dos-requisitos}

Para estabelecer a prioridade dos requisitos foram adotadas as denominações “essencial”, “importante” e “desejável”.

* **Essencial** é o requisito sem o qual o sistema não entra em funcionamento. Requisitos essenciais são requisitos imprescindíveis, que têm que ser implementados impreterivelmente.  
* **Importante** é o requisito sem o qual o sistema entra em funcionamento, mas de forma não satisfatória. Requisitos importantes devem ser implementados, mas, se não forem, o sistema poderá ser implantado e usado mesmo assim.  
* **Desejável** é o requisito que não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele. Requisitos desejáveis são requisitos que podem ser deixados para versões posteriores do sistema, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

### 

## 

## **Descrição geral do sistema**  {#descrição-geral-do-sistema}

Este sistema é uma plataforma digital criada para conectar alunos que desejam aprender música a professores que têm conhecimento e paixão por ensinar. De forma simples, acessível e organizada, a plataforma permite que qualquer pessoa interessada em aprender um instrumento, técnica vocal ou teoria musical encontre o professor ideal para seu perfil e objetivos.  
A utilização da plataforma é totalmente gratuita. No entanto, as aulas são pagas diretamente ao professor, com valores definidos por ele — podendo ser contratadas por aulas avulsas ou por pacotes personalizados. A cada transação, uma pequena porcentagem é repassada à plataforma, de forma a sustentar sua manutenção e evolução. Abaixo, estão listada algumas funcionalidades:

* Agendamento de aulas conforme a disponibilidade de aluno e professor;  
* Chat integrado, facilitando a comunicação entre as partes antes e após as aulas;  
* Sistema de avaliações mútuas, promovendo confiança, qualidade e transparência;  
* Perfil do professor com informações, valores, especialidades e um link fixo para videoconferências (Google Meet, Zoom, etc.);  
* Possibilidade de solicitar aulas presenciais, com taxa de deslocamento, quando houver acordo entre professor e aluno.

Um dos grandes diferenciais é que qualquer pessoa com conhecimento musical pode se cadastrar como professor — mesmo aquelas que, até então, encaravam a música apenas como hobby. Isso transforma a plataforma também em uma oportunidade de renda extra e valorização de talentos.

### **Abrangência e sistemas relacionados** {#abrangência-e-sistemas-relacionados}

O presente sistema é uma plataforma digital que conecta alunos interessados em aprender música a professores dispostos a ensinar, seja no formato presencial ou online. Ele oferece um ambiente centralizado para busca, filtragem, agendamento e gerenciamento de aulas, permitindo também a comunicação entre usuários e o processamento de pagamentos de forma prática e segura.

As principais funcionalidades contempladas incluem:

* Cadastro e autenticação de usuários (alunos e professores), com opção de login via redes sociais.  
* Perfis de professores com informações de especialidades, valores, modalidades de aula e link fixo para videoconferência.  
* Busca e filtragem de professores por instrumento, modalidade (online/presencial), localização e avaliações.  
* Agendamento e gerenciamento de aulas, incluindo aprovações, cancelamentos e notificações.  
* Comunicação interna via chat integrado e sistema de notificações.  
* Pagamento de aulas individuais e pacotes através de API externa.  
* Avaliação mútua entre alunos e professores.  
* Funcionalidades de geolocalização para aulas presenciais.

#### **Escopo negativo** {#escopo-negativo}

Não estão contempladas nesta versão do sistema:

* Hospedagem ou execução de videoconferências internas (o acesso será feito por links externos como Google Meet ou Zoom).  
* Suporte a múltiplas moedas (apenas uma moeda definida para todo o sistema).  
* Gerenciamento de materiais didáticos na plataforma (arquivos, PDFs, vídeos), ficando sob responsabilidade do professor.  
* Integração com redes sociais para divulgação de anúncios (somente para autenticação).  
* Suporte offline (uso requer conexão à internet).  
* Tradução para múltiplos idiomas.

#### **Sistemas relacionados e integrações** {#sistemas-relacionados-e-integrações}

O sistema será auto-contido na gestão de usuários, aulas, pagamentos (após processamento pela API) e comunicação, mas contará com integrações externas para algumas funcionalidades:

* **Serviço de e-mail**: envio de confirmações de cadastro, notificações e comunicações automáticas (ex.: SendGrid, Amazon SES).  
* **Autenticação social**: APIs do Google e Facebook para login rápido.  
* **Plataformas de videoconferência**: Google Meet, Zoom, etc., via link fornecido pelo professor (sem criação automática de salas via API).  
* **API de pagamento**: integração com serviços como Mercado Pago, Stripe ou PayPal para processar transações.  
* **API de geolocalização**: utilizada para identificar localização, calcular distâncias e filtrar resultados (ex.: Google Maps API).

### **Descrição dos usuários** {#descrição-dos-usuários}

O sistema será utilizado por dois perfis principais de usuários: **professores** e **alunos**. Ambos compartilham algumas características comuns, como a necessidade de um ambiente intuitivo, seguro e confiável para interagir, agendar aulas e realizar pagamentos. A plataforma foi projetada para minimizar barreiras técnicas, permitindo que mesmo usuários com pouca familiaridade com tecnologia possam utilizá-la de forma eficiente.

De forma geral, os usuários esperam:

* Facilidade para criar e gerenciar seus perfis.  
* Comunicação rápida e direta por meio do chat e notificações.  
* Processo de agendamento simples e transparente.  
* Segurança na gestão de dados pessoais e financeiros.  
* Acesso à plataforma a partir de dispositivos móveis e desktops.

#### **Professor** {#professor}

O professor é o usuário responsável por oferecer aulas de música na plataforma.

* **Perfil típico**:  
  * Pode ser um profissional experiente ou um músico amador com interesse em ensinar.  
  * Varia desde pessoas que vivem exclusivamente do ensino musical até indivíduos que buscam renda extra.  
  * Pode atuar tanto no formato online quanto presencial.

* **Principais necessidades e desafios**:  
* Criar um perfil atrativo, com informações claras sobre especialidades, preços e modalidades.  
* Organizar sua agenda para evitar conflitos de horários.  
* Divulgar corretamente o link fixo para aulas online.  
* Receber e gerenciar pagamentos de forma prática e segura.  
* Manter um bom relacionamento com os alunos por meio de comunicação eficiente.  
* Administrar deslocamentos para aulas presenciais (incluindo definição de raio e taxa de deslocamento).

#### **Aluno** {#aluno}

O aluno é o usuário interessado em aprender música por meio da plataforma.

* **Perfil típico**:  
* Pode ser iniciante ou já ter experiência prévia com música.  
* Pode buscar aprendizado como hobby, desenvolvimento pessoal ou profissionalização.  
* Pode optar por aulas online ou presenciais, de acordo com sua preferência e disponibilidade.


* **Principais necessidades e desafios**:  
* Encontrar professores que atendam seu nível, objetivos e orçamento.  
* Avaliar a reputação dos professores por meio de notas e comentários.  
* Agendar aulas de forma rápida, escolhendo horários compatíveis com sua rotina.  
* Efetuar pagamentos com segurança e transparência.  
* Manter comunicação clara com o professor antes e depois das aulas.  
* Receber notificações sobre alterações, cancelamentos e confirmações de aula.

## **Requisitos funcionais (casos de uso)** {#requisitos-funcionais-(casos-de-uso)}

### 

### **1\. Autenticação** {#1.-autenticação}

#### **\[RF001\] Cadastrar usuário no sistema**  {#[rf001]-cadastrar-usuário-no-sistema}

O sistema deve permitir que novos usuários realizem o cadastro na plataforma, informando seus dados pessoais e credenciais de acesso. Durante o processo, será necessário validar se o e-mail informado é único, verificar se a senha atende aos critérios mínimos de segurança (mínimo de 8 caracteres, pelo menos 1 letra maiúscula e ao menos 1 número) e confirmar se a senha e a confirmação de senha coincidem. Além disso, o usuário deverá escolher seu tipo de perfil (Aluno ou Professor), o que impactará nas funcionalidades disponíveis após o login. O requisito Autenticação.RF002 deve ser aplicado para confirmar o e-mail que foi utilizado.  
**Ator:**  Aluno e Professor

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Nome, e-mail válido, CPF válido, senha (com critérios mínimos de segurança: 8 caracteres, 1 letra maiúscula e deve incluir números), confirmação de senha e tipo de usuário. O e-mail informado não pode estar cadastrado previamente no sistema. É importante que o requisito Autenticação.RF002 seja aplicado aqui.  
      **Saídas e pós condições:** Mensagem indicando que o cadastro foi realizado com sucesso, redirecionando para a tela de login. O novo usuário será registrado no banco de dados com seus dados associados.

      #### **\[RF003\] Logar no sistema**  {#[rf003]-logar-no-sistema}

      O sistema deve permitir que usuários previamente cadastrados realizem login utilizando suas credenciais (e-mail e senha). O processo de autenticação deve validar as informações fornecidas e, caso estejam corretas, conceder acesso ao sistema de acordo com o perfil do usuário (Aluno ou Professor).

      **Ator:**  Aluno e Professor

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável  
        
      **Entradas e pré-condições:** E-mail do usuário e senha. O usuário deve já estar cadastrado no sistema, e o e-mail e a senha devem estar corretamente preenchidos. Caso o Autenticação.RF002 tenha sido implementado, o usuário deve ter confirmado o e-mail previamente.   
      **Saídas e pós condições:** Mensagem de sucesso (“Login realizado com sucesso”) ou de erro (“Credenciais Inválidas”).  
      

      #### **\[RF004\] Deslogar no sistema**  {#[rf004]-deslogar-no-sistema}

      O sistema deve permitir que usuários autenticados encerrem sua sessão de forma segura, invalidando o token ou cookie de autenticação e removendo quaisquer dados temporários da sessão. Após o logout, o usuário deve ser redirecionado para a tela de login, acompanhado de uma mensagem de confirmação.  
      **Ator:**  Aluno e Professor  
- [x] Essencial    
- [ ] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Estar logado no sistema.  
      **Saídas e pós condições:** Notificação indicando que o logout foi realizado e redirecionado para a tela de login.   
      

      #### **\[RF005\] Autenticar por redes sociais**   {#[rf005]-autenticar-por-redes-sociais}

      O sistema deve permitir o cadastro e login de usuários por meio de redes sociais. Ex: Facebook ou Google. Essa funcionalidade visa agilizar o processo de autenticação, dispensando o preenchimento manual de formulários de cadastro e possibilitando que os dados básicos (nome, e-mail e foto de perfil) sejam importados diretamente da conta da rede social escolhida.  
      **Ator:**  Aluno e Professor  
- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré-condições:** Escolha da rede social para autenticação (ex.: Facebook, Google. Confirmação de permissão para compartilhamento de dados. Credenciais válidas da rede social selecionada.   
      **Saídas e pós condições:** Confirmação de autenticação bem-sucedida.  Criação automática de um novo perfil na plataforma caso seja a primeira autenticação do usuário via rede social. Exibe mensagem de erro em caso de credenciais inválidas, falha de comunicação com a API da rede social ou negativa do usuário em conceder permissões. 

### **2\. Gerenciamento de Conta**

#### **\[RF001\] Editar perfil** {#[rf001]-editar-perfil}

Permitir o usuário editar as informações do seu perfil previamente cadastrado. Isso inclui dados pessoais, informações de contato, foto de perfil, e descrição.  
**Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Estar com sessão ativa e dados novos inseridos no formato válido. Novas informações para atualização, que podem incluir: nome, foto de perfil, e-mail, informações de contato e descrição/biografia.  
      **Saídas e pós condições:** Mensagem confirmando que as alterações foram salvas com sucesso. Exibição do perfil atualizado. Em caso de erro, mensagem informando o motivo (ex.: formato inválido, campo obrigatório não preenchido, falha no servidor). Os dados do perfil do usuário são atualizados no banco de dados.  
        
      

      #### **\[RF005\] Ativar aula presencial** {#[rf005]-ativar-aula-presencial}

      O sistema deve permitir que o professor ative ou desative a modalidade de aulas presenciais em seu perfil. Ao ativar essa opção, o professor estará disponível para receber solicitações de aulas presenciais dentro do raio previamente definido (ver requisito relacionado RF006.Gerenciamento de conta). Ao desativar, a possibilidade de agendamento presencial será removida, mantendo apenas a modalidade online. Essa configuração traz flexibilidade e controle ao professor, permitindo que ele adeque sua oferta de aulas conforme sua disponibilidade e logística.  
      **Ator:**  Professor  
- [x] Essencial    
- [ ] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Comando do professor para ativar ou desativar aulas presenciais no painel de configurações de perfil. Confirmação da alteração de status. Caso a opção seja ativada, deve existir um raio de deslocamento configurado (RF006.Gerenciamento de conta).  
      **Saídas e pós condições:** Mensagem de confirmação da alteração de status. Atualização imediata no perfil do professor, indicando se aulas presenciais estão disponíveis ou não. Sistema passa a considerar (ou desconsiderar) o professor nos resultados de busca e filtros para aulas presenciais.  
      

      #### **\[RF006\] Definir raio de aula presencial** {#[rf006]-definir-raio-de-aula-presencial}

      O professor pode definir o raio de distância ou as cidades para o qual está disposto a se deslocar e realizar suas aulas presenciais. Essa configuração será utilizada no momento em que os alunos pesquisarem por professores com disponibilidade para aulas presenciais, garantindo que apenas alunos dentro do raio ou cidades estabelecidas possam solicitar esse tipo de aula. O professor poderá alterar essa informação a qualquer momento, conforme sua conveniência.  
      **Ator:**  Professor  
- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Raio máximo de deslocamento definido pelo professor a partir do pino (valor numérico, ex.: 5 km, 10 km, etc.), ou cidade(s) selecionada(s). O professor deve estar logado no sistema (sessão ativada). A geolocalização deve estar ativada.   
      **Saídas e pós condições:** Confirmação visual e mensagem informando que o raio foi definido/atualizado com sucesso. Visualização do raio/cidades configurado no perfil do professor. Em caso de erro, mensagem explicando o motivo (ex.: geolocalização desativada, valor inválido, endereço não encontrado). O sistema passa a filtrar a busca de aulas presenciais com base nessa informação.  
      

### **3\. Filtragem** {#3.-filtragem}

####       	**\[RF001\] Filtrar por categoria de instrumento musical** {#[rf001]-filtrar-por-categoria-de-instrumento-musical}

O aluno pode filtrar a lista de professores disponíveis por categoria de instrumento musical, exibindo apenas os professores que oferecem aulas do instrumento selecionado.  
   	   **Ator:**  Aluno

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Categoria ou instrumento musical selecionado pelo aluno (ex.: violão, piano, canto, bateria, violino, etc.)  
      **Saídas e pós condições:** Lista de professores que lecionam o instrumento selecionado, exibindo informações como nome, foto, instrumento(s) lecionado(s), preço e  média de avaliações.

      #### **\[RF002\] Listar professores cadastrados** {#[rf002]-listar-professores-cadastrados}

      Exibir uma lista contendo todos os professores cadastrados na plataforma, apresentando informações essenciais como nome, foto de perfil, instrumento(s) lecionado(s), valor cobrado por hora/aula e média de avaliações. Esta listagem serve tanto para que alunos encontrem potenciais professores quanto para que professores conheçam outros profissionais da plataforma.

      	**Ator:**  Aluno e Professor 

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Listagem feita por meio do nome do professor ou do instrumento por ele lecionado.  
      **Saídas e pós condições:** Listagem de professores da plataforma. Mensagem informativa caso nenhum professor seja encontrado. Haverá um botão de recarregar página, caso queira verificar se alguém mais se cadastrou.

#### 	**4\. Agendamento de Aulas** {#4.-agendamento-de-aulas}

####  **\[RF001\] Listar horários de aulas disponíveis** {#[rf001]-listar-horários-de-aulas-disponíveis}

O sistema deve permitir que o aluno visualize os horários disponíveis para agendamento de aulas de um professor selecionado, facilitando a escolha do melhor momento para a aula. Para o professor, o sistema deve exibir a agenda com os horários disponíveis e os já ocupados, permitindo controle e organização. A listagem deve refletir atualizações em tempo real, considerando novos agendamentos, cancelamentos ou alterações feitas na agenda.  
 **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Professor deve ter cadastrado as aulas. É necessário que o usuário tenha selecionado um professor para visualizar a agenda.

      **Saídas e pós condições:** Lista de horários disponíveis para aulas. Mensagem “Nenhum horário disponível” caso não haja vagas abertas. O aluno tem acesso à lista de horários para possível agendamento, e o professor visualiza seus horários disponíveis e ocupados. A listagem pode ser atualizada, caso haja mudanças (novos agendamentos e cancelamentos).

      

      #### **\[RF002\] Solicitar agendamento de aula** {#[rf002]-solicitar-agendamento-de-aula}

      O sistema deve permitir que o aluno solicite o agendamento de uma aula com um professor, selecionando um horário disponível na agenda do professor. Após a seleção, o sistema deve confirmar o envio da solicitação e notificar o professor para que ele possa aprovar ou recusar o pedido. Essa funcionalidade possibilita o controle de agendamentos, evitando conflitos e assegurando que o professor tenha ciência e controle sobre suas aulas.

      **Ator:**  Aluno

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Seleção de um professor. Escolha de um horário disponível na agenda do professor. Confirmação da solicitação de agendamento. O professor deve possuir horários disponíveis cadastrados. O horário escolhido não deve estar ocupado no momento da solicitação.  
      **Saídas e pós condições:** Confirmação de que a solicitação foi enviada ao professor. Notificação ao professor sobre a solicitação de agendamento. Mensagem de erro caso o horário tenha sido ocupado antes da confirmação. A solicitação fica registrada no sistema aguardando aprovação do professor.

      #### **\[RF004\] Aprovar ou recusar solicitações de aula** {#[rf004]-aprovar-ou-recusar-solicitações-de-aula}

      O sistema deve permitir que o professor visualize uma lista de solicitações de aula recebidas e tome uma decisão sobre cada uma delas, aprovando ou recusando conforme sua disponibilidade e interesse. A decisão deve atualizar o status da solicitação e refletir na agenda do professor, garantindo que horários aprovados sejam reservados e recusados sejam liberados para novos agendamentos. Além disso, o sistema deve notificar o aluno sobre a decisão tomada para que ele possa se organizar adequadamente.

            **Ator:**  Professor

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável

      

      **Entradas e pré-condições:** Lista de solicitações de aula recebidas, seleção de uma solicitação específica, ação do professor: aprovar ou recusar, devem existir solicitações de aula pendentes registradas no sistema.

      **Saídas e pós condições:** Confirmação de aprovação ou recusa da solicitação, notificação enviada ao aluno sobre a decisão do professor, mensagem de erro caso o horário não esteja mais disponível. Caso haja aprovação, o horário é marcado como reservado e associado ao aluno. Em caso de recusa, o horário volta a ficar disponível para outros alunos. O status da solicitação é atualizado para “aprovada” ou “recusada” e registrado no histórico.

      #### **\[RF004\] Solicitar cancelamento de aula** {#[rf004]-solicitar-cancelamento-de-aula}

      O professor poderá cancelar a aula \- neste caso, a aula será reembolsada independentemente do momento em que o cancelamento ocorrer.

      **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Identificação do agendamento a ser cancelado. Ação de cancelamento (feita pelo professor). Dados do pagamento para processar eventual reembolso. O agendamento deve existir e estar confirmado. O sistema deve ter acesso às informações de data/hora da aula.

      **Saídas e pós condições:** Registro do cancelamento no histórico. Aula removida da agenda de ambos os usuários. Cancelada pelo professor, reembolso é sempre processado. Status da aula atualizado para “Cancelada” no banco de dados.

      

      

      

      

### **5\. Videoconferência** {#5.-videoconferência}

#### **\[RF001\] Direcionar para plataformas de videoconferência**   {#[rf001]-direcionar-para-plataformas-de-videoconferência}

O sistema deve disponibilizar no perfil do professor um botão contendo o link fixo para a plataforma de videoconferência utilizada para as aulas online (como Google Meet, Zoom, etc.). O aluno, após estar autenticado e ter uma aula agendada com o professor, poderá clicar neste botão para ser redirecionado diretamente para a sala virtual da aula. O link permanece armazenado no perfil do professor para uso em aulas futuras, facilitando o acesso dos alunos e possibilitando a continuidade das sessões online.  
**Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Link fixo da plataforma de videoconferência informado pelo professor. Ação de clique no botão de acesso à videoconferência. Aluno deve estar autenticado e ter aula agendada com o professor para conseguir visualizar o link.

      **Saídas e pós condições:** Redirecionamento do aluno para a plataforma de videoconferência. Mensagem de erro caso o link esteja indisponível ou inválido. O aluno é direcionado para a sala virtual da aula. O link permanece armazenado no perfil do professor para uso em futuras aulas.

      

      #### **\[RF002\] Editar link de direcionamento para videoconferência**   {#[rf002]-editar-link-de-direcionamento-para-videoconferência}

      O sistema deve permitir que o professor cadastre ou atualize o link fixo de sua plataforma de videoconferência exibido no seu perfil. Essa funcionalidade possibilita manter o endereço correto para as aulas online, certificando que os alunos sejam sempre redirecionados para a sala correta. A edição deve validar que o link informado seja uma URL válida e que pertença a domínios reconhecidos e autorizados pela plataforma (exemplos: Google Meet, Zoom), para evitar o uso de links maliciosos ou não confiáveis. A confirmação do professor é exigida para salvar as alterações.

      **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável  
        
      **Entradas e pré condições:** Novo link de videoconferência fornecido pelo professor. Confirmação para salvar ou atualizar o link. O professor deve estar autenticado  atualizar o link da videoconferência. Link informado deve estar em formato válido (URL) e dentro dos domínios reconhecidos pela plataforma (ex.:  [meet.google.com](http://meet.google.com). e [zoom.us](http://zoom.us)).  
      **Saídas e pós condições:** Mensagem de confirmação caso o link tenha sido atualizado com sucesso. Mensagem de erro caso o link seja inválido ou falhe no salvamento.

### **6\. Pagamento** {#6.-pagamento}

#### **\[RF002\] Definir valor de hora/aula** {#[rf002]-definir-valor-de-hora/aula}

O sistema deve permitir que o professor defina ou atualize o valor cobrado pela sua hora/aula, em uma moeda previamente estabelecida pela plataforma. Essa informação será exibida no perfil do professor e utilizada durante o processo de busca e contratação pelos alunos. O sistema deve validar o valor informado, certificando-se que seja um número positivo e dentro dos limites permitidos, e salvar essa informação de forma segura e consistente no banco de dados.  
**Ator:**  Professor 

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré-condições:** Valor da hora/aula informado pelo professor (em moeda definida pelo sistema). Confirmação de salvamento do valor no perfil. O sistema deve estar conectado ao banco de dados para salvar ou atualizar o valor.

      **Saídas e pós condições:** Confirmação de que o valor foi salvo ou atualizado com sucesso. Mensagem de erro caso o valor seja inválido ou o salvamento falhe. Atualização imediata das informações exibidas aos alunos. O valor da aula fica registrado no perfil do professor.

      

      

      #### **\[RF003\] Editar valor de hora/aula** {#[rf003]-editar-valor-de-hora/aula}

      O sistema deve permitir que o professor altere o valor cobrado por sua hora/aula a qualquer momento. A edição atualiza o valor para futuras aulas agendadas, mas as aulas já agendadas antes da mudança manterão o valor originalmente definido no momento do agendamento. Essa regra mantém transparência e evita conflitos entre alunos e professores quanto ao valor a ser pago. O sistema deve validar o novo valor e registrar a alteração de forma segura.  
      **Ator:**  Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      **Entradas e pré-condições:** Novo valor da hora/aula informado pelo professor (formato numérico). Confirmação do salvamento da alteração. O novo valor deve ser válido (positivo, numérico e dentro dos limites permitidos pela plataforma)

      **Saídas e pós condições:** Mensagem de confirmação: “Valor atualizado com sucesso”. Mensagem de erro caso o valor seja inválido ou o salvamento falhe. Valor da hora/aula atualizado para futuras aulas agendadas. Aulas agendadas anteriormente se mantêm inalteradas. Registro da alteração no histórico de preços para auditoria e controle.

      

      #### **\[RF004\] Apagar valor de aula individual** {#[rf004]-apagar-valor-de-aula-individual}

      O professor poderá remover o valor de sua aula individual, contanto que haja pelo menos uma aula definidal.  
      **Ator:**  Professor 

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável

      

      **Entradas e pré-condições:** Solicitação de exclusão do valor da aula individual. Confirmação da exclusão pelo professor. Deve existir um valor de aula individual previamente cadastrado.

      **Saídas e pós condições:** Confirmação de que o valor foi removido com sucesso. Exibir mensagem de erro caso não haja pacotes cadastrados ou se ocorrer falha no processo. O valor de aula individual é removido do perfil do professor.

      

      #### **\[RF005\] Adicionar pacote de aula** {#[rf005]-adicionar-pacote-de-aula}

      O sistema deve permitir que o professor crie e configure pacotes de aulas, especificando a quantidade de aulas, o valor total ou o valor por aula, além de um nome ou descrição que identifique o pacote. Essa funcionalidade visa facilitar a oferta de pacotes promocionais ou personalizados para os alunos, incentivando a contratação de múltiplas aulas com condições especiais. Após a criação, o pacote deve estar disponível no perfil do professor para visualização e contratação pelos alunos durante o processo de busca e agendamento.  
      **Ator:**  Professor 

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Quantidade de aulas no pacote. Valor total ou valor por aula no pacote. Nome ou descrição do pacote. Confirmação para salvar o pacote. O  sistema deve permitir cadastro de pacotes no perfil do professor.

      **Saídas e pós condições:** Confirmação de criação do pacote. Mensagem de erro caso algum dado seja inválido ou o salvamento falhe. Atualização das informações exibidas no perfil do professor para os alunos. O pacote de aulas fica registrado no perfil do professor. Os alunos podem visualizar e contratar o pacote durante a busca e agendamento.

      #### **\[RF006\] Remover pacote de aula** {#[rf006]-remover-pacote-de-aula}

      **Ator:**  Professor 

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Seleção do pacote de aula a ser removido. Confirmação da exclusão pelo professor. Deve existir pelo menos um pacote cadastrado no perfil do professor, o pacote selecionado não deve estar vinculado a agendamentos ativos

      **Saídas e pós condições:** Confirmação de que o pacote foi removido com sucesso e mensagem de erro caso o pacote não possa ser removido. Caso tenha sucesso, o pacote é removido do perfil do professor e os alunos deixam de visualizar o pacote disponível para contratação.

      

      #### **\[RF007\] Definir taxa de deslocamento** {#[rf007]-definir-taxa-de-deslocamento}

      O professor poderá definir a taxa de deslocamento por quilômetro deslocado até o local da aula presencial.  
      **Ator:**  Professor 

- [x] Essencial    
- [ ] Importante    
- [ ] Desejável

      

      **Entradas e pré-condições:** Valor da taxa por quilômetro informado pelo professor.  Confirmação de salvamento da taxa. Informação de que o modo “Aula presencial” está ativado. A partir disso, o sistema deve permitir o cadastro e armazenamento da taxa de deslocamento.

      **Saídas e pós condições:** Mensagem de confirmação de que a taxa de deslocamento foi salva com sucesso. Mensagem de erro caso o valor seja inválido ou não possa ser salvo. Atualização das informações exibidas para o aluno no momento do agendamento presencial. A taxa de deslocamento fica registrada no perfil do professor. Nos agendamentos de aulas presenciais, o custo da taxa será calculado com base na distância entre professor e aluno, o valor final da aula (valor base \+ taxa de deslocamento) é apresentado ao aluno antes da confirmação do agendamento. 

### **7\. Avaliações e comentários**  {#7.-avaliações-e-comentários}

#### **\[RF001\] Avaliar professor** {#[rf001]-avaliar-professor}

O sistema deve permitir que alunos avaliem professores com os quais já tenham realizado pelo menos uma aula. A avaliação será composta por uma nota, geralmente em formato numérico ou por estrelas, e um comentário opcional. O registro dessa avaliação atualizará a média geral do professor, refletindo sua reputação dentro da plataforma. Caso o aluno tente avaliar um professor sem ter participado de nenhuma aula, o sistema deverá impedir a ação e exibir uma mensagem de erro.

**Ator:**  Aluno

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Seleção do professor a ser avaliado. Nota atribuída pelo aluno. Comentário textual opcional. Confirmação do envio da avaliação. O aluno deve ter realizado ao menos uma aula com o professor avaliado.

      **Saídas e pós condições:** Confirmação do registro da avaliação. Atualização da média geral de avaliações do professor. Exibição do comentário e nota na página do professor. Mensagem de erro caso o aluno não esteja habilitado a avaliar. A avaliação fica registrada e vinculada ao aluno e ao professor. A nota do professor é atualizada e refletida nas estatísticas públicas.

      

      #### **\[RF002\] Avaliar aluno** {#[rf002]-avaliar-aluno}

      O sistema deve permitir que o professor registre uma avaliação sobre um aluno com quem tenha realizado ao menos uma aula. Essa avaliação será composta por uma nota (ex.: escala de 1 a 5 estrelas) e um comentário opcional. As avaliações serão registradas de forma vinculada ao perfil do aluno, podendo influenciar sua média geral de avaliações e servindo como histórico de feedback. A avaliação poderá ser visível publicamente, conforme regras de privacidade da plataforma. O professor terá a possibilidade de editar ou excluir avaliações posteriormente, dentro das políticas do sistema.

      **Ator:**  Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Seleção do aluno a ser avaliado. Nota atribuída pelo professor. Comentário opcional sobre a avaliação. Confirmação do envio da avaliação. O aluno deve ter participado de ao menos uma aula com o professor. O aluno deve estar ativo no sistema.

      **Saídas e pós condições:** Confirmação do registro da avaliação. atualização da média geral de avaliações do aluno. Exibição do comentário e nota na página do aluno. A avaliação fica registrada vinculada ao professor e ao aluno. A nota do aluno é atualizada e pode ser usada para feedback interno ou público conforme regras do sistema. O professor pode editar ou excluir sua avaliação posteriormente.

      

      #### **\[RF003\] Exibir avaliações de usuário** {#[rf003]-exibir-avaliações-de-usuário}

      O sistema deve permitir a visualização das avaliações associadas ao perfil de um usuário (seja aluno ou professor). As avaliações exibidas devem incluir a nota atribuída, o comentário (quando houver), o nome ou identificação do avaliador (respeitando as regras de privacidade da plataforma) e a data da avaliação. Além disso, o sistema deve apresentar a média geral das avaliações de forma destacada, para facilitar a compreensão da reputação do usuário. Caso não existam avaliações, uma mensagem indicativa deve ser exibida.

       **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** solicitação de visualização do perfil do usuário, identificação do usuário cujo perfil está sendo acessado, o usuário que acessa o perfil deve estar logado no sistema, o perfil do usuário avaliado deve conter avaliações registradas no sistema, o sistema deve ter permissão para exibir avaliações públicas.

      **Saídas e pós condições:** lista de avaliações associadas ao usuário, média geral das avaliações, exibida de forma destacada, mensagem indicando ausência de avaliações caso não existam, as avaliações ficam disponíveis para consulta no perfil do usuário.

### **8\. Geolocalização**  {#8.-geolocalização}

#### **\[RF001\] Exibir pop-up de “Permissão para acessar localização”** {#[rf001]-exibir-pop-up-de-“permissão-para-acessar-localização”}

Solicita a permissão para acessar a localização do usuário.  
 **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** acesso do usuário a funcionalidades que necessitam da localização, ação inicial do sistema para solicitar permissão, o usuário deve estar logado no sistema, o sistema deve detectar que a funcionalidade requer acesso à localização.

      **Saídas e pós condições:** exibição do pop-up nativo do navegador ou app pedindo permissão para acessar localização, registro da resposta do usuário, mensagem personalizada caso o usuário negue a permissão, caso o usuário permita, o sistema recebe e armazena temporariamente a localização para uso nas funcionalidades, caso o usuário negue, as funcionalidades que dependem de localização permanecem desativadas ou funcionam de forma limitada, o sistema mantém registro do estado da permissão para futuras solicitações e ajustes

      

      #### **\[RF002\] Definir pinos de localização** {#[rf002]-definir-pinos-de-localização}

      O usuário poderá definir os pinos de localização entre dois locais diferentes no mapa  
      **Ator:**  Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Seleção dos pontos no mapa para posicionar os pinos. Confirmação dos locais selecionados. O sistema deve estar com o mapa carregado e funciona. O modo “Aula presencial” deve estar ativado. O sistema deve permitir que o professor defina e salve múltiplos pinos.

      **Saídas e pós condições:** Confirmação dos pinos definidos e salvos com sucesso. Mensagem de erro caso o salvamento falhe ou os pinos não estejam válidos. Os pinos ficam registrados no perfil do professor. O sistema pode usar os pontos para calcular distâncias e taxas de deslocamento. As informações ficam disponíveis para consulta no perfil e no momento do agendamento presencial.

      

      #### **\[RF003\] Calcular distância** {#[rf003]-calcular-distância}

      Calcula a distância entre os pinos de localização definidos, bem como calcula a taxa de deslocamento definida pelo professor em seu perfil .  
      **Ator:**  Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Pinos de localização definidos. O valor da taxa de deslocamento por quilômetro definido no perfil do professor. Os pinos de localização devem estar cadastrados e válidos no sistema, assim como a taxa de deslocamento por quilômetro deve estar definida no perfil do professor.

      **Saídas e pós condições:** Exibirá o resultado dos cálculos, a distância calculada entre os dois pinos, o valor total da taxa de deslocamento e o resultado da multiplicação da distância pela taxa por quilômetro. O cálculo fica disponível para uso no orçamento ou valor final da aula presencial. O valor calculado pode ser atualizado se os pinos ou a taxa forem alterados.

      

      

### **10\. Notificação** {#10.-notificação}

#### **\[RF001\] Enviar notificação de mensagem** {#[rf001]-enviar-notificação-de-mensagem}

Envia uma notificação de mensagem respondida no site.  
**Ator:**  Aluno e Professor

- [ ] Essencial    
- [ ] Importante    
- [x] Desejável

      

      **Entradas e pré condições:** identificação do usuário destinatário da notificação, conteúdo ou resumo da mensagem respondida, ação que gerou a resposta, o usuário destinatário deve estar cadastrado no sistema, o sistema deve detectar a ação de resposta a mensagem o usuário deve ter notificações ativadas no perfil, o sistema interno de notificações.

      **Saídas e pós condições:** notificação exibida no sistema ao usuário destinatário, registro da notificação enviada para histórico, o usuário é informado sobre a resposta à sua mensagem em tempo hábil.

      #### **\[RF002\] Notificar usuário sobre alterações de aulas**  {#[rf002]-notificar-usuário-sobre-alterações-de-aulas}

      O sistema deve notificar o aluno sempre que houver alterações relevantes nas aulas agendadas, como mudança de data, solicitação de reagendamento, cancelamento ou atualização do link de videoconferência. As notificações devem ser enviadas por meio do próprio sistema (notificações internas). O objetivo é garantir que o aluno esteja sempre ciente de qualquer mudança para evitar desencontros e problemas de comunicação.

      **Ator:**  Aluno

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Alteração registrada pelo professor ou pelo sistema na aula agendada. Informações de contato/notificação do aluno. O aluno deve estar cadastrado e com um agendamento confirmado no sistema. O sistema deve ter configurado um canal de comunicação válido com o aluno. As notificações devem estar habilitadas nas configurações do aluno.

      

      **Saídas e pós condições:** Notificação enviada ao aluno com detalhes da alteração, registro no histórico de notificações do aluno. O aluno fica ciente das alterações realizadas em sua aula. Caso a alteração exija ação do aluno (como confirma novo horário), o agendamento permanece em status “pendente” até a resposta.

      

### **11\. Suporte e comunicação**  {#11.-suporte-e-comunicação}

#### **\[RF001\] Enviar mensagem** {#[rf001]-enviar-mensagem}

Envia uma mensagem para outro usuário, permitindo comunicação através de chat entre professores e alunos.  
 **Ator:**  Aluno e Professor

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Usuário logado, chat ou janela de conversa deve estar aberta entre os usuários envolvidos. Deve ter sido inserido o texto da mensagem a ser enviado. 

      **Saídas e pós condições:** A mensagem é enviada e exibida em tempo real para o destinatário. O sistema registra o envio da mensagem no histórico do chat. Caso o usuário esteja offline, a mensagem fica armazenada para entrega posterior. O sistema pode enviar notificação ao destinatário sobre a nova mensagem.

      

      #### **\[\[RF006\] Enviar feedback**  {#[[rf006]-enviar-feedback}

      Envia uma denúncia para a equipe da plataforma.

      **Ator:**  Aluno e Professor 

- [ ] Essencial    
- [x] Importante    
- [ ] Desejável

      

      **Entradas e pré condições:** Usuário deve estar logado no sistema. O formulário de denúncia deve estar preenchido, incluindo: descrição do problema e dados de contato..

      **Saídas e pós condições:** A denúncia é enviada para a equipe da plataforma. Confirmação para o usuário de que a denúncia foi enviada com sucesso. Caso o envio falhe, mensagem de erro para o usuário e possibilidade de nova tentativa.

## **Requisitos Não Funcionais** {#requisitos-não-funcionais}

### **1\. Desempenho** {#1.-desempenho}

#### **\[NF001\] O sistema deve carregar a página em até 3 segundos**  {#[nf001]-o-sistema-deve-carregar-a-página-em-até-3-segundos}

O sistema deve ter uma resposta rápida para os usuários 

- [x] Importante    
- [ ] Essencial  
- [ ] Desejável  
      

      #### **\[NF002\] O tempo de resposta das buscas deve ser inferior a 2 segundos.** {#[nf002]-o-tempo-de-resposta-das-buscas-deve-ser-inferior-a-2-segundos.}

      O sistema deve responder às interações de busca de forma rápida e eficiente.    
- [x] Importante    
- [ ] Essencial  
- [ ] Desejável  
      

### **2\. Escalabilidade**  {#2.-escalabilidade}

#### **\[NF001\] O sistema deve suportar múltiplos acessos simultâneos sem perda de desempenho.** {#[nf001]-o-sistema-deve-suportar-múltiplos-acessos-simultâneos-sem-perda-de-desempenho.}

O sistema precisa suportar vários acessos de usuários, garantindo que o site não pare de funcionar e consiga atender as requisições feitas.

- [ ] Importante    
- [x] Essencial  
- [ ] Desejável

      #### **\[NF002\] A arquitetura deve permitir fácil expansão para novas funcionalidades.** {#[nf002]-a-arquitetura-deve-permitir-fácil-expansão-para-novas-funcionalidades.}

      A plataforma precisa ter uma estrutura propícia para novas funcionalidades, um sistema pode precisar de adaptações de acordo com a necessidade dos usuários e feedbacks, além da expansão futura. 

- [x] Importante    
- [ ] Essencial  
- [ ] Desejável

### **3\. Segurança** {#3.-segurança}

#### **\[NF001\] O sistema deve criptografar dados sensíveis (senhas, informações de pagamento).** {#[nf001]-o-sistema-deve-criptografar-dados-sensíveis-(senhas,-informações-de-pagamento).}

O deve garantir a proteção dos dados dos usuários, garantindo que não haja fraudes, roubos de senha e informações pessoais. 

- [ ] Importante    
- [x] Essencial  
- [ ] Desejável

      #### **\[NF002\] A arquitetura deve permitir fácil expansão para novas funcionalidades.** {#[nf002]-a-arquitetura-deve-permitir-fácil-expansão-para-novas-funcionalidades.-1}

      A plataforma precisa ter uma estrutura propícia para novas funcionalidades, um sistema pode precisar de adaptações de acordo com a necessidade dos usuários e feedbacks, além da expansão futura. 

- [x] Importante    
- [ ] Essencial  
- [ ] Desejável

### **4\. Usabilidade e Acessibilidade** {#4.-usabilidade-e-acessibilidade}

#### **\[NF001\] O sistema deve possuir interface responsiva para dispositivos móveis e desktops.** {#[nf001]-o-sistema-deve-possuir-interface-responsiva-para-dispositivos-móveis-e-desktops.}

Oferecer boa experiência para usuários em diferentes dispositivos.

- [ ] Importante    
- [x] Essencial  
- [ ] Desejável

      #### **\[NF003\] O sistema deve fornecer feedback visual claro para ações do usuário (confirmações, erros)** {#[nf003]-o-sistema-deve-fornecer-feedback-visual-claro-para-ações-do-usuário-(confirmações,-erros)}

      Melhorar a usabilidade e compreensão das ações realizadas na plataforma.  
- [x] Importante  
- [ ] Essencial   
- [ ] Desejável

### **6\. Manutenibilidade** {#6.-manutenibilidade}

#### **\[NF001\] O código-fonte deve ser documentado e modular.** {#[nf001]-o-código-fonte-deve-ser-documentado-e-modular.}

Facilitar a manutenção, atualização e correção do sistema

- [ ] Importante    
- [x] Essencial  
- [ ] Desejável

### **8\. Privacidade** {#8.-privacidade}

#### **\[NF001\] O sistema deve permitir que usuários gerenciem suas informações pessoais e preferências de privacidade** {#[nf001]-o-sistema-deve-permitir-que-usuários-gerenciem-suas-informações-pessoais-e-preferências-de-privacidade}

Dar controle aos usuários sobre seus dados e o que compartilham.

- [ ] Importante  
- [x] Essencial  
- [ ] Desejável

      

      #### **\[NF002\] O sistema deve solicitar consentimento explícito para coleta e uso de dados pessoais.** {#[nf002]-o-sistema-deve-solicitar-consentimento-explícito-para-coleta-e-uso-de-dados-pessoais.}

      Garantir transparência e conformidade legal.

- [ ] Importante  
- [x] Essencial  
- [ ] Desejável

	

