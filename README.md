# Kit Reset · Protein House

Landing page do **Kit Reset**, o protocolo de 5 dias da Protein House POA (5 bebidas funcionais com chá verde, chá preto, hibisco e malva). A página apresenta o produto e leva o visitante a fazer o pedido pelo WhatsApp.

Não tem build, dependências nem servidor: o único recurso externo são as fontes do Google Fonts.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [index.html](index.html) | Estrutura e textos da página. |
| [styles.css](styles.css) | Todo o visual: cores, fontes, layout e animações. |
| [script.js](script.js) | Configuração (`CONFIG`) e comportamento: links do WhatsApp, vídeo, abas, FAQ e rastreamento. |
| [assets/](assets/) | Imagens e vídeo, organizados por tipo (veja abaixo). |

### Pasta `assets`

| Pasta | O que tem |
| --- | --- |
| `assets/video/` | `reset.mp4`, o vídeo de apresentação do kit. |
| `assets/img/site/` | Recortes usados na página: `hero-kit.jpg` (topo), `garrafas.jpg` (chamada final) e `dia-1.webp` a `dia-5.webp` (uma garrafa por dia na linha do tempo, recortadas de `garrafas.jpg` com fundo transparente). |
| `assets/img/depoimentos/` | `feedback-01.jpeg` a `feedback-07.jpeg`, os feedbacks do carrossel, na ordem em que aparecem. |
| `assets/img/logo/` | `logo.jpeg`, o logo original da Protein House. A página usa o recorte `assets/img/site/logo.jpg` (topo, rodapé e ícone da aba). |
| `assets/img/stories/` | Artes verticais (900 × 1600) para stories e status. Não aparecem na página. |
| `assets/img/feed/` | Artes quadradas (1254 × 1254) para o feed. Não aparecem na página. |

Os recortes de `site/` foram feitos a partir de `stories/kit-reset-5-dias.jpeg` e `feed/seu-reset-comeca-agora.jpeg`.

## Como ver a página

Abra o `index.html` no navegador (duplo clique). Se preferir um servidor local:

```bash
npx serve .
# ou
python -m http.server 8000
```

## Como editar o conteúdo

Quase tudo que muda com frequência está no objeto `CONFIG`, no começo do [script.js](script.js):

| Campo | O que faz |
| --- | --- |
| `whatsapp` | Número que recebe os pedidos, só dígitos, no formato internacional (`55` + DDD + número). |
| `message` | Mensagem que já chega escrita na conversa do WhatsApp. |
| `price` | Preço em reais, sem centavos. Aparece só na chamada final da página. |
| `videoSrc` | Caminho do vídeo (ex.: `'reset.mp4'`). Vazio = sem vídeo. |
| `videoPoster` | Imagem de capa do vídeo (opcional). |
| `showVideoPlaceholder` | Sem vídeo: `true` mostra o bloco "vídeo chegando em breve", `false` esconde a seção inteira. |
| `deliveryArea`, `pickup`, `deliveryTime` | Textos da faixa de entrega na seção "Como chega até você". |

Os demais textos (títulos, benefícios, FAQ, história) ficam no [index.html](index.html), em seções marcadas por comentários: `HERO`, `01 · O QUE É`, `VÍDEO`, `02 · COMO VOCÊ VAI RECEBER`, `03 · PRA QUE SERVE`, `04 · COMO CHEGA ATÉ VOCÊ`, `HISTÓRIA`, `FAQ`, `CTA FINAL` e `RODAPÉ`.

As cores, fontes e raios de borda são variáveis CSS no bloco `TOKENS`, no topo do [styles.css](styles.css).

### Botões do WhatsApp

Qualquer link com o atributo `data-wa` vira um botão de WhatsApp automaticamente: o script preenche o `href` com o número e a mensagem do `CONFIG`. O valor do atributo identifica o botão nos relatórios (`topo`, `hero`, `video`, `feedback`, `passo-1`, `final`, `rodape`, `barra-fixa`).

