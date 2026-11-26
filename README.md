ï»¿# NegêÂ³cios com IA: os 13 do pior ao melhor ê¢â¬â e por onde comeêÂ§ar

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

[![NegêÂ³cios com IA](guia/assets/banner.jpg)](https://inematds.github.io/negocios-com-ia/guia/)

## O que êÂ©

Todo dia aparece um negêÂ³cio novo para abrir com inteligêÂªncia artificial, e escolher ficou mais difêÂ­cil do que construir. Esta pêÂ¡gina avalia treze deles com trêÂªs notas de 1 a 5: quanto conhecimento têÂ©cnico vocêÂª precisa para entregar algo que alguêÂ©m pague, quanto espaêÂ§o existe no mercado (mais compradores do que vendedores) e quanto o negêÂ³cio dura e cresce sem ser engolido por uma plataforma. A lista vai do pior ao melhor negêÂ³cio para construir no longo prazo. Isso nêÂ£o êÂ© o mesmo que o melhor para comeêÂ§ar: o 1êÂº lugar exige experiêÂªncia que ninguêÂ©m tem no primeiro dia, e alguns negêÂ³cios do fim da lista sêÂ£o êÂ³timos para dar o primeiro passo. A regra que aparece no fim êÂ© simples: embaixo vocêÂª vende o que constrêÂ³i, que fica mais barato a cada mêÂªs; em cima vocêÂª vende o seu julgamento, que fica mais valioso. Por isso a segunda parte êÂ© uma escada de quatro degraus, com um teste de 6 perguntas para achar o seu, a oferta pronta de cada negêÂ³cio, exemplos por setor e um plano de 90 dias. Os valores em reais sêÂ£o faixas de referêÂªncia do que se cobra, nêÂ£o promessa de ganho.

## ê°Å¸ââ PêÂ¡gina

- Ranking dos 13 negêÂ³cios: **https://inematds.github.io/negocios-com-ia/guia/**
- Escada, teste e plano de 90 dias: **https://inematds.github.io/negocios-com-ia/guia/escada/**
- VêÂ­deo (16:9 e short): **https://inematds.github.io/negocios-com-ia/videos/**

(Exige têÂ©cnica / EspaêÂ§o no mercado / Dura e cresce)

13. ê°Å¸âÂ± **Aplicativo por assinatura com IA (SaaS)** ê¢â¬â 4/1/3
12. ê°Å¸Å½Â¬ **Canal sem rosto feito com IA** ê¢â¬â 2/2/1
11. ê°Å¸ÅÂ **Sites para empresas feitos com IA** ê¢â¬â 1/2/1
10. ê°Å¸Â§Â© **Central de IA da empresa** ê¢â¬â 3/4/2
9. ê°Å¸âÅ½ **Aparecer nas respostas da IA (GEO)** ê¢â¬â 2/3/2
8. ê¢Å¡â¢ê¯Â¸Â **AutomaêÂ§êÂ£o e integraêÂ§êÂ£o** ê¢â¬â 2/3/2
7. ê°Å¸Å½â **Workshops de IA para equipes** ê¢â¬â 3/3/3
6. ê°Å¸âÅ¾ **Atendente e recepcionista com IA** ê¢â¬â 3/4/2
5. ê°Å¸Å½Â¨ **EstêÂºdio criativo com IA** ê¢â¬â 3/4/3
4. ê°Å¸Å½Â¯ **GeraêÂ§êÂ£o de clientes (leads) com IA** ê¢â¬â 4/3/5
3. ê°Å¸Å½â¢ê¯Â¸Â **EducaêÂ§êÂ£o e marca pessoal** ê¢â¬â 3/3/5
2. ê°Å¸Â©Âº **Consultoria e diagnêÂ³stico de IA** ê¢â¬â 3/4/4
1. ê°Å¸Â§Â­ **Diretor de IA (na empresa ou fracionado)** ê¢â¬â 4/5/5

## Como estêÂ¡ organizado

- `conteudo/pt.json` (+ `en.json`, `es.json`) ê¢â¬â negêÂ³cios, notas, degraus, teste, setores, plano.
- `conteudo/imagens.json` + `scripts/gerar-imagens.sh` ê¢â¬â imagens (Codex image_gen).
- `scripts/traduzir.sh` ê¢â¬â EN/ES pelo tradutor central `inema-traduz`.
- `scripts/build.py` ê¢â¬â gera `guia/`, `guia/escada/` e `en/`, `es/`.

## O processo, do inêÂ­cio ao fim

1. ê°Å¸Â§Â  SessêÂ£o com o Nei: escolher os negêÂ³cios, as notas e escrever `conteudo/pt.json`.
2. ê°Å¸Â§Â  Descrever as cenas em `conteudo/imagens.json`.
3. ê¢Å¡â¢ê¯Â¸Â `scripts/gerar-imagens.sh` ê¢â¬â Codex gera as 13 imagens (4 em paralelo).
4. ê¢Å¡â¢ê¯Â¸Â `scripts/traduzir.sh` ê¢â¬â `inema-traduz` traduz para EN e ES e confere a estrutura.
5. ê¢Å¡â¢ê¯Â¸Â `gerar-banner.sh` (skill projetos-landing-guia) ê¢â¬â banners live e grade PT/EN/ES.
6. ê¢Å¡â¢ê¯Â¸Â `python3 scripts/build.py` ê¢â¬â monta ranking e escada nos 3 idiomas.
7. ê°Å¸Â§Â  Conferir no navegador (360 px a 1920 px, teste e abas) e `git push` (GitHub Pages).
8. ê°Å¸Â¤â Explicavideo 16:9 + 9:16 (`roda_ev.sh`, avatar no estêÂºdio HeyGen) ê¢â â lives1 + Metricool inematds.
9. ê°Å¸Â§Â  Portal (inema.club), êÂ¡rea no eventos e têÂ³pico no Telegram INEMA.IA.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>