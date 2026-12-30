# PDFLocal - Conversor de PDF

**PDFLocal**: ferramentas de PDF que rodam todas no navegador, sem enviar arquivos a servidor.

> Documento criado em 30/12/2026 a partir do código e da documentação existente. Senhas, tokens e arquivos `.env` não foram lidos para escrevê-lo. O que está marcado como não testado não foi executado.

## Ficha rápida

| | |
|---|---|
| Para abrir | `proj pdf` no terminal |
| Pasta | `Projetos/Ferramentas/PDFLocal - Conversor de PDF` |
| Situação | No ar em <https://conpdf.onrender.com/>. Repositório público, tudo enviado. |
| Tamanho | 278 arquivos, 11 MB (sem dependências) |

## O que faz

- Juntar, dividir, organizar e comprimir PDF, marca d'água.
- Imagem, Word, PowerPoint, Excel e HTML para PDF.
- PDF para imagem, Word, PowerPoint e Excel (conversões aproximadas).

## Como instalar e abrir

```bash
npm install                        # Node 20.9 ou mais novo
npm run dev                        # http://localhost:3000
npm run build
```

## Dados

Não tem banco nem servidor.

## Serviços e programas ligados a ele

- Render (site estático)

## Organização da pasta

| Item | O que é |
|---|---|
| `out/` | 25 itens |
| `public/` | Arquivos públicos |
| `scripts/` | Scripts de apoio |
| `src/` | Código-fonte |
| `.gitignore` | O que o Git ignora |
| `.node-version` |  |
| `AGENTS.md` | Regras para agentes |
| `CLAUDE.md` | Regras e contexto para o Claude |
| `components.json` |  |
| `eslint.config.mjs` |  |
| `INFO.md` | INFO.md — O que o PDFLocal faz, o que não faz e para onde pode crescer |
| `next-env.d.ts` |  |
| `next.config.ts` |  |
| `package-lock.json` |  |
| `package.json` | Dependências e comandos Node |
| `README.md` | Apresentação do projeto |
| `render.yaml` | Receita de publicação no Render |
| `tsconfig.json` |  |
| `tsconfig.tsbuildinfo` |  |

## Dependências principais

- `package.json`: @dnd-kit/core, @dnd-kit/sortable, @dnd-kit/utilities, @fontsource/arimo, @fontsource/cousine, @fontsource/tinos, @pdf-lib/fontkit, class-variance-authority, cn, docx, docx-to-pdf-wasm, exceljs, fflate, lucide-react, next, pako, pdf-lib, pdfjs-dist, pptxgenjs, radix-ui, react, react-dom, shadcn, ssf, tw-animate-css, zustand
  - comandos: `npm run predev`, `npm run dev`, `npm run prebuild`, `npm run build`, `npm run start`, `npm run lint`

## Testes

`npm run lint`; veja `package.json` e `scripts/`.

## Publicação

Push na `main`; o Render publica a pasta `out/`.

## Cuidados

- **Repositório público.**
- Regra de ouro: nenhum arquivo do usuário pode sair do navegador.

## Pendências

- Limites e ideias em `INFO.md`.

## Situação no Git em 30/12/2026

- Repositório: [Junior36912/conversor-pdf](https://github.com/Junior36912/conversor-pdf)
- Branch atual: `main`
- Último commit: 2026-10-13 — Documenta a verificação ao vivo e declara cache imutável no render.yaml
- Mudanças não enviadas: nenhuma

## Outros documentos desta pasta

- [`AGENTS.md`](<AGENTS.md>)
- [`CLAUDE.md`](<CLAUDE.md>) — CLAUDE.md — PDFLocal (conversor-pdf)
- [`INFO.md`](<INFO.md>) — INFO.md — O que o PDFLocal faz, o que não faz e para onde pode crescer
- [`README.md`](<README.md>) — PDFLocal
