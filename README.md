# NegÃ³cios com IA: os 13 do pior ao melhor â€” e por onde comeÃ§ar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

[![NegÃ³cios com IA](guia/assets/banner.jpg)](https://inematds.github.io/negocios-com-ia/guia/)

## O que Ã©

Todo dia aparece um negÃ³cio novo para abrir com inteligÃªncia artificial, e escolher ficou mais difÃ­cil do que construir. Esta pÃ¡gina avalia treze deles com trÃªs notas de 1 a 5: quanto conhecimento tÃ©cnico vocÃª precisa para entregar algo que alguÃ©m pague, quanto espaÃ§o existe no mercado (mais compradores do que vendedores) e quanto o negÃ³cio dura e cresce sem ser engolido por uma plataforma. A lista vai do pior ao melhor negÃ³cio para construir no longo prazo. Isso nÃ£o Ã© o mesmo que o melhor para comeÃ§ar: o 1Âº lugar exige experiÃªncia que ninguÃ©m tem no primeiro dia, e alguns negÃ³cios do fim da lista sÃ£o Ã³timos para dar o primeiro passo. A regra que aparece no fim Ã© simples: embaixo vocÃª vende o que constrÃ³i, que fica mais barato a cada mÃªs; em cima vocÃª vende o seu julgamento, que fica mais valioso. Por isso a segunda parte Ã© uma escada de quatro degraus, com um teste de 6 perguntas para achar o seu, a oferta pronta de cada negÃ³cio, exemplos por setor e um plano de 90 dias. Os valores em reais sÃ£o faixas de referÃªncia do que se cobra, nÃ£o promessa de ganho.

## ðŸ“– PÃ¡gina

- Ranking dos 13 negÃ³cios: **https://inematds.github.io/negocios-com-ia/guia/**
- Escada, teste e plano de 90 dias: **https://inematds.github.io/negocios-com-ia/guia/escada/**
- VÃ­deo (16:9 e short): **https://inematds.github.io/negocios-com-ia/videos/**

(Exige tÃ©cnica / EspaÃ§o no mercado / Dura e cresce)

13. ðŸ“± **Aplicativo por assinatura com IA (SaaS)** â€” 4/1/3
12. ðŸŽ¬ **Canal sem rosto feito com IA** â€” 2/2/1
11. ðŸŒ **Sites para empresas feitos com IA** â€” 1/2/1
10. ðŸ§© **Central de IA da empresa** â€” 3/4/2
9. ðŸ”Ž **Aparecer nas respostas da IA (GEO)** â€” 2/3/2
8. âš™ï¸ **AutomaÃ§Ã£o e integraÃ§Ã£o** â€” 2/3/2
7. ðŸŽ“ **Workshops de IA para equipes** â€” 3/3/3
6. ðŸ“ž **Atendente e recepcionista com IA** â€” 3/4/2
5. ðŸŽ¨ **EstÃºdio criativo com IA** â€” 3/4/3
4. ðŸŽ¯ **GeraÃ§Ã£o de clientes (leads) com IA** â€” 4/3/5
3. ðŸŽ™ï¸ **EducaÃ§Ã£o e marca pessoal** â€” 3/3/5
2. ðŸ©º **Consultoria e diagnÃ³stico de IA** â€” 3/4/4
1. ðŸ§­ **Diretor de IA (na empresa ou fracionado)** â€” 4/5/5

## Como estÃ¡ organizado

- `conteudo/pt.json` (+ `en.json`, `es.json`) â€” negÃ³cios, notas, degraus, teste, setores, plano.
- `conteudo/imagens.json` + `scripts/gerar-imagens.sh` â€” imagens (Codex image_gen).
- `scripts/traduzir.sh` â€” EN/ES pelo tradutor central `inema-traduz`.
- `scripts/build.py` â€” gera `guia/`, `guia/escada/` e `en/`, `es/`.

## O processo, do inÃ­cio ao fim

1. ðŸ§  SessÃ£o com o Nei: escolher os negÃ³cios, as notas e escrever `conteudo/pt.json`.
2. ðŸ§  Descrever as cenas em `conteudo/imagens.json`.
3. âš™ï¸ `scripts/gerar-imagens.sh` â€” Codex gera as 13 imagens (4 em paralelo).
4. âš™ï¸ `scripts/traduzir.sh` â€” `inema-traduz` traduz para EN e ES e confere a estrutura.
5. âš™ï¸ `gerar-banner.sh` (skill projetos-landing-guia) â€” banners live e grade PT/EN/ES.
6. âš™ï¸ `python3 scripts/build.py` â€” monta ranking e escada nos 3 idiomas.
7. ðŸ§  Conferir no navegador (360 px a 1920 px, teste e abas) e `git push` (GitHub Pages).
8. ðŸ¤– Explicavideo 16:9 + 9:16 (`roda_ev.sh`, avatar no estÃºdio HeyGen) â†’ lives1 + Metricool inematds.
9. ðŸ§  Portal (inema.club), Ã¡rea no eventos e tÃ³pico no Telegram INEMA.IA.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>