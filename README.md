# Suspense Studio — Shorts

Editor inicial para montar vídeos verticais de suspense para YouTube Shorts.

## O que já funciona
- Interface em português, adaptada para celular e tablet.
- Cadastro de cenas com texto e imagem de fundo.
- Pré-visualização das cenas.
- Importação de narração em áudio.
- Exportação local de vídeo WebM pelo navegador.

## Como usar
Abra `index.html` em um navegador moderno (preferencialmente Chrome), adicione a narração, escolha as imagens e textos de cada cena e toque em **Gerar vídeo**. Mantenha a página aberta até o arquivo ser baixado.

## Publicação
O workflow em `.github/workflows/pages.yml` publica o editor no GitHub Pages quando há alterações na branch `main`. Na primeira publicação, talvez seja necessário ativar GitHub Pages nas configurações do repositório e escolher **GitHub Actions** como origem.

## Limites desta versão
Esta é a primeira versão do editor. Ela ainda não gera imagens com IA, não busca automaticamente os arquivos do Google Drive e não publica vídeos no YouTube. A exportação acontece no próprio navegador e gera WebM; a integração completa será construída em etapas.
