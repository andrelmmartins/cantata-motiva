# Cantata Motiva

Experiência musical natalina para a comunidade escolar Motiva.

## Rodar localmente

Como é um site estático, basta abrir `index.html` no navegador ou publicar o repositório na Vercel com preset **Other** e sem build command.

## Atualizar os vídeos

No final de `index.html`, procure o array `tracks`. Cada faixa tem:

- `title`: nome da música;
- `detail`: identificação curta;
- `videoId`: ID do vídeo do YouTube (o trecho depois de `v=`);
- `start`: segundo inicial do vídeo;
- `symbol`: pequeno símbolo decorativo.

As cinco faixas atuais são exemplos temporários de vídeos públicos de cantatas natalinas. Troque os IDs e títulos pelos vídeos selecionados pela escola antes de divulgar a página. A duração é obtida automaticamente do player do YouTube.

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
