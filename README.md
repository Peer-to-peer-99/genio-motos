# Genio Motos — Landing page

Landing page estática para a Genio Motos, preparada para GitHub Pages.

## Tecnologias
- HTML5, CSS3 e JavaScript puro
- Animações de entrada com Intersection Observer
- Layout responsivo
- GitHub Actions para deploy no GitHub Pages

## Dados de contato
Os dados ficam centralizados no objeto `CONTACT`, no final de `index.html`:
- WhatsApp: `558497030554`
- Instagram provisório: `anna.oliveira99`

Quando receber os dados oficiais, atualize esse objeto.

## Atualizar serviços e produtos
Edite as seções `#servicos` e `#oleos` em `index.html` com os serviços, marcas, especificações e preços confirmados pela oficina. Os textos atuais deixam claro que o catálogo ainda está sendo atualizado.

## Publicação
O workflow em `.github/workflows/pages.yml` publica automaticamente o conteúdo na branch `main` a cada push.
No GitHub, acesse **Settings → Pages** e confirme **Build and deployment → Source: GitHub Actions** caso ainda não esteja selecionado.
