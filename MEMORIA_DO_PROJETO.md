# Memoria do Projeto - Belfort Beauty

Atualizado em: 2026-06-09

## Visao Geral

Este projeto e uma landing page estatica para a Belfort Beauty, clinica/espaco de beleza em Sao Luis, MA, focada em micropigmentacao, estetica avancada e agendamento pelo WhatsApp.

Objetivo principal da pagina: converter visitantes em agendamentos de avaliacao gratuita, com foco em micropigmentacao de sobrancelhas e labial.

Publico principal: mulheres em Sao Luis que querem sobrancelhas/labios/cilios com resultado natural, duradouro e seguro.

## Stack e Como Abrir

- Nao ha `package.json`, build tool ou servidor configurado.
- O arquivo de publicacao recomendado para hospedagem e `index.html`.
- `Belfort Beauty.html` permanece como a versao original/nome de trabalho da pagina.
- Pode ser aberto diretamente no navegador ou servido por um servidor estatico simples.
- Dependencias externas carregadas por CDN:
  - Google Fonts: `Cormorant Garamond` e `Jost`.
  - React 18, ReactDOM 18 e Babel standalone para o painel de ajustes.
- O painel de ajustes depende de ambiente com suporte a mensagens/host; fora desse ambiente, a pagina ainda renderiza normalmente.

## Arquivos Principais

- `index.html`: arquivo pronto para publicar na Hostinger/public_html.
- `Belfort Beauty.html`: copia de trabalho da landing page, com o mesmo conteudo do `index.html`.
- `styles.css`: estilo visual, tokens, layout responsivo, hero, cards, galeria, footer e botao flutuante do WhatsApp.
- `image-slot.js`: custom element `<image-slot>` para slots de imagem editaveis. Permite drag/drop, crop/reframe e persistencia via `.image-slots.state.json` quando existe `window.omelette.writeFile`.
- `tweaks-panel.jsx`: painel React reutilizavel para alternar variacoes da pagina em modo de edicao.
- `.image-slots.state.json`: estado persistido dos slots preenchidos pelo editor. A galeria atual usa imagens fixas em `assets/`.
- `uploads/belfort-beauty-copy-site.md`: documento de copy/SEO completo, com versao mais extensa do conteudo e assets de Google Ads.
- `assets/`: imagens ja usadas na pagina final.
- `uploads/`: fotos, videos, logo, screenshot e materiais originais enviados pelo cliente.
- `_ds/`: bundle/manifest de design system gerado por ferramenta. Nao parece ser necessario para a landing estatica final, mas deve ser preservado.

## Identidade Visual

Estilo: editorial, premium, minimalista, preto/branco/cinza com secoes quentes.

Tipografia:

- Display: `Cormorant Garamond`.
- Texto/interface: `Jost`.

Paleta principal em `styles.css`:

- `--ink`: `#15140F`
- `--black`: `#100F0C`
- `--paper`: `#FFFFFF`
- `--warm`: `#F3F1ED`
- `--warm-2`: `#ECE9E3`
- `--warm-3`: `#E4E0D8`
- WhatsApp: `#25D366`

## Estrutura da Pagina

1. Navbar sticky com links internos e CTA "Agendar Consulta".
2. Hero com imagem de recepcao, 3 variacoes de copy e CTA principal.
3. Trust bar com 4 provas rapidas: experiencia, ciencia, avaliacao gratuita e resultados.
4. Secao de identificacao do problema, com imagem `assets/protocolo-transicao.jpeg`.
5. Secao de procedimentos.
6. Secao especialista/diferenciais, com imagem `assets/espaco-belfort.png`.
7. Galeria "Antes & Depois".
8. Depoimentos com prints reais de avaliacoes do Google.
9. CTA final para WhatsApp e ligacao.
10. Footer com navegacao, servicos, contato e redes.
11. Botao flutuante do WhatsApp.

## Conteudo e CTAs

Contato principal:

- WhatsApp/telefone: `(98) 98731-5122`
- Link WhatsApp usado: `https://wa.me/5598987315122`
- Endereco: `R. A, Q2, N2 - Maranhao Novo, Sao Luis - MA, 65061-310`
- Referencia: em frente ao Shopping da Ilha.
- Horario: terca a sabado, 8h as 17h.

CTAs principais:

- "Agendar avaliacao gratuita"
- "Agendar pelo WhatsApp"
- "Ligar: (98) 98731-5122"

Instagram oficial:

- `https://www.instagram.com/belfortbeauty/`

## SEO

Metadados atuais:

- Title: `Micropigmentacao em Sao Luis MA | Belfort Beauty`
- Description: micropigmentacao de sobrancelhas e labial em Sao Luis, 15 anos, procedimentos naturais, seguros e personalizados.

Documento de referencia:

- `uploads/belfort-beauty-copy-site.md` contem copy completa, FAQ, palavras-chave, assets RSA de Google Ads, sugestoes de paginas de servico e schema sugerido (`LocalBusiness + BeautySalon`).

A secao de procedimentos agora segue a lista principal da copy de referencia. A landing atual mostra:

