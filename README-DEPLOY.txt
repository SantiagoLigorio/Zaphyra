ZAPHYRA — PACOTE AUTOCONTIDO DO SITE

O site é publicado pela Cloudflare (Worker "zaphyra-site") a partir da raiz deste repositório. O GitHub Pages fica ligado apenas como reserva.

Conteúdo incluído:
- index.html: página em português, com CSS, JavaScript e todas as ilustrações embutidos.
- en/index.html: versão em inglês, também autocontida.
- .nojekyll: desativa processamento Jekyll para arquivos estáticos.
- CNAME: preserva zaphyra.xyz.
- favicon.svg e robots.txt.

IMPORTANTE:
1. Envie os arquivos e a pasta en/ diretamente para a raiz publicada; não envie a pasta extraída como subpasta.
2. Não é necessário enviar uma pasta assets/: as imagens e o desenho botânico estão embutidos nos HTMLs, para evitar falhas de caminho de imagem.
3. O CSS e o JavaScript também estão embutidos. As fontes Google são melhoria progressiva; se não carregarem, há fontes alternativas.
4. O botão de booking leva para /contratar, no mesmo domínio. Mantenha a barra inicial ao editar as páginas.
5. A publicação automática depende da conexão deste repositório com o Worker "zaphyra-site" (Settings > Builds). Sem ela: npx wrangler deploy.
6. .assetsignore lista o que fica no repositório e não vai para o ar. O redirecionamento do www fica em redireciona-www/.

O domínio CNAME está configurado para zaphyra.xyz.
