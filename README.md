# wallaceborges.github.io

- `vendedor/p.html`: a página do link de pedido do app Vendedor (`/vendedor/p`), para quem abre o link sem o app.
- `vendedor/privacidade.html`: a política de privacidade do Vendedor (`/vendedor/privacidade`), que a Google Play exige.
- `.well-known/assetlinks.json`: diz ao Android que os links deste endereço abrem no app. Cada chave que assina o app
  (a de teste, a do Google Play) precisa estar na lista.
- `.nojekyll`: sem ele, o GitHub Pages não publica a pasta `.well-known`.

Os pedidos já enviados apontam para este endereço: não mude o caminho nem apague o repositório.
