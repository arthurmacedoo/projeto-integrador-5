# 📱 TchôEduca — Educação Financeira Gamificada

> **Projeto Integrador 5 (PEI 5)**  
> Aplicativo de microlearning interativo focado na tomada de decisões financeiras seguras e proteção contra golpes digitais (Pix e WhatsApp) para jovens e microempreendedores da Baixada Cuiabana.

### 🌐 Acesse o app online
👉 **https://arthurmacedoo.github.io/projeto-integrador-5/**

Funciona direto no navegador do celular ou do computador — sem precisar instalar nada.

---

## 👥 Equipe

Projeto Extensionista Integrador V — Engenharia de Software, 5º semestre.

| | |
| :--- | :--- |
| **Professor orientador** | Ed Wilson |
| **Integrantes** | Arthur Macedo · Clara Freitas · Guilherme Neves · Natália Terra |
| **Público-alvo** | Moradores da Baixada Cuiabana (Cuiabá - MT e região), de qualquer faixa etária |

> O projeto começou com o nome **FinEdu** e foi renomeado para **TchôEduca**. Alguns arquivos antigos (como `docs/FinEdu.pdf`) ainda usam o nome anterior.

---

## ✨ Principais Recursos

- **Roleplay Educativo:** 8 lições baseadas em situações reais do dia a dia, com decisões interativas, consequências imediatas e *Dica do Guardião*.
- **Gamificação Humanizada:** Sistema de XP e 5 níveis de evolução com abordagem não punitiva (erros também geram aprendizado e XP parcial).
- **Acessibilidade Integrada:** Ajuste de tamanho do texto, modo de alto contraste (WCAG), navegação por teclado e leitura em voz alta em português (pt-BR).
- **Suporte Offline:** Cache local e fallback das lições para funcionar mesmo com conexão instável.

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
| :--- | :--- |
| **Front-end / Mobile** | React Native + Expo (SDK 57) + Expo Router |
| **Linguagem** | TypeScript |
| **Estilização & Tema** | StyleSheet + Tokens de Tema Acessíveis (`constants/theme.ts`, alto contraste WCAG AAA) |
| **Acessibilidade & Voz** | Expo Speech / Web Speech API (`pt-BR`), escala de fonte e navegação por teclado |
| **Estado** | Zustand + AsyncStorage |
| **Back-end** | Firebase (Authentication e Cloud Firestore com cache offline) |
| **Publicação Web** | GitHub Pages |

---

## 🚀 Como rodar localmente

1. Clone o repositório e instale as dependências:
   ```bash
   npm install
   ```
2. Crie o arquivo `.env` a partir do modelo `.env.example` e preencha com as credenciais do seu projeto Firebase:
   ```bash
   cp .env.example .env
   ```
3. Inicie o projeto:
   ```bash
   npm run web        # abrir no navegador
   npm run typecheck  # validar tipos TypeScript
   ```
4. (Opcional) Popule o Firestore com os níveis, a trilha e as 8 lições:
   ```bash
   node --env-file=.env scripts/seed.mjs
   ```
   O script usa o SDK cliente do Firebase, então as regras do Firestore precisam permitir escrita em `trails` e `config` enquanto ele roda (veja `firestore.rules`).

### Publicar no GitHub Pages

```bash
npm run build:gh-pages   # só gera a pasta dist/
npm run deploy:gh-pages  # gera e publica na branch gh-pages
```

---

## 🗂️ Estrutura do projeto

```
app/            Telas e rotas (Expo Router): login, cadastro, onboarding, trilhas, lição, perfil, acessibilidade
components/     Slides da lição (narrativa, decisão, consequência, XP), modal de nível, acessibilidade
constants/      Tema acessível, níveis de XP, avatares e conteúdo local das lições (fallback offline)
hooks/          useSpeech — leitura em voz alta (Expo Speech / Web Speech API)
services/       Firebase: autenticação, trilhas/lições e progresso do usuário
store/          Estado global com Zustand (usuário e preferências de acessibilidade)
types/          Tipos TypeScript compartilhados
scripts/        Seed do Firestore e deploy no GitHub Pages
docs/           PRD e arquitetura técnica
```

A lógica de negócio (cálculo de XP, subida de nível, progresso) fica na store e nos services; as telas só exibem o estado.

---

## 🔒 Segurança

As regras do Cloud Firestore estão versionadas em [`firestore.rules`](./firestore.rules): cada usuário só lê e escreve o próprio documento (`users/{uid}`) e o próprio progresso; trilhas, lições e níveis são somente leitura para usuários autenticados.

As credenciais do Firebase ficam no `.env` (fora do Git). As chaves `EXPO_PUBLIC_*` vão para o app publicado, como é normal no Firebase Web — quem protege os dados são as regras do Firestore, não o sigilo da chave.

---

## 📄 Documentação

- [Documento de Requisitos de Produto (PRD)](./docs/PRD.md)
- [Arquitetura Técnica](./docs/ARQUITETURA.md)
- [Regras de segurança do Firestore](./firestore.rules)

---

## 📜 Licença

Distribuído sob a licença MIT. Veja [LICENSE](./LICENSE).