Para um botão mandar uma mensagem diferente da padrão, adicione `data-msg`:

```html
<a class="btn btn--primary" data-wa="promo" data-msg="Oi! Quero o Kit Reset da promoção" href="#">Pedir</a>
```

### Trocar o vídeo

O vídeo atual é o `assets/video/reset.mp4`. Para trocar, substitua o arquivo por outro com o mesmo nome (formato vertical, 9:16, MP4) ou salve com outro nome e ajuste `videoSrc`. Para mostrar uma capa antes do play, coloque uma imagem em `assets/img/site/` e preencha `videoPoster` com o caminho dela.

### Adicionar ou trocar feedbacks

A seção "Feedback de clientes" é um carrossel com as imagens de `assets/img/depoimentos/`. Cada imagem é um bloco `<li class="fb-slide">` na seção `FEEDBACK (carrossel)` do [index.html](index.html).

Para adicionar um feedback, salve a imagem na pasta (ex.: `feedback-08.jpeg`), copie um bloco `fb-slide` e ajuste os dois caminhos, o `width`, o `height` e o texto alternativo (`alt`), que deve resumir o que a cliente escreveu. A ordem dos blocos é a ordem do carrossel. As duas frases em destaque abaixo do carrossel foram copiadas das imagens 01 e 02.

## Rastreamento

A página não instala nenhuma ferramenta de métricas, mas já dispara eventos para as que estiverem presentes: `dataLayer` (GTM), `gtag` (GA4) e `fbq` (Meta Pixel). Basta colar o snippet da ferramenta no `<head>`.

| Evento | Quando dispara | Parâmetros |
| --- | --- | --- |
| `click_whatsapp` | Clique em qualquer botão de WhatsApp. No Meta Pixel vira `Contact`. | `botao`, `origem` |
| `click_instagram` | Clique no link do Instagram no rodapé. | |
| `video_play` | Primeira vez que o vídeo é reproduzido. | |
| `select_forma_de_tomar` | Troca de aba em "como tomar". | `forma` |
| `feedback_carrossel` | Clique nas setas do carrossel de feedbacks. | `direcao` |
| `open_faq` | Abertura de uma pergunta do FAQ. | `pergunta` |
| `scroll_50`, `scroll_90` | Rolagem até 50% e 90% da página. | |

O parâmetro `origem` vem da URL: usa `utm_content` e, na falta dele, `utm_source`; sem nenhum dos dois, vale `direto`. Para saber de onde vêm os pedidos, divulgue links como:

```
https://SEU-DOMINIO/?utm_source=instagram&utm_content=stories
```

## Publicação

Por ser um arquivo estático, serve em qualquer hospedagem (Netlify, Vercel, GitHub Pages, Cloudflare Pages ou um servidor comum): envie a pasta inteira (`index.html`, `styles.css`, `script.js` e `assets/`).

Antes de publicar:

- [ ] Conferir `whatsapp`, `price` e os textos de entrega no `CONFIG`.
- [ ] Criar a imagem de compartilhamento (1200 × 630 px) e ativar a tag `og:image` no `<head>`, que está comentada, trocando `SEU-DOMINIO` pelo endereço real. A URL precisa ser absoluta.
- [ ] Conferir se o vídeo toca no celular.
- [ ] Instalar o snippet de métricas, se for usar.
- [ ] Testar um botão de WhatsApp no celular.

## Observações

- **Sem JavaScript**, o conteúdo aparece normalmente, mas os botões de WhatsApp não funcionam, porque os links são montados pelo script.
- O preço também está escrito no HTML (`<span data-price>50</span>`) como valor inicial e é substituído pelo `CONFIG.price` quando a página carrega. Ao mudar o preço, basta alterar o `CONFIG`.
- As animações respeitam a preferência `prefers-reduced-motion` do sistema.
- Todas as imagens da página vêm das artes da pasta `assets`; os únicos desenhos em SVG são os ícones.
