# **📚 1. Introdução: O que são o Git e o GitHub?**

## **O GitHub**

O **GitHub** é uma plataforma que permite hospedar, organizar, documentar, compartilhar e colaborar em projetos, inclusive em projetos **open source (código aberto)**, nos quais o código é disponibilizado para que outras pessoas possam conhecer, utilizar, modificar e contribuir com o projeto, de acordo com suas regras de licença e colaboração.

Um dos principais recursos do GitHub são os **repositórios**, que funcionam como espaços onde um projeto pode ser armazenado, desenvolvido e apresentado. Além de armazenar repositórios, o GitHub oferece recursos para organização, documentação, colaboração, automação e publicação de projetos.

Neste workshop, utilizaremos principalmente:

- **Perfil:** conta de usuário na plataforma.
- **Profile README:** apresentação personalizada no perfil.
- **Repositório:** espaço onde o projeto será armazenado e apresentado.
- **README:** apresentação e documentação inicial do projeto.
- **Wiki:** documentação complementar.
- **Markdown:** formatação dos textos.
- **Links:** conexão entre perfil, projeto e documentação.

## **🛠️ Recursos e Ferramentas Disponíveis na Plataforma**

- **GitHub Projects (Kanban):** quadros visuais para organizar tarefas, prazos e o fluxo de trabalho de maneira rastreável. As tarefas podem ser criadas e acompanhadas por meio de Issues, atribuídas aos integrantes e visualizadas de diferentes formas, incluindo gráficos.
- **Gerenciamento de Colaboradores:** Permite convidar outras pessoas para editar, revisar e construir o projeto juntos.
- **GitHub Actions:** automação de fluxos de trabalho, como testes, validações, builds e deploys, sempre que determinados eventos acontecem no projeto.(gatilhos)
- **Pipelines e DevOps:** Fluxos automatizados que preparam e colocam o sistema para rodar de forma rápida e segura.
- **GitHub Pages (Hospedagem):** Publicação gratuita de sites, portfólios e páginas direto a partir dos seus arquivos.
- **GitHub Codespaces (IDE em Nuvem):** Um ambiente completo de desenvolvimento que abre no navegador, permitindo criar e testar códigos de qualquer lugar.
- **Gráficos de Linhas de Código (Insights):** Painel que mostra estatísticas visuais do projeto, indicando quais arquivos receberam mais atualizações.
- **Métricas de Produtividade (Pulse):** Resumo estatístico do ritmo do projeto (tarefas concluídas, pendências e volume de alterações).
- **Contribuição em Projetos Open Source:** Permite colaborar diretamente com códigos abertos do mundo inteiro, possibilitando que você aprenda com projetos reais de grandes empresas e desenvolvedores, além de deixar suas próprias contribuições visíveis globalmente.

## **O Git**

O Git é um programa que roda direto no seu computador. Ele funciona como uma máquina do tempo para os arquivos do seu trabalho. Imagine um **Trabalho Acadêmico em Equipe**: cada vez que você escreve uma seção e salva, o Git cria um **Commit** (uma foto do estado atual do texto). Se você fizer uma alteração e depois quiser recuperar o código ou o texto anterior, pode olhar os commits antigos e recuperar o arquivo voltando ele ao estado original porque você vai ter “fotos” de todos os diferentes momentos do desenvolvimento.

💡 **Nota do Nosso Minicurso:** Como o nosso objetivo aqui na VI SciTec é documentar a produção acadêmica diretamente no GitHub, **nós não vamos usar o Git no computador hoje**, mas é fundamental que você conheça a existência dele e saiba que Git e GitHub não são a mesma coisa.

## **🔄 GitHub + Git**

### **Como os integrantes e os computadores se comunicam? (Push e Pull)**

Para mandar a sua parte do trabalho para a internet, ou trazer a parte que os seus colegas fizeram para o seu computador, você usa dois comandos principais:

- ⬆️ **Push (Empurrar / Enviar):** Quando você termina de escrever a metodologia no seu computador e faz o salvamento (*commit*), essa alteração só existe na sua máquina. Você faz um *Push* para "empurrar" essa nova seção do seu computador para o GitHub (na internet), deixando-a disponível para o resto do grupo.
- ⬇️ **Pull (Puxar / Trazer):** Se um colega de equipe entrou no GitHub e escreveu a conclusão do trabalho, a versão da internet está mais atualizada que a do seu computador. Você faz um *Pull* para "puxar" a conclusão que ele fez da internet para dentro do arquivo no seu computador.

