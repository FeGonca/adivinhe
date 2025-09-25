# Jogo de Adivinhação

Este é um jogo de adivinhação de palavras feito com [React](https://react.dev/) e [Vite](https://vitejs.dev/).

## Como jogar

- O objetivo é descobrir a palavra secreta usando palpites de letras.
- Você recebe uma dica sobre a palavra.
- Cada letra utilizada aparece na lista de letras usadas, indicando se foi correta ou não.
- Você tem um número limitado de tentativas: o tamanho da palavra + 5.
- Ao acertar todas as letras, você vence. Se acabar as tentativas, a palavra é revelada.

## Instalação

Clone o repositório e instale as dependências:

```sh
git clone <url-do-repositório>
cd jogo-adivinhacao
npm install
```

## Scripts

- `npm run dev` — inicia o servidor de desenvolvimento
- `npm run build` — gera a versão de produção
- `npm run preview` — faz preview da build
- `npm run lint` — executa o linter

## Estrutura do projeto

```
src/
  components/      # Componentes reutilizáveis
  utils/           # Funções utilitárias e lista de palavras
  assets/          # Imagens e ícones
  App.tsx          # Componente principal
  main.tsx         # Ponto de entrada
```

## Tecnologias

- React 19
- Vite
- TypeScript
- ESLint

## Licença

MIT
