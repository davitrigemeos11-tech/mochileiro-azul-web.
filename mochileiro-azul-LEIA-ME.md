# Mochileiro Azul — versão Web

Esta pasta contém uma cópia independente da versão HTML do jogo para publicação no GitHub Pages.
A versão APK e seu repositório original não são modificados.

## Arquivos
- `index.html`: jogo (cópia do HTML original, renomeada para o GitHub Pages).
- `config.js`: configuração do Firebase já usada pelo jogo.
- `.github/workflows/pages.yml`: publicação automática no GitHub Pages.
- `.nojekyll`: evita processamento desnecessário pelo Jekyll.

## Publicar no GitHub Pages
1. Crie um repositório chamado `mochileiro-azul-web` na sua conta GitHub.
2. Envie todos os arquivos desta pasta para a raiz do repositório, incluindo as pastas ocultas `.github` e o arquivo `.nojekyll`.
3. No GitHub, abra **Settings > Pages**.
4. Em **Build and deployment**, selecione **GitHub Actions** como fonte.
5. Abra a aba **Actions** e aguarde o workflow "Publicar Mochileiro Azul Web" terminar com sucesso.
6. O endereço será parecido com `https://SEU-USUARIO.github.io/mochileiro-azul-web/`.

## Firebase e segurança
- O `config.js` aponta para o mesmo Firebase configurado no APK. A configuração web e a API key do Firebase são públicas por natureza; não coloque senhas ou credenciais administrativas nesse arquivo.
- A autenticação anônima identifica cada sessão/conta anônima, mas não transforma o visitante em administrador.
- Antes de abrir o jogo ao público, revise as Realtime Database Rules. Não use regras abertas de leitura/escrita (`.read: true` e `.write: true`) para um jogo público.
- As regras precisam permitir apenas as operações necessárias aos jogadores. A administração exclusiva do proprietário exige uma identidade administrativa validada pelas regras (por exemplo, autenticação própria e claims confiáveis); esconder botões no HTML não protege o banco.
- Este pacote não altera as regras do Firebase nem adiciona permissões administrativas. Ele preserva a lógica online atual do jogo.

## Observação
O pacote foi preparado a partir dos arquivos enviados nesta conversa. Teste a versão publicada no navegador do celular e confira perfil, placares e partidas online antes de divulgar o endereço.