🏢 **Grandes Empresas que Usam o Git e o GitHub:** Esta tecnologia não é apenas para estudantes. Ela é o padrão absoluto do mercado global. Gigantes da tecnologia como **Microsoft, Google, Meta (Facebook/Instagram), Netflix, Amazon, NASA e Spotify** utilizam o Git e o GitHub diariamente para gerenciar seus códigos privados e para disponibilizar seus grandes projetos de código aberto (*open source*) para a comunidade global. Aprender isso agora é usar a mesma ferramenta que os melhores engenheiros de software do mundo usam.

## 🕒 Curiosidades

### O caos do "Trabalho\_Final\_Versao99\_AgoraVai.docx"

Antes dos sistemas de controle de versão distribuídos, controlar as alterações de um projeto desenvolvido por várias pessoas já era um desafio.

Alguém escrevia a Introdução e mandava por e-mail. Outra pessoa baixava o arquivo, alterava a Metodologia e salvava como Trabalho\_Final\_V99. Uma terceira pessoa fazia mais algumas alterações e surgia o Trabalho\_Definitivo\_Atualizado.

No meio de tanta troca, era fácil perder o controle:

Qual é o arquivo mais recente?  
Quem alterou essa parte?  
Será que alguém sobrescreveu o trabalho da outra pessoa?

Imagine isso acontecendo em uma equipe de desenvolvimento mundial.

Para organizar esse problema, surgiram os sistemas de controle de versão. Entre eles, havia sistemas centralizados, nos quais o projeto ficava associado a um servidor central. Em alguns desses sistemas, um arquivo podia ser bloqueado enquanto uma pessoa trabalhava nele, impedindo alterações simultâneas.

Isso resolvia alguns conflitos, mas também podia criar filas e limitar a forma como as pessoas colaboravam.

Com o surgimento dos sistemas de controle de versão distribuídos (DVCS), o modelo mudou. Em vez de depender exclusivamente de um servidor central, cada participante podia ter uma cópia do repositório e de seu histórico, trabalhar de forma independente e depois sincronizar as alterações.

### 🐧 E então entra o Linux

É aqui que a história fica interessante.

Em 1991, Linus Torvalds iniciou o desenvolvimento do Linux. O projeto cresceu e passou a receber contribuições de pessoas de diferentes lugares do mundo.

O desenvolvimento do Linux também cresceu rapidamente. Durante seus primeiros anos, de 1991 a 2002, as alterações eram compartilhadas principalmente como patches (arquivos que descreviam as alterações a serem aplicadas ao código) e arquivos compactados.

À medida que o projeto crescia e mais pessoas participavam, tornou-se necessário utilizar ferramentas mais adequadas para controlar e organizar esse desenvolvimento.

### 🌐 O Linux já usava um sistema distribuído

Em 2002, o projeto do kernel Linux começou a utilizar o BitKeeper, um sistema de controle de versão distribuído (DVCS).

Ou seja: o Git não inventou o conceito de controle de versão distribuído.

O BitKeeper já utilizava esse modelo antes do Git existir. A experiência com essa ferramenta também ajudou a mostrar quais características eram importantes para o desenvolvimento de um projeto enorme e distribuído como o Linux.

### 🍿 E aí a história ficou interessante...

