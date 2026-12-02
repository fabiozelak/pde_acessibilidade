# Áudio-descrição do cartaz

Site estático com duas páginas minimalistas: cada uma mostra somente o player correspondente e solicita a reprodução automática. Cada URL pode ser usada como destino de um QR Code.

**Importante:** navegadores modernos podem bloquear o início automático de áudio com som. O site tenta iniciar a reprodução, mas, se o navegador impedir, a pessoa precisará tocar em Reproduzir no player. Os controles permanecem disponíveis para pausar, ajustar o volume e ouvir novamente.

## Adicionar os áudios

Coloque seus arquivos na pasta `audio/` e use estes nomes exatos:

- `descricao-cartaz-1.mp3` — áudio da página inicial (`index.html`)
- `descricao-cartaz-2.mp3` — áudio da página `descricao-2.html`

Se os áudios estiverem em outro formato, altere o nome e o tipo MIME no `<source>` da página correspondente.

## Publicar no GitHub Pages

1. Envie todos os arquivos e a pasta `audio/` para a raiz de um repositório GitHub.
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch desejada (por exemplo, `main`) e a pasta `/ (root)`, e salve.
4. Aguarde a URL indicada pelo GitHub Pages ficar disponível.

A página inicial é a primeira descrição; a segunda está em `descricao-2.html`. Use as URLs públicas de cada uma nos QR Codes. Gere os QR Codes depois de confirmar a URL final do Pages. Os caminhos dos áudios são relativos e funcionam também em páginas de projeto.
