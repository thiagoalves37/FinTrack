# Guia Geral, Hospedagem (Render) e Central de Dúvidas da Equipe — FinTrack

> **DOCUMENTO INTERNO DE APOIO E PASSAGEM DE BASTÃO DA EQUIPE:**  
> Deixei este guia pronto antes de passar a responsabilidade do repositório para o Thiago (`@thiagoalves37`), reunindo tudo o que vocês vão precisar para rodar o projeto, hospedar do zero no Render, conectar o banco de dados e resolver qualquer erro sem depender de mim e sem ficar nenhuma lacuna.  
> *(Lembrete importante: este aqui é um guia interno nosso. Nos documentos oficiais que a professora avalia — como `README.md` e `docs/manual-tecnico-parcial.md` — mantenham sempre o texto técnico limpo e **sem emojis**).*

---

## Sumário Rápido (Qual é a sua dúvida?)

1. [Integrantes e Visão Geral do Projeto](#1-integrantes-e-visão-geral-do-projeto)
2. [Mapa Completo do Código e Como o App Funciona por Dentro](#2-mapa-completo-do-código-e-como-o-app-funciona-por-dentro)
3. [Como Rodar no Computador e Como Instalar Pacotes sem Quebrar Nada](#3-como-rodar-no-computador-e-como-instalar-pacotes-sem-quebrar-nada)
4. [Tudo sobre o Render, PWA e Hospedagem (Explicado em Cada Detalhe)](#4-tudo-sobre-o-render-pwa-e-hospedagem-explicado-em-cada-detalhe)
   - [4.1 O que é o Render e o que faz CADA opção do menu `New +`](#41-o-que-é-o-render-e-o-que-faz-cada-opção-do-menu-new-)
   - [4.2 Por que eu tinha colocado o FinTrack como `Static Site`?](#42-por-que-eu-tinha-colocado-o-fintrack-como-static-site)
   - [4.3 Passo a passo completo para hospedar o Frontend / PWA (`Static Site`)](#43-passo-a-passo-completo-para-hospedar-o-frontend--pwa-static-site)
   - [4.4 Como funciona o Auto-Deploy, onde ver erros (Logs) e o cache do PWA no celular (`sw.js`)](#44-como-funciona-o-auto-deploy-onde-ver-erros-logs-e-o-cache-do-pwa-no-celular-swjs)
   - [4.5 Passo a passo para a Entrega Final: Hospedar o Backend (`Web Service`) + MongoDB Atlas e ligar os dois](#45-passo-a-passo-para-a-entrega-final-hospedar-o-backend-web-service--mongodb-atlas-e-ligar-os-dois)
5. [Sobre a Transferência do Repositório no GitHub (O que muda para o grupo)](#5-sobre-a-transferência-do-repositório-no-github-o-que-muda-para-o-grupo)
6. [Fluxo de Git em Equipe e Como Resolver Conflitos sem Desespero](#6-fluxo-de-git-em-equipe-e-como-resolver-conflitos-sem-desespero)
7. [Roteiro do que Falta para a Entrega Final + Regras do Banco e Backlog](#7-roteiro-do-que-falta-para-a-entrega-final--regras-do-banco-e-backlog)
8. [Perguntas Frequentes e Solução de Erros Comuns (FAQ Completo)](#8-perguntas-frequentes-e-solução-de-erros-comuns-faq-completo)

---

## 1. Integrantes e Visão Geral do Projeto

### Equipe
- **Gabriel de Almeida Rezende Nunes** (`@gabrielrezendenunes`)
- **Guilherme de Oliveira Ferreira** (`@Guix009`)
- **João Pedro Penna de Oliveira Silva** (`@joaopedropenna`)
- **João Vitor Dias de Almeida** (`@JoaoVitorDias-prog`)
- **Thiago Alves do Nascimento** (`@thiagoalves37`)
- **Thúlio da Silva Alves** (`@TLmistico`)

### Tecnologias Reais Utilizadas (cuidado para não colocar versões erradas nos documentos!)

| Camada | Tecnologia e Versão Exata | Onde conferir |
|---|---|---|
| **Frontend / PWA** | React Native `0.76.5`, React `18.3.1`, Expo SDK `52` (`~52.0.0`), React Native Web `~0.19.13` | `frontend/package.json` |
| **Backend (API REST)** | Node.js `>= 18` (`24.x LTS` no Render), Express `4.21.2`, CORS `2.8.5`, dotenv `16.4.5` | `backend/package.json` |
| **Banco de Dados** | MongoDB + Mongoose `8.8.2` | `backend/package.json` |
| **Prototipação** | Figma | Protótipo das telas |
| **Hospedagem Web** | Render (Static Site gratuito para o PWA; suporta Web Service para a API) | Painel do Render |

---

## 2. Mapa Completo do Código e Como o App Funciona por Dentro

O projeto usa arquitetura **Monorepo** (uma única pasta raiz contendo `frontend/`, `backend/` e `docs/`):

```text
FinTrack/
├── package.json                        # Atalhos da raiz (npm run install:all, npm run web, npm run backend)
├── README.md                           # Apresentação oficial do projeto (SEM emojis!)
│
├── frontend/                           # Aplicativo React Native / Expo / Web PWA
│   ├── App.js                          # Casca do celular, pilha de navegação e seletor temporário Filho / Pais
│   ├── app.json                        # Configurações do Expo SDK 52 e metadados Web
│   ├── package.json                    # Dependências do frontend
│   ├── public/                         # Arquivos públicos copiados para o site/PWA final:
│   │   ├── index.html                  # HTML base do PWA + registro do Service Worker
│   │   ├── manifest.json               # Nome, cores e ícones para instalar o app no celular
│   │   ├── sw.js                       # Service Worker do PWA (CONTROLA O CACHE DO CELULAR!)
│   │   ├── icon-192.png / icon-512.png # Ícones do aplicativo instalado
│   │   └── videos/                     # Vídeos .mp4 gerados por IA e capas (.png) da tela inicial
│   └── src/
│       ├── context/
│       │   └── FinanceContext.js       # "Cérebro" do frontend: saldo, metas, quizzes, notificações e chamadas à API
│       ├── data/
│       │   └── conteudo.js             # Vídeos da Home, as 8 aulas do YouTube + perguntas dos quizzes, níveis e dicas
│       ├── utils/
│       │   └── formatadores.js         # Formatação de moeda (R$), datas e horas
│       ├── components/
│       │   ├── BottomNavBar.js         # Barra inferior (Início, Metas, Aprender, Perfil)
│       │   ├── NotificacaoItem.js      # Card visual de uma notificação
│       │   ├── PlayerVideoIA.js        # Player nativo dos vídeos .mp4 da seção "Aprender Finanças"
│       │   ├── ScreenHeader.js         # Cabeçalho padrão com botão de voltar
│       │   ├── Sheet.js                # Modal/gaveta que sobe da parte inferior da tela
│       │   └── Toast.js                # Aviso rápido flutuante de sucesso ou erro
│       └── screens/
│           ├── HomeScreen.js           # Tela inicial do filho (saldo, ofensiva, metas, dicas, vídeos IA e sino)
│           ├── MetasScreen.js          # Criação, depósito e exclusão de metas de poupança
│           ├── NovaDespesaScreen.js    # Teclado numérico para o filho pedir aprovação de um gasto
│           ├── ConfirmacaoScreen.js    # Confirmação após enviar pedido de despesa
│           ├── AprenderScreen.js       # Aulas no YouTube + Mini-Quiz obrigatório (2/3 acertos) + Recompensas
│           ├── PerfilScreen.js         # Perfil do filho, últimos pedidos e menu de configurações
│           ├── NotificacoesScreen.js   # Histórico completo e filtros de notificações do filho
│           ├── OfensivaScreen.js       # Calendário e registro diário do foguinho (streak)
│           ├── SegurancaScreen.js      # Tela de segurança/PIN demonstrativa
│           ├── AjudaScreen.js          # Perguntas frequentes dentro do app
│           ├── SobreScreen.js          # Informações institucionais do app para o usuário final
│           └── PainelPaisScreen.js     # Área do Responsável (RF08): aprovar/negar gastos, limite e sino de notificações
│
├── backend/                            # API REST (Node.js + Express + Mongoose)
│   ├── .env.example                    # Modelo das variáveis PORT, MONGODB_URI e NODE_ENV
│   ├── package.json                    # Dependências do backend
│   └── src/
│       ├── server.js                   # Ponto de entrada da API na porta 3000 (/api/health, /api/transacoes, etc.)
│       ├── config/
│       │   └── db.js                   # Conexão Mongoose com o MongoDB (usa MONGODB_URI)
│       ├── models/                     # Schemas das 4 coleções do MongoDB:
│       │   ├── Usuario.js              # Responsável e Dependente (vinculados por responsavelId + controlePais)
│       │   ├── Conta.js                # Saldo financeiro vinculado a usuarioId
│       │   ├── Transacao.js            # Receitas/despesas, statusAprovacao e aprovadaEm
│       │   └── Meta.js                 # Objetivos financeiros vinculados a usuarioId
│       ├── controllers/                # Regras de negócio da API:
│       │   ├── transacaoController.js  # Listar e criar transações validando usuário e conta
│       │   ├── aprovacaoController.js  # Pendentes, aprovar (debitando saldo), negar e configurar limite diário
│       │   └── metaController.js       # Listar e criar metas
│       └── routes/                     # Definição dos endpoints HTTP:
│           ├── transacaoRoutes.js      # GET / e POST / (com middleware validarTransacao)
│           ├── aprovacaoRoutes.js      # GET /pendentes, PATCH /limite/:dependenteId, PATCH /:id/aprovar e /:id/negar
│           └── metaRoutes.js           # GET / e POST /
│
└── docs/                               # Documentação acadêmica e técnica do projeto
    ├── manual-tecnico-parcial.md       # Manual técnico oficial (Arquitetura + Referência da API + Rastreabilidade)
    ├── estrutura-banco-dados.md        # Explicação das 7 classes UML vs. 4 coleções Mongoose
    ├── product-backlog.csv             # Backlog oficial (itens 1 a 13, MoSCoW e LGPD art. 14)
    ├── roteiro-testes-api.md           # Comandos curl para testar a API
    ├── api-requests.http               # Requisições prontas para a extensão REST Client do VS Code
    └── guia-e-duvidas-da-equipe.md     # Este guia interno da equipe
```

### Tabela rápida: "Onde eu mexo se precisar..."
- **Mudar perguntas do quiz, links do YouTube, dicas ou recompensas:** `frontend/src/data/conteudo.js`
- **Mudar saldo inicial, lógica de pontos ou conexão do app com a API:** `frontend/src/context/FinanceContext.js`
- **Substituir o botão `Filho / Pais` por uma tela de Login na entrega final:** `frontend/App.js`
- **Criar rota de Login/Cadastro no servidor:** criar `usuarioController.js` e `usuarioRoutes.js` em `backend/src/` e registrar em `backend/src/server.js`
- **Forçar atualização do cache do app instalado no celular:** mudar `CACHE_NAME` na linha 1 de `frontend/public/sw.js`

### 3 detalhes da arquitetura que eu montei e que vocês precisam entender antes de editar

1. **Não confundam "Aprender Finanças" com "Aprender & Recompensas":**
   - **Aprender Finanças (na `HomeScreen.js`):** são os **4 vídeos curtos `.mp4` próprios criados com IA** (`mesada.mp4`, `orcamento.mp4`, `investir.mp4`, `consumo.mp4`) que ficam salvos dentro de `frontend/public/videos/` e tocam direto dentro do aplicativo usando o componente `PlayerVideoIA.js`. Não apaguem essa pasta `public/videos/`!
   - **Aprender & Recompensas (na aba `AprenderScreen.js`):** são os **8 temas educativos que redirecionam para o YouTube** e exigem que o dependente responda ao **mini-quiz obrigatório de 3 perguntas** (precisa acertar pelo menos **2 de 3** para ganhar `+50 pts`). Toda vez que o dependente responde o quiz, o sistema envia automaticamente um registro com a nota dele para o **sino da Central de Notificações do Responsável** (`PainelPaisScreen.js`).

2. **Como funciona a navegação entre telas sem biblioteca externa (`frontend/App.js`):**
   - Para evitar conflitos de versão do React Navigation na Web/PWA e manter aquela moldura responsiva de celular tanto no computador quanto no smartphone, eu criei uma **pilha de navegação simples direto no `frontend/App.js`** (`pilha`, `navegar('NomeDaTela', params)` e `voltar()`).
   - Se precisarem criar uma tela nova (ex.: `LoginScreen.js`), basta criar o arquivo em `frontend/src/screens/LoginScreen.js`, importar no topo do `frontend/App.js` e adicionar um `case 'Login':` dentro do `renderChildScreen()` (ou mostrar antes do `activeRole` enquanto não houver usuário logado).

3. **Como abrir modais/janelas dentro do celular sem estourar a moldura (`Sheet.js` e `Toast.js`):**
   - Sempre que precisarem abrir um formulário ou aviso rápido, **não usem `Alert.alert` nativo** (no navegador web o `Alert.alert` do React Native às vezes não faz nada ou abre um popup feio do navegador). Usem o componente `<Sheet visivel={...} onClose={...} titulo="...">` para janelas e `mostrarToast('Mensagem!')` (do `useFinance()`) para avisos!

---

## 3. Como Rodar no Computador e Como Instalar Pacotes sem Quebrar Nada

### Pré-requisitos
Tenha instalado no computador o **Node.js 18+** (https://nodejs.org/pt-br) e o **Git** (https://git-scm.com).

### Onde digitar os comandos
1. Abra a pasta `FinTrack` no **VS Code**.
2. No menu superior, clique em **Terminal > New Terminal** (ou pressione `` Ctrl + ' ``).
3. Confirme que o terminal está na pasta raiz `FinTrack`.

### Método Rápido (direto da pasta raiz `FinTrack`)

#### Passo 1 — Instalar todas as dependências (na 1ª vez ou quando alguém adicionar pacote novo)
```bash
npm run install:all
```
*(Esse comando entra sozinho em `frontend/` e `backend/` e roda `npm install` nos dois).*

#### Passo 2 — Rodar o Frontend no navegador (Terminal 1)
```bash
npm run web
```
- O Expo iniciará o **Metro Bundler** e mostrará no terminal: `Waiting on http://localhost:8081`.
- Abra `http://localhost:8081` no navegador (caso não abra sozinho).

#### Passo 3 — Rodar o Backend em paralelo (Terminal 2)
1. Clique no ícone **`+`** no canto direito do painel de terminal do VS Code para abrir um **segundo terminal** (deixe o Terminal 1 rodando!).
2. No segundo terminal, rode:
```bash
npm run backend
```
- O servidor iniciará na porta `3000`: `http://localhost:3000/api/health`.

### Método Manual (entrando em cada subpasta separadamente)
Se preferir entrar pasta por pasta:
- **Para o Frontend:** `cd frontend` -> `npm install` -> `npm run web`
- **Para o Backend:** `cd backend` -> `npm install` -> `npm run dev`

### CUIDADO AO INSTALAR BIBLIOTECAS NOVAS (Regra do Monorepo!)
Nunca rodem `npm install nome-de-pacote` solto na pasta raiz `FinTrack/` (e nunca rodem `npm install ..`)!
- Se o pacote novo for para a **API / servidor** (ex.: `bcryptjs`, `jsonwebtoken`):
  ```bash
  cd backend
  npm install bcryptjs jsonwebtoken
  ```
- Se o pacote novo for para o **Aplicativo / telas**: entrem em `frontend` e usem **`npx expo install`** em vez de `npm install` comum, porque o Expo escolhe automaticamente a versão compatível com o **SDK 52** sem quebrar o app:
  ```bash
  cd frontend
  npx expo install nome-do-pacote
  ```

### Como testar o Backend em 1 clique sem nem abrir o Frontend
Eu e o Guilherme já deixamos o arquivo **`docs/api-requests.http`** pronto!
1. No VS Code, vá na aba de **Extensões** (ícone de quadradinhos na esquerda) e instale a extensão gratuita **`REST Client`** (autor: *Huachao Mao*).
2. Com o `npm run backend` ligado, abra o arquivo `docs/api-requests.http`.
3. Vai aparecer um botãozinho escrito **`Send Request`** em cima de cada rota (`GET /api/health`, `POST /api/transacoes`, `POST /api/metas`, etc.). É só clicar nele que o VS Code mostra a resposta JSON da API ao lado, sem precisar instalar Postman!

### Importante entender: como o Frontend conversa com o Backend?
- No arquivo `frontend/src/context/FinanceContext.js`, a constante `API_BASE_URL` procura a variável `process.env.EXPO_PUBLIC_API_URL`. Se ela não existir, o app tenta chamar `http://localhost:3000`.
- **Modo de contingência (reserva local):** se o backend não estiver rodando (ou se estiver sem MongoDB conectado e retornar erro `503`), o `FinanceContext.js` **não deixa a tela travar**: ele executa a ação na memória do navegador para que todas as telas possam ser demonstradas. Porém, tudo que é feito apenas na memória do navegador volta ao estado inicial se você der `F5`.

---

## 4. Tudo sobre o Render, PWA e Hospedagem (Explicado em Cada Detalhe)

Como passei o repositório para o Thiago e encerrei a hospedagem que ficava vinculada à minha conta pessoal do Render, escrevi esta seção explicando **absolutamente tudo do zero**. Mesmo quem nunca ouviu falar no Render vai conseguir subir o Frontend e o Backend sem travar em nenhuma tela.

---

### 4.1 O que é o Render e o que faz CADA opção do menu `New +`

O **Render** é um serviço de hospedagem em nuvem que se conecta direto ao nosso GitHub (use sempre https://dashboard.render.com/register para criar conta ou https://dashboard.render.com para abrir o painel). Em vez de a gente precisar alugar um servidor Linux e configurar tudo na mão, o Render puxa o código do GitHub, compila e gera um link público com `https://...onrender.com`.

Quando vocês criarem uma conta no Render e clicarem no botão **`New +`** (no canto superior direito do painel), vão aparecer **6 opções diferentes**. Muita gente erra aí porque os nomes são parecidos, então aqui está o que cada uma realmente faz e quais usamos no FinTrack:

1. **`Static Site` (Site Estático) — USAMOS PARA O FRONTEND (`pasta frontend/`):**
   - **O que é:** serve páginas e arquivos prontos para o navegador (HTML, CSS, JavaScript compilado, ícones PNG e os vídeos `.mp4`).
   - **Como funciona no nosso projeto:** o Render entra na pasta `frontend/`, roda o comando do Expo que converte o aplicativo React Native em um site (`npx expo export -p web`), pega a pasta `dist` gerada e coloca no ar em uma rede global (CDN).
   - **Vantagens:** é **100% gratuito para sempre** (nem pede cartão), suporta **PWA** (instalar na tela inicial do celular) e **nunca "dorme"** — qualquer pessoa que clicar no link abre o app em menos de 1 segundo.
   - **Limitação:** ele **não roda servidor Node.js/Express** em tempo de execução. Ele só entrega a interface visual para o navegador do usuário.

2. **`Web Service` (Serviço Web / Servidor) — USAREMOS PARA O BACKEND (`pasta backend/`):**
   - **O que é:** um servidor Linux de verdade que fica ligado rodando um processo contínuo e escutando uma porta HTTP — exatamente o nosso `backend/src/server.js` (Node.js + Express).
   - **Quando usar:** na **Entrega Final**, quando vocês quiserem que as rotas `/api/transacoes`, `/api/metas`, `/api/aprovacoes` e o futuro `/api/auth/login` rodem na internet conectados ao **MongoDB Atlas**.
   - **Plano gratuito e o detalhe da "hibernação" (Cold Start):** o *Web Service* tem a opção **Free** (gratuita), mas o Render desliga temporariamente servidores gratuitos que passam **15 minutos sem receber nenhum acesso**. Quando alguém acessa depois desse tempo, a **primeira** requisição demora cerca de **30 a 50 segundos** enquanto o Render liga o servidor de novo; depois que acorda, fica rápido normal.

3. **`Private Service` (Serviço Privado) — NÃO USAR:**
   - É parecido com o *Web Service*, mas **não gera link público na internet** (só aceita conexões internas dentro da rede privada do Render) e **não tem plano gratuito**. Se colocarem o backend aqui, o aplicativo no celular ou navegador nunca vai conseguir acessar a API.

4. **`Background Worker` (Processo de Fila) — NÃO USAR:**
   - Serve apenas para robôs de fila em segundo plano que não têm URL nem respondem HTTP, além de ser pago.

5. **`Cron Job` (Tarefa Agendada) — NÃO USAR:**
   - Serve apenas para rodar um script com hora marcada (ex.: "rodar meia-noite e desligar") e também é pago.

6. **`Postgres` e `Key Value` (Bancos internos do Render) — NÃO USAR:**
   - O banco `Postgres` do Render é **SQL** (e no plano grátis **ele expira e apaga o banco inteiro após 30 dias**!), e `Key Value` é cache Redis. Como a nossa arquitetura usa **MongoDB (NoSQL com Mongoose)**, o nosso banco na nuvem deve ser criado no **MongoDB Atlas** (que tem plano gratuito permanente `M0`), e **não** nesses bancos do Render.

---

### 4.2 Por que eu tinha colocado o FinTrack como `Static Site`?

Eu escolhi hospedar o projeto como **`Static Site`** durante a entrega parcial por **4 motivos técnicos bem específicos** que vale vocês saberem (inclusive caso a professora pergunte na apresentação):

1. **Resolver o bloqueio do Expo Go no celular:** o nosso projeto usa **Expo SDK 52**, enquanto o aplicativo *Expo Go* da Play Store e da App Store atualizou para o **SDK 58**. Por causa disso, escanear o QR Code pelo Expo Go dava erro de incompatibilidade. Ao exportar o `frontend/` para web e hospedar como **Static Site + PWA** no Render, qualquer celular Android ou iPhone pôde abrir o link no navegador e instalar o FinTrack na tela inicial com ícone próprio e tela cheia, sem depender do Expo Go.
2. **Abertura instantânea para avaliação da professora:** como um *Static Site* nunca entra em hibernação no plano gratuito, eu tinha certeza de que, não importava o dia ou horário em que a professora abrisse o link, o app carregaria na hora sem ficar 50 segundos numa tela em branco esperando servidor acordar.
3. **O `FinanceContext.js` já tinha contingência local pronta:** como na entrega parcial o Login e a conexão em produção com o MongoDB Atlas ainda ficariam para a entrega final, eu programei o `frontend/src/context/FinanceContext.js` para ter reserva local em memória no navegador. Assim, mesmo com o Render rodando apenas o *Static Site* (sem o servidor `backend/` na nuvem), todos os fluxos — pedir despesa, aprovar no painel dos pais, criar metas, ver os vídeos `.mp4` de IA, responder o mini-quiz das aulas do YouTube e receber notificações — funcionavam 100% na demonstração.
4. **No Render, Frontend e Backend ficam separados mesmo na versão final:** muita gente acha que depois precisa "apagar o Static Site e jogar tudo num Web Service". **Não é assim!** A arquitetura correta no Render para o nosso Monorepo é manter **dois serviços separados apontando para o mesmo repositório do GitHub**:
   - **Serviço 1 (`Static Site`):** aponta para a pasta `frontend` (entrega o aplicativo/PWA rápido e sem dormir).
   - **Serviço 2 (`Web Service`):** aponta para a pasta `backend` (roda a API Express conectada ao MongoDB Atlas).

---

### 4.3 Passo a passo completo para hospedar o Frontend / PWA (`Static Site`)

Agora que o repositório está na conta do Thiago (`https://github.com/thiagoalves37/FinTrack`), o ideal é o próprio Thiago (ou quem ficar responsável pelo deploy com acesso de colaborador ao repositório) criar a hospedagem na sua conta do Render. Leva menos de 3 minutos:

#### Passo 1 — Criar a conta pelo LINK DIRETO e conectar o GitHub
> **ATENÇÃO — Problema ao criar conta pela página inicial do Render:**  
> Quando eu fui criar minha conta entrando pela página inicial (`render.com`), o botão de cadastro da home bugava/não redirecionava direito. **Não tentem criar pela home!** Cliquem direto no link de registro do painel abaixo, que já cai direto na tela de criação de conta:
> - **Link direto para criar a conta:** https://dashboard.render.com/register  
> - **Link direto para entrar no painel (depois de criada):** https://dashboard.render.com  
> *(Dica extra: se o navegador de vocês estiver traduzindo a página automaticamente para português ou com AdBlock muito agressivo, desativem a tradução/bloqueador nessa aba na hora de clicar no botão do GitHub para não travar o redirecionamento).*

1. Abra direto **https://dashboard.render.com/register**.
2. Clique no botão **`GitHub`** (para criar a conta já vinculada ao GitHub — não crie com e-mail/senha separado, porque entrando com o GitHub a permissão de deploy já fica conectada na hora).
3. Quando o GitHub perguntar a quais repositórios o Render pode ter acesso, autorize todos ou selecione especificamente o repositório **`FinTrack`**.

#### Passo 2 — Criar o `Static Site`
1. No painel principal (*Dashboard*) do Render, clique em **`New +`** (canto superior direito) e clique em **`Static Site`**.
2. Na lista de repositórios do GitHub, clique em **`FinTrack`** (ou `thiagoalves37/FinTrack`).
3. Preencha cada campo do formulário **exatamente** como na tabela abaixo:

| Campo na tela do Render | Valor exato para digitar/escolher | Atenção máxima neste detalhe! |
|---|---|---|
| **Name** | `fintrack-app` *(ou `fintrack-ubm`)* | Esse nome vira o link final: `https://fintrack-app.onrender.com`. Se o nome já existir no Render global, coloque um sufixo tipo `fintrack-pei3`. |
| **Project / Environment** | *(Pode deixar em branco)* | É só organização visual de pastas dentro do Render, não afeta nada. |
| **Branch** | `main` | Faz o Render publicar sempre a versão oficial aprovada na `main`. |
| **Root Directory** | `frontend` | **NÃO ESQUEÇAM ESTE CAMPO!** Como nosso repositório é um Monorepo, o Expo fica dentro de `frontend/`. Se deixar em branco, o Render vai tentar rodar na raiz e o build vai falhar! |
| **Build Command** | `npm install && npx expo export -p web` | Instala todos os pacotes do frontend e manda o Expo gerar o site estático otimizado dentro de `frontend/dist`. |
| **Publish Directory** | `dist` | Como o `Root Directory` já é `frontend`, basta escrever `dist` (não escreva `frontend/dist`, senão ele procura `frontend/frontend/dist`!). |

4. *(Variáveis de Ambiente)* Se vocês ainda estiverem subindo só o Frontend sem o Backend na nuvem, podem deixar **Environment Variables** vazio. Se já tiverem subido o Backend (seção 4.5), adicionem aqui `EXPO_PUBLIC_API_URL` com o link do backend.
5. Clique no botão final **`Deploy Static Site`**.

#### Passo 3 — Acompanhar o primeiro Build e configurar a regra de `Rewrite`
1. O Render vai abrir uma tela preta de terminal mostrando o progresso:
   - `Cloning from https://github.com/.../FinTrack`
   - `Installing dependencies with npm...`
   - `Running build command 'npm install && npx expo export -p web'...`
   - `Starting Metro Bundler` -> `Exported: dist` -> `Uploading build...` -> **`Your site is live`**!
2. *(Obs.: se aparecer no log `21 vulnerabilities` do `npm`, podem ignorar — são avisos internos normais de subpacotes de desenvolvimento do CLI do Expo SDK 52 e não impedem nem afetam o site).*
3. Assim que ficar **Live**, olhe no menu lateral esquerdo desse serviço no Render e clique em **`Redirects/Rewrites`**:
   - Clique em **`Add Rule`** e preencha:
     - **Source:** `/*`
     - **Destination:** `/index.html`
     - **Action:** `Rewrite` *(atenção: escolha **Rewrite**, e não Redirect!)*
   - Clique em **Save Changes**. Isso garante que, se alguém atualizar a página em qualquer endereço interno do PWA, o Render sempre entregue o `index.html` do aplicativo em vez de dar erro `404 Not Found`.

#### Passo 4 — Atualizar o link novo na documentação do projeto
Como eu removi o link antigo (`fintrack-kiyt.onrender.com`), assim que o novo `Static Site` de vocês gerar a nova URL (ex.: `https://fintrack-app.onrender.com`), atualizem esse endereço em **4 lugares**:
1. Na seção **About (Sobre)**, clicando no ícone de engrenagem na barra lateral direita da página inicial do repositório no GitHub (campo *Website*).
2. No arquivo `README.md`.
3. No cabeçalho do arquivo `docs/manual-tecnico-parcial.md` (linha *Versão publicada (PWA)*).
4. Na coluna de observação do **item 7** em `docs/product-backlog.csv`.

---

### 4.4 Como funciona o Auto-Deploy, onde ver erros (Logs) e o cache do PWA no celular (`sw.js`)

#### Auto-Deploy (Atualização Automática)
Depois que o `Static Site` estiver criado uma vez, vocês **não precisam entrar no Render toda hora**:
- Toda vez que alguém fizer **Merge de um Pull Request na `main`** (ou `git push origin main`), o GitHub avisa o Render sozinho.
- O Render refaz o build em cerca de **1 minuto** e atualiza o site no ar automaticamente.

#### Como testar no seu PC antes para nunca quebrar o Render
Antes de mandar código do frontend para a `main`, rode no terminal do VS Code:
```bash
cd frontend
npx expo export -p web
```
Se terminar escrito `Exported: dist` sem erro vermelho, é 100% garantido que o build no Render vai passar! *(E não se preocupe com a pasta `frontend/dist` que aparecer no seu computador: ela já está listada no `.gitignore`, então nunca sobe lixo para o GitHub).*

Se algum dia o Render mostrar status **`Deploy failed`** em vermelho:
1. Abra o painel do Render -> clique no serviço -> clique em **`Events`** e abra o **`Deploy failed`** para ver o **Log**.
2. Role até as linhas finais do erro: quase sempre foi algum arquivo importado com letra maiúscula/minúscula diferente (o Windows ignora maiúsculas em nomes de arquivo, mas o servidor do Render é **Linux** e diferencia `HomeScreen.js` de `homescreen.js`!).
3. Se precisar forçar uma recompilação do zero no Render, clique no botão **`Manual Deploy`** (canto superior direito do serviço) e escolha **`Clear build cache & deploy`**.

#### REGRA DE OURO DO CELULAR — O Cache do PWA (`frontend/public/sw.js`)
Prestem muita atenção nisso porque eu bati cabeça com isso quando ajustei o layout para celular:
- Para o aplicativo poder ser instalado na tela inicial do Android e do iPhone como PWA, eu criei o Service Worker em **`frontend/public/sw.js`**.
- Na **linha 1** desse arquivo está escrito:
  ```javascript
  const CACHE_NAME = 'fintrack-pwa-v8';
  ```
- O navegador do celular salva os arquivos do PWA nesse cache. Se vocês mudarem uma tela, derem push na `main` e esquecerem de mudar esse nome, **no celular de quem já abriu antes pode continuar aparecendo a versão velha**!
- **Solução simples:** sempre que forem publicar uma mudança visual na `main`, abram `frontend/public/sw.js` e subam o número na linha 1 (`'fintrack-pwa-v9'`, depois `'fintrack-pwa-v10'`, etc.). Quando o `CACHE_NAME` muda, o código que deixei no `activate` do `sw.js` apaga todos os caches antigos do celular automaticamente!
- *(Em `localhost` no computador, deixei um script no `frontend/public/index.html` que desativa esse cache automaticamente para nunca atrapalhar enquanto vocês estão programando).*

---

### 4.5 Passo a passo para a Entrega Final: Hospedar o Backend (`Web Service`) + MongoDB Atlas e ligar os dois

Para a **Entrega Final**, vocês vão precisar que os dados salvem de verdade no banco em nuvem. Basta seguir estas 3 etapas na ordem:

#### Etapa A — Criar o banco gratuito no MongoDB Atlas
1. Entre em https://www.mongodb.com/cloud/atlas, crie uma conta gratuita e crie um Cluster no plano **`M0` (Free)**.
2. No menu lateral esquerdo, vá em **Security > Database Access**:
   - Clique em **Add New Database User** -> método **Password**.
   - Crie um nome de usuário (ex.: `fintrack_admin`) e uma senha contendo **apenas letras e números** (evitem `@`, `#`, `%` ou `/` na senha, porque caracteres especiais quebram o formato da URL `mongodb+srv://`).
   - Em *Database User Privileges*, deixe **Read and write to any database** e salve.
3. No menu lateral esquerdo, vá em **Security > Network Access**:
   - Clique em **Add IP Address** e clique no botão **Allow Access from Anywhere** (vai preencher `0.0.0.0/0`) -> **Confirm**.
   - **Por que isso é obrigatório?** Os servidores gratuitos do Render mudam de endereço IP o tempo todo. Se você liberar só o IP da sua casa e não liberar `0.0.0.0/0`, o backend no Render vai ser bloqueado pelo firewall do Atlas!
4. Volte em **Deployment > Database**, clique em **Connect** no seu cluster -> escolha **Drivers** (Node.js) e copie a string de conexão. Troque a senha no lugar indicado e escreva **`/fintrack`** logo antes do `?` para definir o nome do banco:
   ```text
   mongodb+srv://<usuario>:<senha>@<seu-cluster>.mongodb.net/fintrack?retryWrites=true&w=majority
   ```
   *(NUNCA colem a senha real dentro de nenhum arquivo `.md` ou `.js` que vá para o GitHub, senão o detector de segredos do GitHub abre alerta de vazamento público! A URI real só deve ser colada no arquivo `.env` local — que o `.gitignore` bloqueia — e na tela secreta de Environment Variables do Render).*

#### Etapa B — Criar o `Web Service` do Backend no Render
1. No painel do Render, clique em **`New +`** e desta vez escolha **`Web Service`** (não escolha Static Site!).
2. Conecte o mesmo repositório **`FinTrack`**.
3. Preencha os campos **exatamente** assim:

| Campo na tela do Render | Valor exato para digitar/escolher | Por quê? |
|---|---|---|
| **Name** | `fintrack-api` | Vai gerar `https://fintrack-api.onrender.com` (ou nome parecido). |
| **Region** | `Ohio (US East)` ou `Oregon` | Qualquer região padrão gratuita funciona bem. |
| **Branch** | `main` | Atualiza a API automaticamente a cada merge na `main`. |
| **Root Directory** | `backend` | **OBRIGATÓRIO!** Diz ao Render para entrar na pasta `backend/`. |
| **Runtime** | `Node` | Ambiente Node.js para rodar o Express. |
| **Build Command** | `npm install` | Instala Express, Mongoose, CORS, dotenv, etc. *(Aqui NÃO usa `nodemon`, só `npm install`)*. |
| **Start Command** | `npm start` | Executa `node src/server.js` (já configurado no `backend/package.json`). |
| **Instance Type** | **`Free`** | Seleciona o plano gratuito ($0/mês). |

4. Antes de clicar em criar, role até a seção **Environment Variables**, clique em **Add Environment Variable** e cadastre estas duas variáveis:
   - **Variável 1:** Key = `MONGODB_URI` | Value = *(cole a string real do MongoDB Atlas da Etapa A)*
   - **Variável 2:** Key = `NODE_ENV` | Value = `production`
   - *(Não precisa cadastrar `PORT`: o Render define a porta interna sozinho e o nosso `backend/src/server.js` já usa `process.env.PORT || 3000`).*
5. Clique em **`Deploy Web Service`** e acompanhe o log até aparecer:
   - `[MongoDB] Conectado: ...mongodb.net`
   - `[FinTrack Backend] Servidor rodando na porta ...`
   - **`Your service is live`**!
6. Teste abrindo no navegador: `https://URL-DO-SEU-BACKEND.onrender.com/api/health`. Se aparecer um JSON com `"status": "online"`, a API está 100% no ar!

> **Dica para o dia da apresentação final:** lembre-se que o `Web Service` gratuito dorme após 15 minutos sem uso. Dois minutos antes de começar a apresentar para a professora, abram `https://URL-DO-SEU-BACKEND.onrender.com/api/health` no celular/PC só para acordar o servidor — assim, durante a apresentação, todas as telas vão salvar e aprovar despesas instantaneamente!

#### Etapa C — Conectar o Frontend (`Static Site`) ao Backend (`Web Service`)
1. Copie a URL base do seu `Web Service` recém-criado (exemplo: `https://fintrack-api.onrender.com` — **sem colocar `/api` e sem barra `/` no final!**).
2. No painel do Render, abra o serviço **`Static Site`** do Frontend (criado na seção 4.3).
3. No menu lateral esquerdo, clique em **`Environment`** -> **Add Environment Variable**:
   - **Key:** `EXPO_PUBLIC_API_URL`
   - **Value:** `https://fintrack-api.onrender.com` *(o link exato do backend de vocês, sem `/` no final)*.
4. Clique em **Save Changes**.
5. **PASSO CRUCIAL:** no `Static Site`, apenas salvar a variável **não atualiza o site sozinho**, porque o Expo grava o valor de `EXPO_PUBLIC_API_URL` dentro do pacote JavaScript durante o comando de build! Então, logo após salvar a variável, clique no botão **`Manual Deploy`** (canto superior direito) -> **`Clear build cache & deploy`**.
6. Quando esse build terminar (1 minuto), o PWA do Frontend já estará conversando diretamente com o Backend na nuvem e salvando tudo no MongoDB Atlas!

---

## 5. Sobre a Transferência do Repositório no GitHub (O que muda para o grupo)

O repositório já foi transferido para o Thiago e agora responde oficialmente em **`https://github.com/thiagoalves37/FinTrack`**. O que todos do grupo precisam saber:

1. **Links antigos continuam redirecionando:** o GitHub redireciona automaticamente `joaopedropenna/FinTrack` para `thiagoalves37/FinTrack` (então o link enviado na entrega anterior do AVA continua abrindo normalmente).
2. **O histórico de commits dos 6 integrantes permanece 100% intacto:** ninguém perdeu commits, branches nem PRs.
3. **Atualizem o endereço remoto no terminal do VS Code de vocês:**
   Quem já tinha clonado o projeto antes no computador deve rodar este comando uma única vez dentro da pasta `FinTrack`:
   ```bash
   git remote set-url origin https://github.com/thiagoalves37/FinTrack.git
   git remote -v
   ```
4. **Atualizem os links nos documentos na próxima entrega:** substituam `joaopedropenna/FinTrack` por `thiagoalves37/FinTrack` (e o novo link do Render quando o subirem) no `README.md` e em `docs/manual-tecnico-parcial.md`.

---

## 6. Fluxo de Git em Equipe e Como Resolver Conflitos sem Desespero

### Passo a passo seguro para cada tarefa nova

1. **Voltar para a `main` e baixar tudo que o grupo já subiu:**
   ```bash
   git checkout main
   git pull origin main
   ```

2. **Criar uma branch própria para a sua tarefa (NUNCA programe direto na `main`):**
   ```bash
   git checkout -b feat/nome-da-sua-tarefa
   ```
   *(Exemplos de prefixos bons: `feat/` para funcionalidade nova, `fix/` para correção de bug, `docs/` para documentação).*

3. **Salvar suas alterações com uma mensagem descritiva:**
   *(Cuidado: a professora avalia as mensagens de commit! Nunca escreva comandos como `"git checkout"` ou `"teste"` na mensagem; descreva o que foi feito).*
   ```bash
   git status
   git add .
   git commit -m "feat(login): cria tela de autenticacao de dependente e responsavel"
   ```

4. **Enviar sua branch para o GitHub e abrir Pull Request:**
   ```bash
   git push -u origin feat/nome-da-sua-tarefa
   ```
   Depois abra o repositório no GitHub, clique no botão verde **Compare & pull request** -> **Create pull request** e peça para outro integrante revisar antes de clicar em **Merge pull request**.

### "Deu conflito no meu Pull Request! Como resolvo?"
Conflito acontece apenas quando duas pessoas editaram **as mesmas linhas do mesmo arquivo** ao mesmo tempo. Para resolver no próprio VS Code:
1. Na sua branch, puxe as novidades da `main`:
   ```bash
   git pull origin main
   ```
2. O VS Code vai listar os arquivos em vermelho/laranja no menu lateral de controle de código-fonte e mostrar botões coloridos em cima do trecho em conflito:
   - **Accept Current Change:** mantém o que estava na sua branch;
   - **Accept Incoming Change:** aceita o que veio da `main`;
   - **Accept Both Changes:** mantém os dois códigos (você só ajusta a ordem se precisar).
3. Confira se não sobrou nenhuma marcação `<<<<<<<`, `=======` ou `>>>>>>>` no arquivo, salve, rode o projeto para testar e finalize:
   ```bash
   git add .
   git commit -m "fix: resolve conflito de merge com a branch main"
   git push
   ```

### Sobre a lista "Colaboradores" (Contributors) na lateral do GitHub
- A barra lateral direita do GitHub só exibe a foto de quem **já teve pelo menos 1 commit mesclado na branch padrão (`main`)** com o mesmo e-mail cadastrado na conta do GitHub.
- Para conferir no computador se seu Git está com o e-mail certo da sua conta GitHub, rode:
  ```bash
  git config user.name
  git config user.email
  ```

---

## 7. Roteiro do que Falta para a Entrega Final + Regras do Banco e Backlog

Eu já deixei toda a interface do Dependente e do Responsável pronta (incluindo metas completas, vídeos IA `.mp4`, aulas do YouTube com mini-quiz obrigatório, ofensiva interativa, subtelas de perfil e centrais de notificações dos dois lados). Para fechar a **Entrega Final**, vocês devem focar nestes pontos:

1. **Autenticação, Cadastro e Valores Iniciais Zerados (RF01 / RNF03 + LGPD art. 14):**
   - **No Backend:** instalar `bcryptjs` e `jsonwebtoken` dentro de `backend/`, criar `POST /api/auth/cadastro` e `POST /api/auth/login` usando `Usuario.js` (que já tem `tipo: 'responsavel' | 'dependente'` e `responsavelId`) e já criar automaticamente uma `Conta` com **`saldo: 0`** para o dependente novo. Exigir confirmação de consentimento do responsável no cadastro do menor (item 13 do Backlog — LGPD art. 14).
   - **No Frontend (`App.js` e `FinanceContext.js`):** criar a tela de Login/Cadastro, remover o seletor temporário do topo (`Filho (Léo)` / `Pais (Controle)`) e carregar do banco o saldo, pontos e ofensiva reais do usuário logado (lembrando que a professora observou na avaliação que **todo usuário novo cadastrado deve começar com saldo `R$ 0,00`, `0` pontos e `0` dias de ofensiva**, e não com os valores fixos `R$ 148,75` / `150 pts` do protótipo!).
2. **Conectar todas as telas ao MongoDB Atlas em produção:**
   - Integrar as rotas de metas (`GET/POST /api/metas` e atualização de saldo guardado) ao `FinanceContext.js` passando o `usuarioId` logado.
   - Subir o `Static Site` (Frontend) e o `Web Service` (Backend) no Render conectados ao **MongoDB Atlas** (seguindo as seções **4.3** e **4.5** deste guia).
   - **Dica importante sobre Transações do MongoDB (`session.withTransaction`):** o `aprovacaoController.js` usa transações atômicas do Mongoose (`session.withTransaction`) para debitar o saldo com segurança. Isso exige que o MongoDB rode como *Replica Set*. O **MongoDB Atlas gratuito (`M0`) já é um Replica Set por padrão** e roda isso perfeitamente! (Se alguém tentar rodar num MongoDB instalado local no Windows em modo *Standalone*, o `withTransaction` dá erro — então usem uma URI gratuita do Atlas também no `backend/.env` local para testar aprovações sem dor de cabeça!).
3. **Cuidado ao editar o `docs/product-backlog.csv`:**
   - **NÃO abram e salvem o `product-backlog.csv` direto pelo Excel em português** para commitar no Git: o Excel brasileiro troca todas as vírgulas `,` por ponto e vírgula `;` e estraga os acentos (`UTF-8`), quebrando a visualização da tabela no GitHub!
   - Editem o `docs/product-backlog.csv` sempre pelo **VS Code** (em `UTF-8`, separado por vírgula `,`, colocando entre `"aspas duplas"` qualquer texto que tenha vírgula dentro). Só exportem uma cópia para `.xlsx` na hora de anexar no AVA!

---

## 8. Perguntas Frequentes e Solução de Erros Comuns (FAQ Completo)

### 1. "Dei merge na `main`, apareceu `Live` no Render, mas no celular continua igual antes!"
- Abra `frontend/public/sw.js`, mude o número em `CACHE_NAME` (ex.: `fintrack-pwa-v8` -> `fintrack-pwa-v9`), faça commit e push na `main`. Depois feche completamente o app no celular e abra novamente.

### 2. "Tentei abrir o QR Code no aplicativo Expo Go do celular e deu erro de SDK incompatível!"
- Isso é esperado e já está documentado no `README.md`: o projeto usa **Expo SDK 52** e o aplicativo Expo Go da Play Store / App Store atualizou para o **SDK 58**. Não tentem atualizar o SDK do Expo na pressa (isso quebra várias bibliotecas). Testem sempre pelo navegador (`npm run web` em `http://localhost:8081`) ou pelo PWA instalado direto pelo link do Render!

### 3. "Rodei `npm run backend` e apareceu `Error: listen EADDRINUSE: address already in use :::3000`"
- Significa que já existe outro terminal com o backend aberto usando a porta `3000`. Procure os terminais abertos no canto direito do painel Terminal no VS Code e feche o duplicado (ou pressione `Ctrl + C` nele).

### 4. "No Windows PowerShell, rodei `npm` e deu erro vermelho ` a execução de scripts foi desabilitada neste sistema`"
- É um bloqueio padrão do Windows em computadores novos. Rode este comando uma vez no terminal do PowerShell do VS Code e confirme:
  ```powershell
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
  ```

### 5. "Tentei dar `git push` e deu erro `Updates were rejected because the remote contains work that you do not have`"
- Significa que outro colega subiu commits no GitHub depois da última vez que você atualizou seu PC. Rode `git pull origin main` primeiro para juntar as novidades, teste e depois dê `git push`.

### 6. "Criei um campo novo no Controller do Backend, mandei salvar no MongoDB, não deu erro, mas o campo sumiu!"
- Os Schemas do Mongoose (`backend/src/models/*.js`) usam modo estrito (`strict: true`) por padrão: qualquer campo que **não estiver declarado dentro do arquivo do Model** é ignorado silenciosamente pelo Mongoose na hora de salvar. Sempre declare o campo novo no Model correspondente antes de usá-lo no Controller!

### 7. "Chamei a API local em `/api/aprovacoes/pendentes` e ela respondeu erro `503 Banco indisponível`"
- As rotas de aprovação e de gravação transacional exigem que o **MongoDB** esteja conectado (`MONGODB_URI` configurada em `backend/.env`). Sem banco conectado, o backend responde `503` de propósito e o frontend usa a reserva local em memória.

### 8. "Como não perder nota na documentação com a professora?"
- **Zero emojis** nos arquivos oficiais (`README.md`, `docs/manual-tecnico-parcial.md`, `docs/estrutura-banco-dados.md` e `docs/roteiro-testes-api.md`) — excesso de emojis dá aparência de texto gerado automaticamente.
- **Honestidade técnica:** nunca marquem no Manual Técnico ou no Backlog algo como `Concluído` se ainda estiver só simulado na tela. A professora confere o código dos `controllers` e `models` linha por linha!
- **Blocos de código no Markdown:** sempre que abrirem três crases (`` ```json `` ou `` ```bash ``), confiram no preview do GitHub se fecharam com `` ``` `` embaixo, senão o resto do documento inteiro vira bloco de código.
