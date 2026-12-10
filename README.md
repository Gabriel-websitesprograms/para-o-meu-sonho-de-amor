# Projeto Leticia

Site estatico em HTML, CSS e JavaScript, sem etapa de compilacao. A pagina inicial e `index.html`; os estilos e scripts compartilhados ficam em `assets/css/` e `assets/js/`. As pastas de paginas e midias foram mantidas para preservar os caminhos relativos.

## Publicar no GitHub Pages

1. Crie um repositorio no GitHub. Se pretende publicar fotos ou textos pessoais, revise primeiro as permissoes e considere se o repositorio deve ser publico.
2. Na pasta do projeto, abra o terminal e execute:

   ```powershell
   git init -b main
   git add .
   git commit -m "Preparar site para GitHub Pages"
   git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
   git push -u origin main
   ```

   Troque `SEU_USUARIO` e `SEU_REPOSITORIO` pelos valores do repositorio criado.
3. No repositorio, abra **Settings > Pages** e selecione **GitHub Actions** como origem de publicacao.
4. A cada envio para `main`, o workflow em `.github/workflows/pages.yml` publica o site.

O workflow envia os arquivos versionados na raiz do repositorio. Arquivos ignorados pelo `.gitignore` nao sao enviados pelo Git normalmente.

## Antes de publicar

- Um repositorio publico deixa os arquivos versionados acessiveis a qualquer pessoa, nao apenas as paginas do site. Revise fotos, videos, cartas, rascunhos, nomes e datas; publique somente o que voce e as demais pessoas retratadas autorizam divulgar.
- Instaladores `.exe`, configuracoes locais do VS Code e o backup em `documentacao/backups/` ficam fora do controle de versao.
- Arquivos `.mp3` sao ignorados por padrao para nao distribuir obras sem autorizacao. O MP3 `Musicas dedicada a leticia no site/contrato-Jorge e Mateus/Jorge & Mateus - Contrato (Lyric Vídeo Oficial).mp3` e a unica excecao deste site e so deve ser publicado com direitos de distribuicao. O video musical em `Musicas dedicada a leticia no site/Me namora/` continua ignorado. As demais faixas comerciais usam embeds oficiais do Spotify; a reproducao depende da disponibilidade no Spotify e da sessao de quem estiver ouvindo.
- O GitHub Pages fica acessivel publicamente por padrao, mesmo quando o repositorio e privado, exceto quando a organizacao configura acesso privado em um plano compativel.
- Para um repositorio privado, confirme se seu plano do GitHub permite publicar o Pages a partir dele. Nao envie arquivos ignorados com `git add -f`.
