# Cantata Motiva

Experiência musical natalina para a comunidade escolar Motiva.

## Rodar localmente

Como é um site estático, basta abrir `index.html` no navegador ou publicar o repositório na Vercel com preset **Other** e sem build command.

## Playlist atual

Ordem, nomes, intérpretes e letras seguem o livreto **Cantata Natalina 2026 – Campus** (Canva):

1. Nas Estrelas — Coral
2. Aleluia (Hallelujah) — Instrumental
3. Maria e o Anjo — Dueto
4. Entrando em Belém — Coral das Crianças
5. Noite Feliz — Solo
6. É Natal — Solo e Coral
7. Bebê Jesus — Tia Bianca e Coral das Crianças
8. Os Reis Magos — Coral das Crianças
9. Então é Natal — Coral
10. Tantas Bênçãos — Coral dos Professores e Crianças

Para atualizar, edite o array `tracks` em `index.html`. Cada faixa tem `title` (apenas o nome da música), `detail` (intérprete na cantata), `videoId` (YouTube), `start`, `icon`, `tone` e `lyrics`.

## Unidade Ambiental — `/ambiental`

Página com o mesmo layout, em `ambiental/index.html`, seguindo o livreto **Cantata Natalina 2026 – Ambiental**:

1. Terra Seca — Participação: Herlon Max Lucena
2. É Natal — Thierry Eloy Borba
3. O Anjo Veio Anunciar — Coral *(vídeo a definir)*
4. Entrando em Belém — Coral
5. A Esperança Chegando — Participação: Rodrigo Celino
6. Aquela Estrela de Belém — Coral
7. Gloria in Excelsis Deo — Participação: Júlia e Lucas Sampaio
8. Melhor Presente — Participação: Maria Laura Formiga
9. Os Reis Magos — Participação: Ana Beatriz Diniz *(vídeo a definir)*
10. Noite Feliz — Coral
11. Every Move I Make — Participação: Andreza Arêa Florentino
12. Natal Todo Dia — Coral
13. Bênçãos que Não Têm Fim — Coral

- **Letras:** ficam em `ambiental/letras.txt`, no mesmo formato do PDF do livreto (`MÚSICA N: TÍTULO` + letra). Basta colar o texto de cada música abaixo do título; linhas em MAIÚSCULAS aparecem em negrito como refrão. Música sem letra mostra “Letra em breve”.
- **Vídeos:** edite o `videoId` no array `tracks` de `ambiental/index.html`. Com `videoId` vazio, o player mostra “Vídeo em breve” e um link de busca no YouTube.

## Logo

`motiva-logo-canva.svg` é a logo do Motiva vetorizada a partir da imagem da capa do livreto no Canva, usada no cabeçalho das duas páginas.

## Recursos

- Visual do livreto: papel creme, verde-pinho e dourado, desenhos das crianças (`presepio.webp`/`.png`), ícones coloridos por faixa.
- Ao tocar em uma música, abre um player em *bottom sheet* com vídeo do YouTube, anterior/próxima, barra de progresso e abas de **Letra** e **Músicas**.
- Arraste para baixo, toque fora ou pressione Esc para minimizar; um mini player continua tocando na parte de baixo da tela.
- Avança automaticamente para a próxima faixa; se um vídeo não puder ser incorporado, mostra um link para o YouTube.
- Layout responsivo, acessível por teclado e respeita `prefers-reduced-motion`.

## Referências de direção visual

- [Daydream Player — Awwwards](https://awwwards-homepage-clone.vercel.app/): linguagem de player musical e transições.
- [Christmas Parallax — Bedimcode](https://github.com/bedimcode/responsive-christmas-website-2): atmosfera natalina e abordagem mobile-first.
- [Christmas Wonder](https://aboutstefan.dev/work/christmas-wonder/): narrativa sazonal e experiência imersiva.

© 2026 André Martins.
