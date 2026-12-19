# Security Tracker – Rastreamento Veicular

Site institucional estático (HTML único), pronto para o GitHub Pages.

## Publicar
Settings → Pages → Source: *Deploy from a branch* → Branch `main` / pasta `/ (root)`.

## Trocar a logomarca
O símbolo atual é provisório (SVG `#mark` no topo do `index.html` e `favicon.svg`).
Salve a logomarca original em `img/logo.png` e substitua os `<svg><use href="#mark"/></svg>` da marca por `<img src="img/logo.png" alt="Security Tracker">`.

## Galeria
Coloque as fotos em `img/galeria/` e adicione no array `FOTOS` do script:
`{cat:'Rastreamento automotivo', src:'img/galeria/carro-01.jpg', alt:'...'}`
Categorias: Rastreamento automotivo, Rastreamento de motocicletas, Monitoramento pelo aplicativo, Segurança veicular, Campanhas promocionais.

## Compartilhamento no WhatsApp
O `og:image` e o `canonical` já apontam para `https://fagundesnfc.github.io/security-tracker/`. Se usar domínio próprio, atualize os dois.

Desenvolvido por Fagundes NFC.