- Micropigmentacao de Sobrancelhas
- Micropigmentacao Labial
- Nano Therapy
- Reconstrucao de Sobrancelhas
- Extensao de Cilios
- Brow Lamination
- Remocao de Pigmento a Laser
- Micro Therapy Hair
- Botox
- Hidratacao Labial | Hydra Gloss
- Consulta Personalizada

Os novos servicos usam slots editaveis. `svc-6`, `svc-7`, `svc-8` e `svc-10` ja tem imagens fixas; `svc-9` ainda fica aberto para receber foto depois.

## Imagens e Slots

Imagens fixas em `assets/`:

- `assets/hero-recepcao.jpeg`: hero.
- `assets/protocolo-transicao.jpeg`: secao problema/antes e depois.
- `assets/micropigmentacao-sobrancelhas.jpeg`: card micropigmentacao de sobrancelhas.
- `assets/labial.jpeg`: card micropigmentacao labial.
- `assets/extensao-cilios.jpeg`: card extensao de cilios.
- `assets/nano-therapy.jpeg`: card Nano Therapy.
- `assets/reconstrucao-sobrancelhas.png`: card Reconstrucao de Sobrancelhas.
- `assets/brow-lamination.jpeg`: card Brow Lamination.
- `assets/remocao-pigmento-laser.jpeg`: card Remocao de Pigmento a Laser.
- `assets/micro-therapy-hair.jpeg`: card Micro Therapy Hair.
- `assets/hidratacao-labial-hydra-gloss.jpeg`: card Hidratacao Labial | Hydra Gloss.
- `assets/espaco-belfort.png`: secao especialista/clinica.
- `assets/resultado-5-cilios.jpeg`: resultado novo da galeria.
- `assets/resultado-6-cilios.jpeg`: resultado novo da galeria.
- `assets/resultado-7-cilios-close.jpeg`: resultado novo da galeria.
- `assets/resultado-8-labial.jpeg`: resultado novo da galeria.
- `assets/antes-depois-1.jpeg` a `assets/antes-depois-4.jpeg`: primeiros 4 resultados da galeria Antes & Depois.
- `assets/google-review-1.png` a `assets/google-review-6.png`: prints reais das avaliacoes do Google usados na secao de depoimentos.

Slots de imagem na pagina:

- `svc-1`: Sobrancelhas, com imagem fixa em `assets/micropigmentacao-sobrancelhas.jpeg`.
- `svc-3`: Nano Therapy, com imagem fixa em `assets/nano-therapy.jpeg`.
- `svc-4`: Reconstrucao, com imagem fixa em `assets/reconstrucao-sobrancelhas.png`.
- `svc-6`: Brow Lamination, com imagem fixa em `assets/brow-lamination.jpeg`.
- `svc-7`: Remocao de Pigmento a Laser, com imagem fixa em `assets/remocao-pigmento-laser.jpeg`.
- `svc-8`: Micro Therapy Hair, com imagem fixa em `assets/micro-therapy-hair.jpeg`.
- `svc-9`: Botox.
- `svc-10`: Hidratacao Labial | Hydra Gloss, com imagem fixa em `assets/hidratacao-labial-hydra-gloss.jpeg`.
- `ga-1` a `ga-8`: galeria de resultados com arquivos fixos em `assets/`.
- Secao de depoimentos: usa prints fixos do Google em grade de 2 colunas no desktop e 1 coluna no mobile. Resumo atual: 5,0 estrelas e 78 avaliacoes no Google.

`image-slot.js` aceita PNG, JPEG, WebP e AVIF, converte para WebP e persiste em `.image-slots.state.json` quando o host de edicao permite escrita.

## Tweaks / Variacoes

Em `Belfort Beauty.html`, o bloco `TWEAK_DEFAULTS` define:

```js
{
  "heroVariant": "b",
  "altSections": true
}
```

Variacoes de hero:

- `a`: beneficio direto.
- `b`: autoridade/15 anos. E a variacao padrao atual.
- `c`: dor/problema.

`altSections` controla se secoes `.bg-warm` mantem fundo bege ou voltam para branco.

## Responsivo

Breakpoints principais em `styles.css`:

- `max-width: 940px`: menu mobile, grids viram 1 ou 2 colunas.
- `max-width: 560px`: servicos em 1 coluna, trust bar em 1 coluna, footer em 1 coluna.

## Pontos de Atencao

- Nao ha Git inicializado neste diretorio.
- Nao ha scripts de teste/build.
- A pagina depende de CDN para fontes, React, ReactDOM e Babel. Sem internet, o conteudo principal carrega, mas fontes e painel de tweaks podem falhar.
- O ano do footer esta como 2025.
- O documento de copy tem FAQ e secoes extras que ainda nao estao implementadas na landing.

## Proximos Passos Recomendados

1. Validar telefone, endereco, horario e texto juridico/comercial com o cliente.
2. Preencher slots faltantes de servicos com imagens reais.
3. Decidir se a landing deve incluir FAQ e os servicos extras citados no documento de copy.
4. Adicionar schema `LocalBusiness`/`BeautySalon` se a pagina for publicada para SEO local.
5. Se o projeto for evoluir, inicializar Git e criar uma estrategia simples de deploy estatico.
