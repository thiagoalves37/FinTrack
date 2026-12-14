# Guia Geral, Hospedagem (Render) e Central de Dúvidas da Equipe — FinTrack

> **DOCUMENTO INTERNO DE APOIO E PASSAGEM DE BASTÃO DA EQUIPE:**  
> Este guia foi preparado para que qualquer integrante consiga rodar, alterar, publicar no Render, conectar o banco de dados e resolver problemas no **FinTrack** sem depender de ninguém e sem ficar com nenhuma dúvida.  
> *(Nota: este é um guia interno para o grupo. Nos documentos oficiais avaliados pela professora — como `README.md` e `docs/manual-tecnico-parcial.md` — mantenham sempre o texto acadêmico limpo e **sem emojis**).*

---

## Sumário Rápido (Qual é a sua dúvida?)

1. [Integrantes e Visão Geral do Projeto](#1-integrantes-e-visão-geral-do-projeto)
2. [Mapa Completo do Código (Onde mexer para alterar cada coisa)](#2-mapa-completo-do-código-onde-mexer-para-alterar-cada-coisa)
3. [Como Rodar o Projeto no Computador (Passo a Passo no VS Code)](#3-como-rodar-o-projeto-no-computador-passo-a-passo-no-vs-code)
4. [Tudo sobre o Render, PWA e Hospedagem (Explicado do Zero)](#4-tudo-sobre-o-render-pwa-e-hospedagem-explicado-do-zero)
   - [4.1 O que é o Render e o que está hospedado lá hoje?](#41-o-que-é-o-render-e-o-que-está-hospedado-lá-hoje)
   - [4.2 Como o site atualiza quando fazemos `git push`?](#42-como-o-site-atualiza-quando-fazemos-git-push)
   - [4.3 Regra de Ouro do PWA: Como forçar o celular a atualizar (`sw.js`)](#43-regra-de-ouro-do-pwa-como-forçar-o-celular-a-atualizar-swjs)
   - [4.4 Como criar/recriar o Frontend (Static Site) em outra conta do Render](#44-como-criarrecriar-o-frontend-static-site-em-outra-conta-do-render)
   - [4.5 Como hospedar o Backend (API) + MongoDB Atlas no Render para a Entrega Final](#45-como-hospedar-o-backend-api--mongodb-atlas-no-render-para-a-entrega-final)
5. [Transferência de Dono do Repositório no GitHub (O que muda para o grupo)](#5-transferência-de-dono-do-repositório-no-github-o-que-muda-para-o-grupo)
6. [Fluxo de Git em Equipe e Como Resolver Conflitos sem Desespero](#6-fluxo-de-git-em-equipe-e-como-resolver-conflitos-sem-desespero)
7. [Roteiro do que Falta para a Entrega Final](#7-roteiro-do-que-falta-para-a-entrega-final)
8. [Perguntas Frequentes e Solução de Erros Comuns (FAQ)](#8-perguntas-frequentes-e-solução-de-erros-comuns-faq)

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

## 2. Mapa Completo do Código (Onde mexer para alterar cada coisa)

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

---

## 3. Como Rodar o Projeto no Computador (Passo a Passo no VS Code)

### Pré-requisitos
Tenha instalado no computador o **Node.js 18+** (https://nodejs.org/pt-br) e o **Git** (https://git-scm.com).

### Onde digitar os comandos
1. Abra a pasta `FinTrack` no **VS Code**.
2. No menu superior, clique em **Terminal > New Terminal** (ou pressione `` Ctrl + ' ``).
3. Confirme que o terminal está na pasta raiz `FinTrack`.

### Passo 1 — Instalar todas as dependências (só precisa na 1ª vez ou quando alguém instalar pacote novo)
```bash
npm run install:all
```
*(Esse comando entra sozinho em `frontend/` e `backend/` e roda `npm install` nos dois).*

### Passo 2 — Rodar o Frontend no navegador
```bash
npm run web
```
- O Expo iniciará o **Metro Bundler** e mostrará no terminal: `Waiting on http://localhost:8081`.
- Abra `http://localhost:8081` no navegador (caso não abra sozinho).

### Passo 3 — Rodar o Backend em paralelo (em um segundo terminal)
1. Clique no ícone **`+`** no canto direito do painel de terminal do VS Code para abrir um **segundo terminal** (não feche o primeiro!).
2. No segundo terminal, rode:
```bash
npm run backend
```
- O servidor iniciará na porta `3000`: `http://localhost:3000/api/health`.

### Importante entender: como o Frontend conversa com o Backend?
- No arquivo `frontend/src/context/FinanceContext.js`, a constante `API_BASE_URL` procura a variável `process.env.EXPO_PUBLIC_API_URL`. Se ela não existir, o app tenta chamar `http://localhost:3000`.
- **Modo de contingência (reserva local):** se o backend não estiver rodando (ou se estiver sem MongoDB conectado e retornar erro `503`), o `FinanceContext.js` **não deixa a tela travar**: ele executa a ação na memória do navegador para que todas as telas possam ser demonstradas. Porém, tudo que é feito apenas na memória do navegador volta ao estado inicial se você der `F5`.

---

## 4. Tudo sobre o Render, PWA e Hospedagem (Explicado do Zero)

Muitas pessoas do grupo nunca mexeram no **Render**, então esta seção explica exatamente o que ele é, como está configurado hoje e como vocês mesmos podem gerenciá-lo ou recriá-lo do zero.

### 4.1 O que é o Render e o que está hospedado lá hoje?

O **Render** (https://render.com) é uma plataforma de hospedagem em nuvem gratuita para projetos estudantis/pequenos que se conecta diretamente ao **GitHub**.

No Render existem dois tipos principais de serviço que interessam ao FinTrack:

1. **Static Site (Site Estático) — Sempre 100% gratuito e nunca "dorme":**
   - Serve arquivos prontos de frontend (HTML, CSS, JavaScript, imagens e vídeos `.mp4`).
   - **É isso que está no ar hoje** em `https://fintrack-kiyt.onrender.com`.
   - O Render pega a pasta `frontend/`, roda o comando `npx expo export -p web` (que empacota todo o nosso app React Native em um site dentro de `frontend/dist/`) e publica essa pasta `dist` na internet com HTTPS.
   - **Atenção:** um *Static Site* **não roda servidor Node.js (`backend/`) nem banco de dados**. Por isso, hoje o link do Render roda apenas a interface (Frontend/PWA) usando a contingência local do navegador.

2. **Web Service (Servidor Backend) — Tem plano gratuito (Free), mas "dorme" após 15 min sem acesso:**
   - Serve para rodar servidores de verdade em Node.js + Express (a nossa pasta `backend/`).
   - Na **Entrega Final**, quando vocês conectarem o **MongoDB Atlas**, vocês vão criar um *Web Service* no Render para a pasta `backend/` (o passo a passo completo está na seção **4.5** abaixo!).

---

### 4.2 Como o site atualiza quando fazemos `git push`?

O Render fica "vigiando" a branch **`main`** do repositório no GitHub:

1. Sempre que um commit novo entra na branch `main` (seja por **Merge de um Pull Request** no GitHub ou `git push origin main`), o GitHub avisa o Render automaticamente.
2. O Render inicia um **Build** automático (leva cerca de **1 a 2 minutos**):
   - Clona o código mais recente da `main`;
   - Entra na pasta `frontend`;
   - Instala os pacotes (`npm install`) e gera o pacote web (`npx expo export -p web`);
   - Publica a pasta `dist` gerada.
3. Quando aparece `Your site is live` no painel do Render, o link público já foi atualizado!

**E se o deploy falhar no Render?**
- Entre no painel do Render (https://dashboard.render.com), clique no serviço do FinTrack e abra a aba **Events** ou **Logs**.
- Lá aparece o terminal completo dizendo exatamente qual linha ou arquivo quebrou (quase sempre é algum `import` com nome errado ou erro de sintaxe JavaScript).
- **Dica de ouro antes de dar push:** sempre teste no seu PC rodando `cd frontend` e `npx expo export -p web`. Se esse comando terminar com `Exported: dist` no seu computador, ele **vai passar de primeira** no Render! *(A pasta `dist/` já está no `.gitignore`, então ela nunca suja o Git).*

---

### 4.3 Regra de Ouro do PWA: Como forçar o celular a atualizar (`sw.js`)

O FinTrack é um **PWA (Progressive Web App)** — ou seja, pode ser instalado na tela inicial do Android e do iPhone como se fosse um aplicativo da loja.

Quem faz isso funcionar é o arquivo **`frontend/public/sw.js`** (*Service Worker*). Na **linha 1** dele existe o nome do cache:

```javascript
const CACHE_NAME = 'fintrack-pwa-v8';
```

**O que você PRECISA saber sempre que subir uma alteração visual para o Render:**
- Os celulares guardam cache agressivo de PWAs instalados.
- Sempre que vocês fizerem uma alteração importante nas telas e forem publicar na `main`, **abram `frontend/public/sw.js` e aumentem o número da versão na linha 1** (por exemplo, de `'fintrack-pwa-v8'` para `'fintrack-pwa-v9'`, depois `'v10'`, e assim por diante).
- Isso faz o celular apagar automaticamente o cache antigo e carregar a versão nova assim que o usuário fechar e abrir o app!
- *(Observação: em `localhost` no computador, o `index.html` já desativa o Service Worker automaticamente para nunca atrapalhar vocês durante o desenvolvimento).*

---

### 4.4 Como criar/recriar o Frontend (Static Site) em outra conta do Render

**Por que isso é importante:** a hospedagem atual (`fintrack-kiyt.onrender.com`) está vinculada à conta pessoal do Render do João Pedro. Quando o repositório for transferido para o novo responsável do grupo (ex.: Gabriel), o novo responsável pode gerenciar a própria hospedagem criando uma conta gratuita no Render em **2 minutos**:

1. Acesse https://render.com e clique em **Get Started for Free**.
2. Escolha **Continue with GitHub** (faça login com a mesma conta do GitHub onde está o repositório `FinTrack` e autorize o acesso ao repositório).
3. No painel do Render, clique no botão **New +** (canto superior direito) e escolha **Static Site**.
4. Selecione o repositório **`FinTrack`** na lista.
5. Preencha os campos **exatamente** com os valores abaixo:

| Campo no Render | O que preencher | Por quê? |
|---|---|---|
| **Name** | `fintrack` (ou `fintrack-app`) | Define o endereço `https://nome.onrender.com` |
| **Branch** | `main` | Faz deploy automático de tudo que entrar na `main` |
| **Root Directory** | `frontend` | Diz ao Render que o site fica dentro da subpasta `frontend/` |
| **Build Command** | `npm install && npx expo export -p web` | Instala dependências e gera a pasta estática `dist` |
| **Publish Directory** | `dist` | Pasta final criada pelo Expo que vai para o ar |

6. Clique em **Deploy Static Site** e aguarde cerca de 1 minuto até aparecer **`Live`**.
7. *(Recomendado)* No menu lateral esquerdo do serviço criado no Render, clique em **Redirects/Rewrites**, clique em **Add Rule** e adicione:
   - **Source:** `/*`
   - **Destination:** `/index.html`
   - **Action:** `Rewrite`
   *(Isso garante que qualquer rota aberta direto pela URL nunca dê erro 404).*
8. Se o endereço `.onrender.com` mudar (por exemplo, para `https://fintrack-ubm.onrender.com`), lembre-se de atualizar o link novo no `README.md` e no cabeçalho de `docs/manual-tecnico-parcial.md`!

---

### 4.5 Como hospedar o Backend (API) + MongoDB Atlas no Render para a Entrega Final

Quando o grupo for entregar a **versão final** com banco de dados funcionando na nuvem, sigam estes 3 passos exatos:

#### Etapa A — Criar o Banco Gratuito no MongoDB Atlas
1. Crie uma conta gratuita em https://www.mongodb.com/cloud/atlas e crie um cluster **M0 (Free)**.
2. No menu esquerdo **Database Access**, clique em **Add New Database User**, escolha *Password*, crie um usuário e uma senha simples (apenas letras e números, sem caracteres especiais como `@` ou `#` para não quebrar a URL) e dê permissão *Read and write to any database*.
3. No menu esquerdo **Network Access**, clique em **Add IP Address** e selecione **Allow Access from Anywhere (`0.0.0.0/0`)** -> **Confirm**. *(Sem o `0.0.0.0/0`, o Render será bloqueado pelo firewall do Atlas!).*
4. Volte em **Database** > clique em **Connect** > **Drivers** e copie a string de conexão. Substitua `<password>` pela senha criada e adicione `/fintrack` antes do `?`:
   ```text
   mongodb+srv://<usuario>:<senha>@<seu-cluster>.mongodb.net/fintrack?retryWrites=true&w=majority
   ```

#### Etapa B — Hospedar o Backend (`backend/`) no Render
1. No painel do Render, clique em **New +** > **Web Service** (não escolha Static Site aqui!).
2. Selecione o mesmo repositório **`FinTrack`**.
3. Preencha os campos exatamente assim:

| Campo no Render | O que preencher |
|---|---|
| **Name** | `fintrack-api` |
| **Region** | `Ohio (US East)` ou `Oregon (US West)` |
| **Branch** | `main` |
| **Root Directory** | `backend` |
| **Runtime** | `Node` |
| **Build Command** | `npm install` |
| **Start Command** | `npm start` |
| **Instance Type** | `Free` |

4. Ainda nessa tela, role até **Environment Variables**, clique em **Add Environment Variable** e adicione:
   - `MONGODB_URI` = *(cole a string completa do MongoDB Atlas da Etapa A)*
   - `NODE_ENV` = `production`
   *(Não precisa definir `PORT`: o próprio Render injeta `PORT` automaticamente e o nosso `backend/src/server.js` já lê `process.env.PORT || 3000`).*
5. Clique em **Deploy Web Service**. Quando ficar **Live**, teste abrindo no navegador:
   `https://fintrack-api.onrender.com/api/health` -> deve retornar `{"status":"online",...}`!

> **Detalhe importante sobre o plano Free de Web Service no Render:** após 15 minutos sem receber nenhuma visita, o servidor gratuito entra em modo de economia ("hiberna"). A **primeira** requisição depois disso demora cerca de **30 a 50 segundos** para acordar o servidor, e depois todas as seguintes respondem rápido. No dia de apresentar para a professora, abram o link `/api/health` no navegador 2 minutinhos antes da apresentação começar para já deixá-lo acordado!

#### Etapa C — Conectar o Frontend publicado ao Backend publicado
1. Vá no serviço **Static Site** do Frontend no Render.
2. No menu lateral esquerdo, clique em **Environment**.
3. Adicione a variável:
   - **Key:** `EXPO_PUBLIC_API_URL`
   - **Value:** `https://fintrack-api.onrender.com` *(coloque a URL exata do Web Service da Etapa B, **sem barra `/` no final**)*.
4. Salve e clique em **Manual Deploy > Clear build cache & deploy** (como o Expo injeta variáveis `EXPO_PUBLIC_*` no momento do build, é obrigatório rodar um novo deploy do Static Site depois de salvar a variável).
5. Pronto! O PWA publicado passará a conversar direto com a API na nuvem e gravar no MongoDB Atlas.

---

## 5. Transferência de Dono do Repositório no GitHub (O que muda para o grupo)

Quando a posse do repositório `FinTrack` for transferida no GitHub (`Settings > General > Danger Zone > Transfer ownership`) para outro integrante (ex.: Gabriel):

1. **Atenção ao prazo de correção da professora:** só façam a transferência **depois que a professora corrigir e lançar a nota da entrega atual**, para que o link enviado no AVA permaneça idêntico durante a avaliação dela (embora o GitHub crie redirecionamento automático da URL antiga para a nova).
2. **O histórico de commits de todos os 6 integrantes continua 100% intacto:** ninguém perde commits, branches nem Pull Requests na transferência.
3. **O antigo dono pode continuar como Colaborador:** após aceitar a transferência, o novo dono deve ir em `Settings > Collaborators > Add people` caso queira manter todos com permissão de escrita.
4. **Comando que TODOS do grupo devem rodar no terminal do seu PC após a transferência:**
   Para apontar o Git local para o novo endereço do repositório, basta rodar na pasta `FinTrack`:
   ```bash
   git remote set-url origin https://github.com/USUARIO_DO_NOVO_DONO/FinTrack.git
   git remote -v
   ```
5. **Atualizar os links na documentação:** substituir `joaopedropenna/FinTrack` por `USUARIO_DO_NOVO_DONO/FinTrack` no `README.md` e em `docs/manual-tecnico-parcial.md`.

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

## 7. Roteiro do que Falta para a Entrega Final

O aplicativo já está com toda a interface do Dependente e do Responsável pronta (incluindo metas, vídeos IA, aulas do YouTube com mini-quiz obrigatório, ofensiva e centrais de notificações dos dois lados). Para fechar a **Entrega Final** do semestre/disciplina, o grupo deve focar em:

1. **Autenticação e Cadastro (RF01 / RNF03 + LGPD art. 14):**
   - No backend: instalar `bcryptjs` e `jsonwebtoken`, criar rotas `POST /api/auth/cadastro` e `POST /api/auth/login` usando o model `Usuario.js` (que já diferencia `tipo: 'responsavel'` e `tipo: 'dependente'` e já tem `responsavelId`), exigindo o aceite de consentimento do responsável no cadastro do menor (item 13 do Backlog — LGPD art. 14).
   - No frontend (`frontend/App.js`): criar a tela de Login/Cadastro e remover o seletor temporário do topo (`Filho (Léo)` / `Pais (Controle)`), abrindo automaticamente a área do Filho ou o Painel dos Pais conforme o `tipo` retornado no login.
2. **Conectar todas as telas ao MongoDB Atlas em produção:**
   - Integrar as rotas de metas (`GET/POST /api/metas` e depósito) ao `FinanceContext.js` usando o `usuarioId` logado.
   - Subir o `Web Service` do backend no Render conectado ao **MongoDB Atlas** (seguindo a seção **4.5** deste guia).
3. **Atualizar a Documentação Final:**
   - Completar as seções finais do Manual Técnico (estrutura detalhada do banco, implantação em produção e solução de problemas) e atualizar os status de `Parcial` / `Planejado` para `Concluído` em `docs/product-backlog.csv`.

---

## 8. Perguntas Frequentes e Solução de Erros Comuns (FAQ)

### 1. "Dei merge na `main`, apareceu `Live` no Render, mas no celular continua igual antes!"
- Abra `frontend/public/sw.js`, mude o número em `CACHE_NAME` (ex.: `fintrack-pwa-v8` -> `fintrack-pwa-v9`), faça commit e push na `main`. Depois feche completamente o app no celular e abra novamente.

### 2. "Tentei abrir o QR Code no aplicativo Expo Go do celular e deu erro de SDK incompatível!"
- Isso é esperado e já está documentado no `README.md`: o projeto usa **Expo SDK 52** e o aplicativo Expo Go da Play Store / App Store atualizou para o **SDK 58**. Não tentem atualizar o SDK do Expo na pressa (isso quebra várias bibliotecas). Testem sempre pelo navegador (`npm run web` em `http://localhost:8081`) ou pelo PWA instalado direto pelo link do Render!

### 3. "Rodei `npm run backend` e apareceu `Error: listen EADDRINUSE: address already in use :::3000`"
- Significa que já existe outro terminal com o backend aberto usando a porta `3000`. Procure os terminais abertos no canto direito do painel Terminal no VS Code e feche o duplicado (ou pressione `Ctrl + C` nele).

### 4. "Chamei a API local em `/api/aprovacoes/pendentes` e ela respondeu erro `503 Banco indisponível`"
- As rotas de aprovação e de gravação transacional exigem que o **MongoDB** esteja conectado (`MONGODB_URI` configurada em `backend/.env`). Sem banco conectado, o backend responde `503` de propósito e o frontend usa a reserva local em memória.

### 5. "Como não perder nota na documentação com a professora?"
- **Zero emojis** nos arquivos oficiais (`README.md`, `docs/manual-tecnico-parcial.md`, `docs/estrutura-banco-dados.md` e `docs/roteiro-testes-api.md`) — excesso de emojis dá aparência de texto gerado automaticamente.
- **Honestidade técnica:** nunca marquem no Manual Técnico ou no Backlog algo como `Concluído` se ainda estiver só simulado na tela. A professora confere o código dos `controllers` e `models` linha por linha!
- **Blocos de código no Markdown:** sempre que abrirem três crases (`` ```json `` ou `` ```bash ``), confiram no preview do GitHub se fecharam com `` ``` `` embaixo, senão o resto do documento inteiro vira bloco de código.
