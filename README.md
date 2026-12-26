# ☕ Code Café

> Uma IDE moderna no navegador para criar, editar e testar snippets de código HTML, CSS, JavaScript e Markdown em tempo real.

**Desenvolvido pela comunidade [Café Bugado](https://cafebugado.com.br)**

[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.4.19-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.17-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Funcionalidades](#-funcionalidades)
- [Screenshots](#-screenshots)
- [Tecnologias](#-tecnologias)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Como Usar](#-como-usar)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Scripts Disponíveis](#-scripts-disponíveis)
- [Deploy](#-deploy)
- [Contribuindo](#-contribuindo)
- [Licença](#-licença)

## 🎯 Sobre o Projeto

**Code Café** é uma IDE (Integrated Development Environment) completa que roda diretamente no navegador, projetada para desenvolvedores que precisam criar e testar rapidamente snippets de código sem a necessidade de configurar um ambiente de desenvolvimento local.

### Por que Code Café?

- ⚡ **Rápido e Leve**: Inicialize projetos em segundos sem configurações complexas
- 🔄 **Preview em Tempo Real**: Veja suas alterações instantaneamente
- 💾 **Auto-Save**: Seus projetos são salvos automaticamente no navegador
- 📦 **Exportação Fácil**: Baixe seus projetos como arquivos ZIP
- 🎨 **Interface Moderna**: UI intuitiva e responsiva construída com shadcn/ui
- 🌙 **Suporte a Múltiplos Formatos**: HTML, CSS, JavaScript e Markdown

## ✨ Funcionalidades

### Editor de Código

- 🖊️ **Monaco Editor**: Editor de código completo (mesma engine do VS Code)
- 🎨 **Syntax Highlighting**: Destaque de sintaxe para HTML, CSS, JavaScript e Markdown
- 📝 **Auto-complete**: Sugestões inteligentes enquanto você digita
- 🔍 **Suporte Multi-arquivo**: Crie e gerencie múltiplos arquivos em cada projeto

### Gerenciamento de Projetos

- 📂 **Múltiplos Projetos**: Crie quantos projetos quiser
- 🏷️ **Templates Prontos**: Inicie com templates pré-configurados
  - HTML básico
  - JavaScript interativo (contador)
  - Markdown para documentação
- 📋 **Duplicar Projetos**: Clone projetos existentes rapidamente
- ✏️ **Renomear e Deletar**: Gerencie seus projetos facilmente

### Preview e Console

- 👁️ **Preview ao Vivo**: Visualização em tempo real do seu código
- 🐛 **Console Integrado**: Veja logs, warnings e erros
- 📱 **Responsivo**: Preview adaptável para diferentes tamanhos de tela
- 🔄 **Auto-refresh**: Atualização automática ao salvar

### Explorador de Arquivos

- 🗂️ **Árvore de Arquivos**: Navegue facilmente entre seus arquivos
- ➕ **Criar Arquivos**: Adicione novos arquivos HTML, CSS, JS ou MD
- 📁 **Criar Pastas**: Organize seus arquivos em diretórios
- 🏷️ **Renomear**: Renomeie arquivos com duplo clique
- 🗑️ **Deletar**: Remova arquivos desnecessários

### Exportação

- 📦 **Export para ZIP**: Baixe todo o projeto em um arquivo compactado
- 📄 **Estrutura Preservada**: Mantém a organização de arquivos e pastas
- 🚀 **Pronto para Deploy**: Código limpo e pronto para hospedagem

## 📸 Screenshots

<img width="1909" height="939" alt="image" src="https://github.com/user-attachments/assets/b1250436-cff3-4bd4-adde-276290431fa6" />


## 🛠️ Tecnologias

### Core

- **[React 18.3](https://reactjs.org/)** - Biblioteca JavaScript para interfaces
- **[TypeScript 5.8](https://www.typescriptlang.org/)** - Superset tipado do JavaScript
- **[Vite 5.4](https://vitejs.dev/)** - Build tool ultrarrápido

### UI/UX

- **[Tailwind CSS 3.4](https://tailwindcss.com/)** - Framework CSS utility-first
- **[shadcn/ui](https://ui.shadcn.com/)** - Componentes UI reutilizáveis
- **[Radix UI](https://www.radix-ui.com/)** - Primitivas acessíveis para React
- **[Lucide React](https://lucide.dev/)** - Ícones modernos e consistentes

### Editor

- **[Monaco Editor](https://microsoft.github.io/monaco-editor/)** - Editor de código do VS Code
- **[Marked](https://marked.js.org/)** - Parser de Markdown

### Estado e Dados

- **[Zustand](https://zustand-demo.pmnd.rs/)** - Gerenciamento de estado leve
- **[TanStack Query](https://tanstack.com/query)** - Gerenciamento de dados assíncronos

### Utilidades

- **[React Hook Form](https://react-hook-form.com/)** - Validação de formulários
- **[JSZip](https://stuk.github.io/jszip/)** - Criação de arquivos ZIP
- **[File Saver](https://github.com/eligrey/FileSaver.js/)** - Salvamento de arquivos no navegador
- **[date-fns](https://date-fns.org/)** - Manipulação de datas moderna

### Componentes Adicionais

- **[React Resizable Panels](https://github.com/bvaughn/react-resizable-panels)** - Painéis redimensionáveis
- **[Sonner](https://sonner.emilkowal.ski/)** - Notificações toast elegantes
- **[Embla Carousel](https://www.embla-carousel.com/)** - Carrossel leve e personalizável

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- **[Node.js](https://nodejs.org/)** (versão 22.12 ou superior)
- **[pnpm](https://pnpm.io/)**, instalado com `npm install -g pnpm`

Para verificar se está tudo instalado:

```bash
node --version
pnpm --version
```

### Instalação do Node.js com nvm (Recomendado)

```bash
# Instalar nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Instalar Node.js
nvm install 22
nvm use 22
```

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/Comunidade-Cafe-Bugado/codeCafe.git
cd codeCafe
```

### 2. Instale as dependências

```bash
pnpm install
```

Use sempre o `pnpm` neste projeto, para não criar outro arquivo de lock.

### 3. Inicie o servidor de desenvolvimento

```bash
pnpm dev
```

### 4. Acesse a aplicação

Abra seu navegador e acesse:

```
http://localhost:8080
```

## 💡 Como Usar

### Criar um Novo Projeto

1. Clique no botão **"+ Novo Projeto"** na tela inicial
2. Digite um nome para seu projeto
3. Escolha um template:
   - **HTML** - Projeto básico HTML + CSS
   - **JavaScript** - App interativo com JS
   - **Markdown** - Documentação em Markdown
4. Clique em "Criar"

### Editar Código

1. Use o explorador de arquivos à esquerda para navegar
2. Clique em um arquivo para abri-lo no editor
3. Digite seu código - as alterações são salvas automaticamente
4. Veja o preview ao vivo no painel direito

### Gerenciar Arquivos

- **Novo Arquivo**: Clique no botão ➕ no explorador
- **Renomear**: Duplo clique no nome do arquivo
- **Deletar**: Clique com botão direito → Deletar
- **Nova Pasta**: Clique no botão de pasta no explorador

### Exportar Projeto

1. Clique no botão **"Export"** no cabeçalho
2. Seu projeto será baixado como arquivo ZIP
3. Extraia o ZIP e abra o `index.html` no navegador

### Console de Debug

- O console mostra logs do seu código JavaScript
- Use `console.log()`, `console.warn()`, `console.error()` no código
- Clique em **"Limpar"** para limpar o console

## 📁 Estrutura do Projeto

```
code-cafe/
├── public/                 # Arquivos estáticos
├── src/
│   ├── components/        # Componentes React
│   │   ├── ide/          # Componentes da IDE
│   │   │   ├── IDE.tsx           # Container principal
│   │   │   ├── CodeEditor.tsx    # Editor Monaco
│   │   │   ├── Preview.tsx       # Visualizador ao vivo
│   │   │   ├── Console.tsx       # Console de debug
│   │   │   ├── FileExplorer.tsx  # Explorador de arquivos
│   │   │   ├── EditorTabs.tsx    # Abas do editor
│   │   │   ├── Header.tsx        # Cabeçalho
│   │   │   ├── ProjectList.tsx   # Lista de projetos
│   │   │   └── WelcomeScreen.tsx # Tela inicial
│   │   ├── ui/           # Componentes shadcn/ui
│   │   └── NavLink.tsx   # Link de navegação
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utilitários e helpers
│   ├── pages/            # Páginas da aplicação
│   │   ├── Index.tsx     # Página principal
│   │   └── NotFound.tsx  # Página 404
│   ├── stores/           # Estado global (Zustand)
│   │   └── projectStore.ts  # Store de projetos
│   ├── App.tsx           # Componente raiz
│   ├── main.tsx          # Entry point
│   └── index.css         # Estilos globais
├── index.html            # Template HTML
├── package.json          # Dependências e scripts
├── tsconfig.json         # Configuração TypeScript
├── vite.config.ts        # Configuração Vite
├── tailwind.config.ts    # Configuração Tailwind
└── README.md            # Este arquivo
```

### Componentes Principais

#### IDE.tsx
Container principal que organiza todos os painéis usando `ResizablePanel`:
- Explorador de arquivos (sidebar esquerda)
- Editor de código e console (painel central)
- Preview ao vivo (painel direito)

#### CodeEditor.tsx
Editor de código baseado no Monaco Editor com:
- Syntax highlighting
- Auto-complete
- Multi-arquivo
- Detecção automática de linguagem

#### Preview.tsx
Renderizador de preview que suporta:
- HTML/CSS/JavaScript (iframe sandbox)
- Markdown (renderização com Marked)
- Captura de console.log via iframe

#### projectStore.ts
Store Zustand com persistência que gerencia:
- Lista de projetos
- Arquivos de cada projeto
- Estado do editor (arquivo ativo)
- Output do console

## 🎮 Scripts Disponíveis

```bash
# Desenvolvimento
pnpm run dev          # Inicia servidor de desenvolvimento (http://localhost:8080)

# Build
pnpm run build        # Build de produção otimizado
pnpm run build:dev    # Build em modo desenvolvimento

# Preview
pnpm run preview      # Preview do build de produção

# Lint
pnpm run lint         # Executa ESLint para verificar código
```

### Build de Produção

O comando `pnpm run build` gera arquivos otimizados na pasta `dist/`:

```bash
pnpm run build
```

Arquivos gerados:
```
dist/
├── assets/
│   ├── index-[hash].js
│   ├── index-[hash].css
│   └── ...
└── index.html
```

## 🌐 Deploy

### Hospedagem Oficial

O Code Café está hospedado na **Vercel** e disponível em:

🌐 **[code.cafebugado.com.br](https://code.cafebugado.com.br)**

### Deploy na Vercel

Para fazer deploy do seu próprio fork na Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Comunidade-Cafe-Bugado/codeCafe)

Ou via CLI:

```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Outras Opções de Deploy

#### Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start)

```bash
# Instalar Netlify CLI
npm i -g netlify-cli

# Deploy
netlify deploy --prod
```

### Deploy Manual (Qualquer Host)

1. Build o projeto:
```bash
pnpm run build
```

2. Faça upload da pasta `dist/` para seu host:
   - GitHub Pages
   - Firebase Hosting
   - Cloudflare Pages
   - AWS S3 + CloudFront
   - Surge.sh

## 🔧 Configuração

### Personalizando Temas

Edite [tailwind.config.ts](tailwind.config.ts) para customizar cores:

```typescript
theme: {
  extend: {
    colors: {
      sidebar: "hsl(var(--sidebar))",
      // Adicione suas cores aqui
    }
  }
}
```

### Configurando Templates

Edite [src/stores/projectStore.ts](src/stores/projectStore.ts#L21-L252) para adicionar ou modificar templates:

```typescript
const defaultCustomTemplate: ProjectFile[] = [
  {
    name: 'index.html',
    language: 'html',
    content: '...'
  }
];
```

### Modificando Monaco Editor

Edite [src/components/ide/CodeEditor.tsx](src/components/ide/CodeEditor.tsx) para configurar:
- Temas do editor
- Opções de formatação
- Atalhos de teclado
- Extensões

## 🤝 Contribuindo

Contribuições são muito bem-vindas! Issues e pull requests são abertos por quem faz parte da organização.

| Branch | Para que serve | Como recebe mudanças |
|---|---|---|
| `main` | Produção | Só por PR da `develop`, com 2 aprovações |
| `develop` | Desenvolvimento | Por PR, com 1 aprovação |

1. Crie sua branch a partir da `develop`, nunca da `main`:
   ```bash
   git switch develop
   git pull
   git switch -c feat/minha-mudanca
   ```
2. Faça commit das mudanças (`git commit -m "feat: adiciona minha mudança"`)
3. Envie a branch (`git push -u origin feat/minha-mudanca`)
4. Abra um PR para a `develop`

Os PRs só entram com as verificações passando e as conversas resolvidas.

### Publicar em produção

Um mantenedor abre um PR da `develop` para a `main`. Depois de 2 aprovações, o merge publica o site.
### Diretrizes

- Siga o estilo de código existente
- Adicione testes se aplicável
- Atualize a documentação
- Mantenha commits claros e descritivos

## 🐛 Reportar Bugs

Encontrou um bug? Abra uma [issue](https://github.com/Comunidade-Cafe-Bugado/codeCafe/issues) com:

- Descrição clara do problema
- Passos para reproduzir
- Comportamento esperado vs atual
- Screenshots se possível
- Informações do navegador/sistema

## 📝 Roadmap

- [ ] Suporte a TypeScript no editor
- [ ] Temas customizáveis (dark/light)
- [ ] Sincronização na nuvem (opcional)
- [ ] Colaboração em tempo real
- [ ] Integração com GitHub
- [ ] Mais templates (React, Vue, etc)
- [ ] Suporte a bibliotecas externas (CDN)
- [ ] Terminal integrado
- [ ] Atalhos de teclado customizáveis

## ❓ FAQ

**P: Os projetos são salvos onde?**
R: No `localStorage` do seu navegador. São dados locais e persistentes.

**P: Posso usar bibliotecas externas como jQuery?**
R: Sim! Adicione via CDN no HTML: `<script src="https://..."></script>`

**P: Suporta React/Vue?**
R: Atualmente não. É focado em HTML/CSS/JS puro e Markdown.

**P: Funciona offline?**
R: Após o primeiro carregamento, sim! É um PWA (Progressive Web App).

**P: Como compartilho meus projetos?**
R: Exporte como ZIP e envie, ou hospede o código exportado.

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

**[⬆ Voltar ao topo](#-code-café)**

Desenvolvido com ☕ e ❤️ pela comunidade **[Café Bugado](https://cafebugado.com.br)**

[🌐 Site](https://code.cafebugado.com.br) · [💻 GitHub](https://github.com/Comunidade-Cafe-Bugado/codeCafe) · [🐛 Reportar Bug](https://github.com/Comunidade-Cafe-Bugado/codeCafe/issues) · [👥 Comunidade](https://cafebugado.com.br)

</div>
