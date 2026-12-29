# CodeNotes — Editor de Código & Anotações

Editor web completo inspirado em **Sublime Text**, **Bloco de Notas**, **Notes** e **Visual Studio / VS Code**, com **salvamento automático**.

## Deploy no Vercel (recomendado)

1. Acesse [vercel.com/new](https://vercel.com/new)
2. Importe o repositório **hijorgesilva/codenotes-editor**
3. Clique em **Deploy** (não precisa de configurações extras — é site estático)

Pronto! Você terá uma URL pública (ex: `https://codenotes-editor.vercel.app`).

## Como usar localmente

Abra o arquivo `index.html` no navegador ou:

```bash
npx serve .
```

## Recursos

- Monaco Editor (mesmo motor do VS Code)
- Salvamento automático (1s após parar de digitar)
- Abas + lista de notas lateral
- Tema escuro / claro
- Syntax highlighting por extensão do arquivo
- Atalhos: Ctrl+S, Ctrl+N

## Arquivos

- `index.html` — estrutura
- `styles.css` — temas e layout
- `app.js` — lógica completa (Monaco, auto-save, etc.)
- `vercel.json` — configuração de deploy estático
