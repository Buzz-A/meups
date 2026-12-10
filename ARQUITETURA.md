# ARQUITETURA — MEUPS

Projeto de edição de vídeo por scripts (sem banco de dados, sem API própria). Linguagens: Python 3 (Pillow, numpy/OpenCV em `trocar_fotos.py`) + ffmpeg. Sem framework.

## Repositório Buzz-A/meups (branches)
- `claude/project-thread-ywqfy1` — template MAIS NOVO (Novecento, `--titulo-ate`, CTA). Base deste backup.
- `claude/project-thread-waya30` — template inicial.
- `claude/project-thread-6a8pap` — inclui `projetos/evolucao_intros`.
- `claude/project-thread-u90993` — esta documentação + `backup/`.
- Raiz: wheels `.whl` (certifi, cffi, requests, vosk, srt, tqdm… para instalar offline), `template/`, `projetos/`.

## template/
| Arquivo | Função |
|---|---|
| `render.py` | entrada → vídeo 1080x1920 com layout. Args: `--chapeu --titulo("|"=quebra) --inicio --fim --crop x:y:w:h --modo preencher|desfoque --pos-y --legendas JSON --credito --musica --vol-musica --vol-original --fonte --titulo-ate` |
| `capa.py` | capa 1080x1920 (`capa_reels.psd`): `imagem "TÍTULO" saida.png --foco-x --foco-y --zoom --fonte --fonte-light --tam 100 --tracking -1.5` |
| `legendas.py` | legendas animadas (JSON: ini, fim, texto com *amarelo*, y, grande, cobrir) |
| `cta.py`, `cta_clean.py`, `cta_motion.py` | CTA "COMENTA [PALAVRA] pra receber o link" (motion = aprovado; usa `--inicio --dur`) |
| `trilha_synthwave.py` | gera trilha original |
| `trocar_fotos.py` | troca fotos/telas com tracking (ECC/cor) |
| `layout.json`, `assets/`, `capa_assets/` | layout extraído do PSD; PSDs originais |
| `fonts/` | só Barlow (fallback; usar Novecento) |

## projetos/
Legendas JSON e scripts por vídeo (DIA 3–15, lote_1106, thanos_logos, geracoes_gta/montar_narrador.py, stories_gta6/trocar_tv.py, pica_pau_200gb). Servem de exemplo de uso.

## Fluxo
1. Obter fonte (yt-dlp no PC via Remote Control; nuvem bloqueia X etc.).
2. Propor título/chapéu → Hugo aprova.
3. `render.py` (nuvem ou PC; GPU no PC) → `capa.py` com screenshot oficial inédita.
4. Entregar em `D:\Hugo\VIDEO MEUPS\videos feitos` (se sem espaço: `E:\MEUPS\RELA NO JACARE\_meups_temp\<projeto>\final`). Memes DIA N → Drive via rclone.

## Locais dos arquivos pesados (NÃO estão no repo)
- PC Hugo (device FigNight): `D:\Hugo\VIDEO MEUPS\videos feitos` (vídeos finais, `capas\`, `capas\covers.json`, `_fontes\` = `fonts`, `originais`, `gta6_screenshots` (201 imagens), `memes`), `D:\Hugo\VIDEO MEUPS\video baixados`.
- `E:\MEUPS\RELA NO JACARE` (capturas PS5 3–8 GB, scripts `_scripts`), `...PRONTOS`, `...PRONTOS INSTAGRAM`, `E:\MEUPS\RAYMAN`, `_meups_temp\` (trabalhos recentes; `render_gpu.py` NVENC mora ao lado de `render.py` lá — fora do repo).
- Google Drive de hugo.sgrilli: pasta "MEMES PARA ATÉ O GTA VI" (id `1glTEHqXkE7TLHZToBI_dlrG8GuZ_hrSz`), subpastas DIA N (ids em `backup/INDICE_ARQUIVOS.md`).
- Pasta de arquivos do projeto (cloud, `feitos/`, `layout-meups/`, `prompts/`, `rela_no_jacare_capas/`) = cópia parcial.

## Configuração / comandos
- Dependências: `pip install pillow numpy opencv-python` (+ wheels da raiz se offline); ffmpeg no PATH; fonte Novecento instalada.
- Exemplo: `python3 template/render.py in.mp4 out.mp4 --chapeu "CATEGORIA" --titulo "LINHA 1|LINHA 2" --fonte "<Novecento CondUltraBold.ttf>" [--titulo-ate 10]`
- Capa: `python3 template/capa.py shot.jpg "TÍTULO" capa.png --fonte <UltraBold> --fonte-light <Light> --tam 100 --tracking -1.5`
- Upload Drive: `rclone copy "<arq>" gdrive: --drive-root-folder-id <id DIA>` (config rclone fica no PC; não versionar). Não há testes/build.
