# Cantata Motiva

Experiência musical natalina para a comunidade escolar Motiva.

## Rodar localmente

Como é um site estático, basta abrir `index.html` no navegador ou publicar o repositório na Vercel com preset **Other** e sem build command.

## Playlist atual

A playlist contém 10 vídeos enviados pela organização, na ordem recebida. Os títulos estão provisoriamente identificados como “Música 01” a “Música 10”, pois os links foram enviados sem os nomes das músicas. As categorias informadas foram preservadas (coral/solo).

Para atualizar a playlist, edite o array `tracks` no final de `index.html`. Cada faixa tem `title`, `detail`, `videoId`, `start` e `symbol`.

## Recursos

- Player com seleção de faixa, play/pause, anterior/próxima e barra de progresso.
- Vídeos incorporados pelo YouTube IFrame Player API.
- Layout responsivo, animações de entrada, neve decorativa, iluminação e profundidade visual por desfoque.
- Respeita `prefers-reduced-motion`.

## Referências de direção visual

- [Daydream Player — Awwwards](https://awwwards-homepage-clone.vercel.app/): linguagem de player musical e transições.
- [Christmas Parallax — Bedimcode](https://github.com/bedimcode/responsive-christmas-website-2): atmosfera natalina e abordagem mobile-first.
- [Christmas Wonder](https://aboutstefan.dev/work/christmas-wonder/): narrativa sazonal e experiência imersiva.

© 2026 André Martins.
