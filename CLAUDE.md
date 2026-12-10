# CLAUDE.md — Projeto MEUPS (vídeos de engajamento, @meuplaystation)

Cliente: Hugo (editor). Aprova/cobra: Tatiane Inês (gerente, Slack USTFQRC7Q). Detalhes: `CONTINUIDADE.md`, `ARQUITETURA.md`, `INICIAR_SESSAO.md`.

## Objetivo
Produzir reels/vídeos 9:16 (1080x1920) de games (foco GTA VI) no layout MEUPS: memes, notícias, trailers, gameplay, tutoriais, séries (RELA NO JACARE). Cada vídeo sai com capa.

## Regras permanentes
- Layout: logo azul #005BD7 no topo direito, "chapéu" (tag branca = CATEGORIA, ex. "GTA VI NA VIDA REAL") e título em caixa azul (até 2 linhas, máx. 736 px, margem 80). Ver `backup/layout-meups/layout.json`.
- Fonte SEMPRE Novecento (CondUltraBold / CondLight, no PC do Hugo em `_fontes\fonts`). NUNCA Barlow (fallback do repo; Tatiane reclamou).
- Regra da chefe: nunca só colocar layout num clipe; agregar meme, música ou contexto. Exceção: meme simples → layout + título bastam (Hugo, 30/11).
- Créditos: "VÍDEO DE: @perfil (instagram)" pequeno na margem segura, só do criador real (nunca páginas de repost). Gameplay próprio e vídeos oficiais de marca: sem crédito.
- Nunca deixar logo/marca d'água de concorrente; preferir fonte limpa.
- Legendas PT animadas para fala estrangeira; evitar tradução literal.
- Reels no máx. 2:59. Em vídeos longos, chapéu+título saem após ~10 s (`--titulo-ate 10`).
- Títulos: tom gamer, direto (títulos "piada" foram rejeitados). SUGERIR títulos e Hugo aprova antes de renderizar (Tatiane).
- Preencher o quadro 9:16 (crop central) em gameplay; só cartões com logo/texto ficam inteiros sobre blur.
- Trailers/horizontais: vídeo grande na área útil (entre y≈316 e y≈1221), NUNCA sob a faixa do título; base (>y1470) é espaço morto do Instagram; preferir versão vertical oficial.
- Capas: 1080x1920, screenshot oficial Rockstar nítida preenchendo tudo, degradê só embaixo, título dentro de y 285–1635, margens 60, assunto centralizado e nunca sob o título. Nunca repetir screenshot (lista em `covers.json` no PC, D:\...\capas). Só capa do vídeo mais novo. Rosto em close preferido.
- Vídeo + capa dos memes "DIA N" sobem automaticamente ao Drive (rclone `gdrive`), sem perguntar. Notícias: só se pedir.
- Pedidos da Tatiane no Slack: agir direto quando Hugo mandar.
- Gameplay próprio com legendas do jogo: cortar pausas, menus e diálogo de missão principal (spoiler); transições suaves, sem cara de "clipes colados".

## Restrições / ambiente
- Nuvem bloqueia: X, Kotaku, HuggingFace (sem Whisper), rockstargames.com screenshots → baixar via Remote Control no PC do Hugo (yt-dlp+curl_cffi). Kotaku via WebFetch.
- PC do Hugo (FigNight, Windows): D: quase cheio (0–5 MB livres em dez/2026), C: ~100 GB; usar E:\MEUPS\RELA NO JACARE\_meups_temp. Pastas em E: precisam de OK por escrito do Hugo. Em E:\RELA NO JACARE nunca pôr o nome do jogo em nomes de arquivo.
- Commit via device limita 25 MB: reencodar (crf 22, maxrate 3000k). Google Drive cheio (nov/2026): upload rclone falha.
- Música com copyright (tema GTA VI) não vai; usar `trilha_synthwave_original.wav` ou Hot Together/tema de menu já no PC.
- Nunca guardar senhas/tokens no repositório.

## Erros a não repetir
Fonte Barlow; legenda/faixa cobrindo a cena; vídeo pequeno com muito espaço vazio; faixa do título sobre trailer; screenshot repetida em capa; crédito a página de repost (@coviro02, @os.andarilhosjj); logo de concorrente visível; título traduzido literal; capa com rosto fora do centro; render lento em vídeo urgente.

## Ferramentas
ffmpeg (NVENC na GTX 1660 Ti do PC), Python+Pillow (`template/`), yt-dlp, rclone, Remote Control, Slack/Drive connectors. Desejadas por Hugo (não confirmadas em uso): whisper, claude-shorts, HyperFrames, motion-skills.

## Performance e tokens
Vídeo urgente (trailers/notícias): UM comando ffmpeg, GPU (h264_nvenc) se houver, senão libx264 veryfast; blur em 270x480 e upscale; overlays PNG no ffmpeg; uma capa; crop central; avisar o tempo de render antes. Renderizar versões alternativas em paralelo. Ler só a memória/arquivos necessários; não recopiar conversas.
