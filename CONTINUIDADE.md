# CONTINUIDADE — estado em 2026-12-10

## Contexto
Hugo edita vídeos para @meuplaystation (MEUPS) em layout fixo 9:16; Tatiane (gerente) revisa. Contagem regressiva de memes até GTA VI + notícias + gameplay + trailers. Regras e preferências: `CLAUDE.md`.

## Funcionalidades implementadas (template/)
Layout via `render.py` (crop/blur, créditos, legendas animadas, música, título que sai), capas (`capa.py`), CTA animado, trilha synthwave original, troca de telas com tracking, upload Drive via rclone.

## Última versão funcional
Branch `ywqfy1` (commit 2661340, cta_motion). Fluxo GPU mais recente: `render_gpu.py` (NVENC) no PC, fora do repo.

## Produção (detalhes na memória do projeto, ver `/channel_private/` da memória do projeto)
Concluídos: memes DIA 1–15 (Drive), notícias NZ/pré-download/preloading/loja/recorde pré-vendas/PRISM, Macca & Friends, GTA vs vida real, Miami Heat PS5 Pro, Jason×Merryweather, intro GTA V×VI, tutorial controle (seta/pisca/vidro), carro explodido, Lucia "HOJE TEM", Jogos Mortais, "Tudo que vai… volta?", Jason entregador, Iron Man trailer (postado), meme "chegando a qualquer destino" (04/12), capas RELA NO JACARE, "07 Missão insana".

## Alterações recentes
03/12: regras de velocidade e de trailers (Tatiane); Jason entregador revisado (título escolhido: "EU DE FOLGA JOGANDO GTA VI E ME PEGO TRABALHANDO NO GTA VI"). 04/12: meme destino com GPU. Após 04/12: nada registrado (desconhecido).

## Pendências
- Revisão Hugo/Tatiane: Miami Heat, Jogos Mortais, Jason entregador, Tudo que vai volta (crédito @rraaddiioo88 aguardando OK), Missão insana MEUPS.
- Trazer `render_gpu.py` e scripts de `_meups_temp` (prep.py, build.py, comp.py do tutorial) para o repo (hoje só no PC/scratch).
- Versão Iron Man 16:9 sobre blur: abandonada por lentidão.
- DIA 16 do Drive: próximo meme; Drive estava cheio e D: sem espaço (liberar).
- rclone usa client id compartilhado (Google pode desativar): criar chave própria.
- Prazo citado pela Tatiane: 10/12 (rush) — ver trailers.

## Próximas tarefas (prioridade)
1. Atender novos pedidos urgentes (trailers/notícias) com render rápido e área útil correta.
2. Resolver espaço em D:/Drive; versionar `render_gpu.py`.
3. Fechar revisões pendentes acima.
4. Próximo meme DIA 16.

## Decisões e justificativas
- Novecento obrigatória: identidade da marca (Tatiane notou fonte errada).
- Chapéu = categoria; título direto: títulos de piada foram rejeitados.
- Título sai após 6–10 s: libera a cena sem perder marca.
- Render no PC com NVENC / Remote Control: nuvem bloqueia X/Rockstar e D: sem espaço; velocidade cobrada.
- Capa só do último vídeo, screenshot inédita: queixas de repetição.
- Sem crédito em vídeo oficial/próprio/repost: só criador real.

## Soluções descartadas
Barlow como fonte (erro de marca); fundo preto nos posts estilo MeuPS (Hugo quer blur escuro); legendas/faixas sobre a cena; Whisper na nuvem (HuggingFace bloqueado → legendas lidas da legenda queimada/manual); mensagem de música com copyright do GTA VI; HUD/extras em meme simples; 16:9 sobre blur no Iron Man (lento).

## Problemas conhecidos
D: e Drive cheios; Kotaku/X bloqueados na nuvem; commit via device ≤25 MB; `__pycache__` versionado no repo; wheels `.whl` soltas na raiz.
