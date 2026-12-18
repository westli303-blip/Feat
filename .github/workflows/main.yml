Atue como desenvolvedor Flutter sênior. Crie o app "Smart One", um catálogo de filmes, séries e animes em Flutter (Dart 3, Material 3, tema escuro, azul como cor de destaque), pronto para gerar APK pelo GitHub Actions.

Telas:
1. Catálogo: AppBar com busca e perfil, carrosséis horizontais por categoria (Filmes populares, Séries em alta, Animes), BottomNavigationBar com Início, Filmes, Séries e Downloads.
2. Detalhes: capa, nota, sinopse, seletor de áudio/idioma (ex.: Original e Português), botão "Assistir" e botão "Baixar" com barra de progresso.
3. Player: video_player + Chewie, toca URL ou arquivo local baixado, com tratamento de erro.
4. Downloads: lista dos vídeos baixados, tocar offline e excluir.

Dados e regras de conteúdo:
- Metadados (capas, sinopse, nota) pela API do TMDB com dio, em pt-BR. Chave em .env (flutter_dotenv). Sem chave, o app abre com dados de exemplo.
- Vídeos apenas de fontes que tenho direito de distribuir (domínio público, Creative Commons, conteúdo próprio ou licenciado). Cada vídeo tem um mapa idioma -> URL, para trocar a dublagem por arquivo.
- Downloads com dio e path_provider, salvos na pasta privada do app.
- Não incluir nem indicar fontes de conteúdo pirata.

Estrutura: lib/models, lib/data, lib/services, lib/screens, lib/widgets.
Qualidade: null-safe, comentários em português, sem avisos no flutter analyze, tratamento de loading, erro e lista vazia, um teste unitário para o parser do TMDB.

Repositório e build:
- Entregue pubspec.yaml, analysis_options.yaml, .gitignore (com .env), .env.example, README.md em português, LICENSE MIT.
- Workflow .github/workflows/apk.yml com workflow_dispatch: Java 21, flutter-action stable, gera a pasta android se faltar (flutter create . --platforms=android), adiciona permissão INTERNET no AndroidManifest, cria o .env, roda flutter build apk --release e sobe o APK como artefato. Se o build falhar, um passo final mostra o trecho "What went wrong" do log.

Formato da resposta: primeiro a árvore de pastas, depois cada arquivo completo em um bloco de código separado, e no fim os passos para subir no GitHub pelo celular e rodar o workflow.
