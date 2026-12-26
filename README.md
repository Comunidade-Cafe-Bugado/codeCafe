# Code Café

[![CI](https://github.com/Comunidade-Cafe-Bugado/codeCafe/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Comunidade-Cafe-Bugado/codeCafe/actions/workflows/ci.yml)
[![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue.svg)](LICENSE)

IDE no navegador para criar e testar HTML, CSS, JavaScript e Markdown, sem instalar nada.

**Acesse: [code.cafebugado.com.br](https://code.cafebugado.com.br)**

![Editor do Code Café com o código à esquerda e o preview à direita](docs/images/code-cafe.png)

## Funcionalidades

- Editor Monaco, o mesmo do VS Code
- Preview ao vivo em tamanho de celular, tablet e desktop
- Console com as mensagens do seu JavaScript
- Vários projetos, com arquivos, pastas e templates prontos
- Salvamento automático no navegador
- Exportação em ZIP

## Tecnologias

React 18, TypeScript, Vite 8, Tailwind CSS, shadcn/ui, Zustand e Monaco Editor.

## Como rodar

Você precisa do [Node.js](https://nodejs.org/) 22.12 ou superior e do [pnpm](https://pnpm.io/installation).

```bash
git clone https://github.com/Comunidade-Cafe-Bugado/codeCafe.git
cd codeCafe
pnpm install
pnpm dev
```

Abra http://localhost:8080. O projeto não usa variáveis de ambiente.

## Scripts

| Comando | O que faz |
|---|---|
| `pnpm dev` | Inicia o servidor de desenvolvimento |
| `pnpm build` | Gera a versão de produção em `dist/` |
| `pnpm preview` | Abre localmente a versão gerada |
| `pnpm lint` | Verifica o código com o ESLint |

## Documentação

A [wiki](https://github.com/Comunidade-Cafe-Bugado/codeCafe/wiki) tem o guia de uso, a arquitetura, o processo de publicação e as limitações conhecidas.

## Contribuição

Para participar, chame um dos [líderes do projeto](https://github.com/Comunidade-Cafe-Bugado/.github/blob/main/CONTRIBUTING.md#líderes). Depois, crie sua branch a partir da `develop` e abra o pull request para ela. O passo a passo está no [guia de contribuição](https://github.com/Comunidade-Cafe-Bugado/.github/blob/main/CONTRIBUTING.md).

Encontrou um problema? Quem é do time pode abrir uma [issue](https://github.com/Comunidade-Cafe-Bugado/codeCafe/issues). Para falhas de segurança, use o [relato privado](https://github.com/Comunidade-Cafe-Bugado/codeCafe/security/advisories/new).

## Licença

Distribuído sob a licença [MIT](LICENSE). Feito pela [Comunidade Café Bugado](https://cafebugado.com.br).