Em 2005, a relação entre a comunidade que desenvolvia o kernel Linux e a empresa responsável pelo BitKeeper se rompeu. Com o fim dessa relação, a autorização que permitia o uso gratuito da ferramenta foi revogada. A documentação oficial do Git descreve o rompimento de forma breve, sem apresentar uma única causa oficial para ele. ([Git](https://git-scm.com/book/pt-br/v2/Primeiros-Passos-Uma-Breve-Hist%C3%B3ria-do-Git?utm_source=chatgpt.com))

O BitKeeper era uma ferramenta proprietária, enquanto o kernel Linux era um projeto de código aberto. Essa diferença fazia parte do contexto da relação entre a ferramenta e a comunidade, mas não é correto reduzi-la, por si só, a uma única causa para o rompimento.

O fato é que a comunidade precisava de outra solução.

Foi nesse contexto que Linus Torvalds e outros desenvolvedores criaram o Git em 2005.

A ideia era desenvolver uma ferramenta que atendesse às necessidades específicas do projeto: ser rápida, simples, totalmente distribuída e capaz de lidar eficientemente com um projeto muito grande, além de oferecer forte suporte ao desenvolvimento não linear, com várias linhas de desenvolvimento acontecendo em paralelo. ([Git](https://git-scm.com/book/pt-br/v2/Primeiros-Passos-Uma-Breve-Hist%C3%B3ria-do-Git?utm_source=chatgpt.com))

O Git também surgiu como uma alternativa livre e de código aberto, adequada ao contexto de desenvolvimento do kernel Linux, aproveitando os aprendizados obtidos com o BitKeeper e com as ferramentas que já existiam.

### ☁️ E então veio o GitHub

O Git já permitia controlar versões e trabalhar de forma distribuída, mas ainda havia espaço para facilitar o compartilhamento e a colaboração pela web.

Foi nesse contexto que surgiu o GitHub, fundado em 2008.

A plataforma passou a oferecer uma interface web para hospedar repositórios Git, compartilhar projetos, documentar trabalhos e colaborar com outras pessoas.

O próprio GitHub também é desenvolvido usando Git. O primeiro commit no repositório do GitHub foi realizado em 19 de outubro de 2007, antes da fundação da empresa em 2008. O próprio GitHub registrou essa data em seu blog ao completar seu primeiro ano. ([The GitHub Blog](https://github.blog/news-insights/github-turns-one/?utm_source=chatgpt.com))

Hoje, o GitHub se apresenta como uma plataforma para desenvolver, compartilhar e colaborar em projetos de software, com a comunidade *open source* como uma parte importante de seu ecossistema.

## **📝📝 3. O Nosso Foco Hoje: Ecossistema de Portfólio Integrado**

Nesta oficina, pularemos os comandos complexos de terminal de computador. Entraremos direto no site do GitHub para construir um ecossistema conectado.

**Perfil → Portfólio → Repositórios de projetos → Markdown.**

- **Perfil (A Porta de Entrada):** É a sua página principal no GitHub e funciona como um cartão de visitas profissional. Nela, você pode apresentar quem você é, seus interesses e objetivos, além de adicionar links para o LinkedIn, site, portfólio e outros projetos. Neste workshop, vamos personalizar o perfil por meio do Profile README, criando uma apresentação que poderá direcionar para seus projetos e portfólio.
- **Repositório de Portfólio (O Acervo de Projetos):** Um repositório criado para organizar e apresentar os seus projetos. Nele, você pode reunir links para os diferentes repositórios de trabalhos que deseja destacar, organizando-os no README de acordo com a sua preferência, inclusive em ordem cronológica.
- **Repositório de Projeto:** É o espaço destinado a armazenar, desenvolver, documentar e apresentar um projeto específico. Pode ser utilizado para projetos acadêmicos ou pessoais e pode ser público ou privado, de acordo com a finalidade do projeto e as configurações escolhidas pelo usuário.
- **Markdown (A Formatação):** É uma linguagem simples de formatação de textos que utiliza símbolos para estruturar e formatar o conteúdo, como \#\# Título para criar um subtítulo ou \[Texto do link\](endereço) para inserir um link. Quem já aprendeu HTML perceberá que o Markdown possui uma função semelhante de estruturar e formatar conteúdos, mas utiliza uma sintaxe diferente. Não é necessário saber HTML ou Markdown para realizar esta atividade: podemos transformar textos em Markdown rapidamente com a ajuda da IA e, depois, revisar o resultado.

# TUTORIAL

## **1. Criar sua conta no GitHub**

### **1.1 Acesse o GitHub**

Acesse o site do GitHub

Clique em **Sign up**.



imagem 1


### **1.2 Informe seu e-mail**

Digite seu endereço de e-mail e avance.

IMPORTANTE: Utilize um e-mail ao qual você tenha acesso, pois será necessário confirmar o endereço durante o cadastro.

DICA: Recomendamos utilizar seu e-mail institucional, pois ele pode permitir o acesso a benefícios do GitHub Education, incluindo o Student Developer Pack, caso você atenda aos critérios de elegibilidade.

### **1.3 Crie sua senha**

Crie uma senha para sua conta.

### **1.4 Escolha seu username**

Escolha seu nome de usuário.

Seu username fará parte do endereço do seu perfil no GitHub.

Exemplo:

[github.com/seu-username](http://github.com/seu-username)

os nossos por exemplo são

- username YeddaYMC  <https://github.com/YeddaYMC>  e
- username YeddaMC    <https://github.com/YeddaMC>
- username [Mary-Ana-Carvalhais-Carneiro](https://github.com/Mary-Ana-Carvalhais-Carneiro) <https://github.com/Mary-Ana-Carvalhais-Carneiro>

### **1.5 Confirme sua conta**

Se o GitHub solicitar uma confirmação por e-mail, acesse seu e-mail e informe o código solicitado.


<img width="202" height="372" alt="IMAGEM 1" src="https://github.com/user-attachments/assets/156b5266-4a07-4f0f-888b-6534f0719b33" />

### **1.6 Acesse seu perfil**

Após concluir o cadastro, acesse seu perfil. Clicando em sign in no topo da tela do seu lado direito. Faça login.

🎉 **Primeira etapa concluída!** Agora você já tem uma conta ativa e o seu perfil criado no GitHub.

-----

## **2. Criar seu Profile README**

O Profile README é o README exibido diretamente ao abrir o seu perfil do GitHub.

Com Profile README                        Sem Profile README


imagem 3
imagem 4
<img width="923" height="406" alt="2" src="https://github.com/user-attachments/assets/97dc503d-2def-49ec-8b73-aad8ce59ada7" />
<img width="935" height="409" alt="3" src="https://github.com/user-attachments/assets/c771f001-368d-48e5-959d-86dbe3966b8d" />



### **2.1 Crie um novo repositório**

No GitHub, clique em:

**+ → New repository**



imagem 5
<img width="531" height="253" alt="5" src="https://github.com/user-attachments/assets/ccf71469-9ba7-4466-b7b6-79f0bb006464" />


### **2.2 Informe o nome do repositório**

Em **Repository name**, digite **exatamente o seu username**.

Nome do repositório:

imagem 6

<img width="365" height="365" alt="6" src="https://github.com/user-attachments/assets/cc164c7a-6551-4cd5-b22a-5f5c188e973d" />

### **2.3 Configure o repositório**

Selecione:

- **Public**
- **Add a README file**

Clique em **Create repository**.

imagem 7
<img width="863" height="401" alt="7" src="https://github.com/user-attachments/assets/abacc4c0-d4e8-4796-9c34-e990e7ed3078" />


### **2.4 Edite o README**

Abra o arquivo README.md e clique no ícone de edição ✏️.

imagem 8
<img width="716" height="316" alt="8-9" src="https://github.com/user-attachments/assets/4a8ec752-48e4-4739-9742-5296124519d2" />



Digite uma breve apresentação. Você pode editar quantas vezes quiser.

Nesse ponto você tera uma aba de edição (edit) onde voce vai escrever ou colar esse exemplo se preferir e uma aba de visualização (preview) para conferir se está como você quer. Elas ficam logo acima do texto.

Quando estiver ok clique em commit changes à sua direita da tela  para salvar.

Exemplo:

|  |
| :- |
| \# 👋 Olá! Eu sou \[SEU NOME\]    🎓 Estudante de \[SEU CURSO/ÁREA\]      💻 Interessado(a) em \[ÁREA/…\]      🌱 Atualmente aprendendo \[TECNOLOGIA/ASSUNTO\]      🚀 Explorando projetos e novas possibilidades na tecnologia    \#\#\# Onde me encontrar    LinkedIn    \#\#\# 📌 Projetos    🔹🔗  \[Nome do projeto\](LINK\_DO\_PROJETO) — breve descrição do projeto. |

imagem 9
<img width="716" height="316" alt="8-9" src="https://github.com/user-attachments/assets/d2c4f3d9-4f74-4726-8fac-467c7a863b25" />



🎉 **Segunda etapa concluída!** Perfil personalizado com sucesso. A forma como você se apresenta faz toda a diferença! 😉

-----

## **3. Criar o repositório do projeto**

### **3.1 Crie um novo repositório**


Clique em: 
imagem 10

<img width="496" height="63" alt="10" src="https://github.com/user-attachments/assets/da03f7ca-d6a9-4721-aff5-5a4d670685d1" />
<img width="949" height="463" alt="COPIAR LINK PROJETO" src="https://github.com/user-attachments/assets/45554145-5d30-465d-8d38-2180979cf466" />
<img width="686" height="346" alt="criar pag wiki write" src="https://github.com/user-attachments/assets/445ed6a7-55b4-4ce6-b7da-203f2001bf96" />
<img width="282" height="313" alt="repo scitec" src="https://github.com/user-attachments/assets/0bf48969-284b-4b14-b421-8640ad87930d" />
<img width="938" height="400" alt="resultado final" src="https://github.com/user-attachments/assets/03eee37a-1faf-4a6d-9957-aa500a4ae350" />
<img width="716" height="316" alt="8-9" src="https://github.com/user-attachments/assets/15150316-4064-4a3f-8933-ee8849bba355" />


### **3.2 Dê um nome ao projeto**

Digite um nome para o seu projeto.

Selecione:

- **Public**
- **Add a README file \*importante**
- **se quiser adicione uma licença**

Clique em **Create repository**.

imagem 11

<img width="282" height="313" alt="repo scitec" src="https://github.com/user-attachments/assets/ba7163bc-222a-43c4-8a25-c0d623fe137e" />

🎉 **Terceira etapa concluída!** Repositório do projeto criado com sucesso. O espaço para organizar seu trabalho está pronto! 🚀

-----

## **4. Preparar o conteúdo do projeto**

Escolha um pequeno texto autoral sobre um projeto que você já realizou ou está realizando ou apenas para entendimento inicial use o modelo que disponibilizamos abaixo. Você podera editar quantas vezes quiser.

-----

### **4.1 Transformar o seu documento em Markdown com IA**

Nesta etapa, você vai utilizar a Inteligência Artificial para converter e formatar o texto do seu projeto acadêmico no padrão Markdown.

#### **Passo a passo para acessar a Inteligência Artificial:**

1. **Abra uma nova aba no seu navegador de internet.**
2. **No canto superior direito da página do Google, clique no ícone de aplicativo (os pontinhos) e selecione a opção Gemini.**
   - ***Alternativa:*** **Digite diretamente o endereço gemini.google.com no seu navegador.**
3. **Clique em Novo Chat no painel da esquerda.**
4. **Escolha uma das opções de instrução (*****prompts*****) abaixo, copie o texto, cole na caixa de mensagem do chat e envie para a IA.**

Transforme o texto abaixo em um README em Markdown para um projeto acadêmico.

Não invente informações e preserve o conteúdo original. Apenas me devolva o texto abaixo com a marcação.

Texto:

\[COLE SEU TEXTO AQUI\]

OU  alternativamente use o texto de exemplo abaixo

Transforme o texto abaixo em um README em Markdown para um projeto acadêmico.

Não invente informações e preserve o conteúdo original.

**Nome do projeto:  
**Meu Portfólio Digital

**Objetivo:  
**Criar uma forma simples de organizar informações, dar visibilidade à minha produção acadêmica, registrar meu progresso e publicar meus projetos academicos.

**Descrição:  
**Este projeto foi desenvolvido como uma atividade prática para aplicar conhecimentos de organização, documentação e apresentação de informações.

**Tecnologias utilizadas:  
**\<\> Markdown **

|  |  |
| :- | :- |
| **VI SciTec ** | **PORTFÓLIO 4.0: INTRODUÇÃO À ORGANIZAÇÃO DE PROJETOS E VISIBILIDADE COM GITHUB ** |
| **Atividade** | **Status** |
| Criar o Perfil no GitHub | 🟢 Concluído |
| Criar o Profile README | 🟢 Concluído |
| Criar o repositório do projeto | 🟡 Em andamento |
| Criar e editar o README | 🟡 Em andamento |
| Criar a Wiki | ⚪ A realizar |
| Adicionar o link da Wiki ao README | ⚪ A realizar |
| Adicionar o projeto ao Profile README | ⚪ A realizar |
| Testar os links e revisar o projeto | ⚪ A realizar |

**Copie o resultado em Markdown**.

Vai ficar assim:

\# Meu Portfólio Digital

\#\# Objetivo

Criar uma forma simples de organizar informações, dar visibilidade à minha produção acadêmica, registrar meu progresso e publicar meus projetos academicos.

\#\# Descrição

Este projeto foi desenvolvido como uma atividade prática para aplicar conhecimentos de organização, documentação e apresentação de informações.

\#\# Tecnologias utilizadas

\* Markdown
---

\*\*VI SciTec\*\*  
\*\*PORTFÓLIO 4.0: INTRODUÇÃO À ORGANIZAÇÃO DE PROJETOS E VISIBILIDADE COM GITHUB\*\*
---

\#\# Atividades

| Atividade | Status |
| :--- | :--- |
| Criar o Perfil no GitHub | 🟢 Concluído |
| Criar o Profile README | 🟢 Concluído |
| Criar o repositório do projeto | 🟡 Em andamento |
| Criar e editar o README | 🟡 Em andamento |
| Criar a Wiki | ⚪ A realizar |
| Adicionar o link da Wiki ao README | ⚪ A realizar |
| Adicionar o projeto ao Profile README | ⚪ A realizar |
| Testar os links e revisar o projeto | ⚪ A realizar |

🎉 **Quarta etapa concluída!** Repositório e documentação estruturados com sucesso. Sua Wiki está pronta e organizada em Markdown! 📚

-----

## **5. Criar a Wiki**

Dentro do repositório, clique em:

**Wiki**

imagem 12
<img width="941" height="219" alt="clique em wiki" src="https://github.com/user-attachments/assets/e2905018-2c02-42be-91ca-2a41d0ed3b33" />

Clique em:

**Create the first page**

### **Adicione um Título**

Cole o conteudo em markdown gerado pela IA na etapa anterior.

Impotante estar na aba write.

- imagem 13

<img width="686" height="346" alt="criar pag wiki write" src="https://github.com/user-attachments/assets/86777ccd-7676-43ef-8b27-fb9f30fee86d" />

Na aba preview confira o resiltado  e se estiver tudo certo clique em Save Page.

imagem 14


<img width="326" height="362" alt="wiki preview e save" src="https://github.com/user-attachments/assets/fe7d0397-5999-41a8-b276-7d14b6c6cc58" />

Copie o endereço da págin

imagem 15


<img width="755" height="24" alt="endereço da wiki" src="https://github.com/user-attachments/assets/2ccd1155-e953-4a39-9e41-2f0940252aee" />


-----

## **6. Criar o link da documentção|wiki no readme do projeto.**

No menu superior da página do repositório, clique na aba **\< \> Code** (a primeira opção à esquerda) e clique no icone de edição.

Escolha a aba

No final do README, adicione:

\[Documentação do projeto\](LINK DA WIKI)

Substitua LINK DA WIKI pelo endereço copiado.

Exemplo:

\[Exemplo de documentação do projeto\](https://github.com/YeddaMC/VI-SciTec---PORTF-LIO-4.0-INTRODU-O-ORGANIZA-O-DE-PROJETOS-E-VISIBILIDADE-COM-GITHUB-/wiki/Criando-a-documenta%C3%A7%C3%A3o.)

Clique em **Commit changes**.

Clique no link para verificar se a Wiki abre corretamente.

imagem 16

🎉Mais uma etapa concluída. Agora você já tem um perfil com profile personalizado, uma wiki documentando o seu projeto
A maneira como você se comunica atraves do seu perfil também é importante.😉

-----

## **7. Adicionar o projeto ao seu perfil**

Copie o endereço do seu repositório.

Exemplo:

https://github.com/usuario/meu-primeiro-projeto

Volte ao seu **Profile README**.

Clique em **Edit**.

Adicione:

\#\# Meus projetos

\[Meu projeto\](LINK\_DO\_REPOSITORIO)

Substitua LINK\_DO\_ REPOSITÓRIO pelo endereço do seu projeto.

Clique em **Commit changes**.Clique em **Commit changes**.

### **2.5 Verifique seu perfil**

Acesse seu perfil novamente.

O conteúdo do README deverá aparecer no seu perfil.

-----

## **8. Resultado final**

Seu perfil deverá permitir o seguinte caminho:

**Perfil → Projeto → README → Wiki**

### **Checklist**

☐ Conta criada  
☐ Profile README criado  
☐ Repositório do projeto criado  
☐ Texto autoral preparado  
☐ Texto convertido para Markdown  
☐ README do projeto criado  
☐ Wiki criada  
☐ Link do README para a Wiki criado  
☐ Projeto adicionado ao Profile README  
☐ Links testados