# Adriana Ayres · Estética Avançada e Integrativa

Landing page estática (HTML + CSS embutido). Não precisa de build.

## Publicar na Vercel

1. Suba esta pasta para um repositório no GitHub.
2. Na Vercel: **Add New → Project**, importe o repositório.
3. Framework Preset: **Other**. Build Command e Output Directory: deixe em branco.
4. Deploy.

## Depois de ter o domínio

Troque o `og:image` no `index.html` pelo endereço completo, para a prévia aparecer no WhatsApp:

```html
<meta property="og:image" content="https://SEU-DOMINIO/assets/og.jpg">
```

## Estrutura

- `index.html`: a página
- `assets/`: fotos e logo
- `favicon.png`, `apple-touch-icon.png`: ícones
- `vercel.json`: cache das imagens e URLs limpas
