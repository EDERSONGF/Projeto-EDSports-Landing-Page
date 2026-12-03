# EDSports — Landing Page

Página única (landing page) para apresentar a proposta de representação e agenciamento de carreira esportiva da EDSports.

Projeto de front-end com HTML, CSS e JavaScript puros: sem build, sem dependências e sem framework. Basta abrir o `index.html` no navegador.

## Stack

- **HTML5** — estrutura semântica, `lang="pt-BR"`, metatags de descrição e Open Graph.
- **CSS3** — variáveis de tema, Flexbox, Grid, media queries (breakpoint em 760px) e `prefers-reduced-motion`.
- **JavaScript** — abertura e fechamento do menu em telas pequenas, com atualização de `aria-expanded`/`aria-label`, e ano automático no rodapé.

## Como abrir localmente

1. Baixe ou clone este diretório.
2. Abra `index.html` no navegador (duplo clique) ou sirva a pasta com um servidor estático de sua preferência.

Não é necessário instalar nada, rodar `npm install` ou gerar build.

## Estrutura de arquivos

```
edsports-landing/
├─ index.html          # página única (hero, sobre, atuação, contato)
├─ style.css           # estilos, responsividade e movimento reduzido
├─ script.js           # menu responsivo e ano do rodapé
└─ assets/
   └─ images/
      └─ estadio.jpg   # imagem de fundo do hero
```

## Seções da página

| Seção | Âncora | Conteúdo |
|---|---|---|
| Hero | `#inicio` | Chamada principal e CTA para a atuação |
| Sobre | `#sobre` | Apresentação da atuação da EDSports |
| Atuação | `#atuacao` | Cards de Representação e Agenciamento |
| Contato | `#contato` | Aviso de canais em preparação |

## O que ainda é placeholder

- **Canais de contato:** WhatsApp e Instagram ainda não foram definidos. A seção de contato informa que os canais estão em preparação, sem link clicável, sem número, sem `href="#"` e sem `mailto`. O ponto de substituição está comentado em `index.html`, na seção `#contato`.
- **Favicon:** o projeto não tem ícone. Será definido junto da identidade visual.
- **Textos institucionais:** a descrição detalhada dos serviços depende de conteúdo final aprovado.

## Página publicada

<https://edersongf.github.io/Projeto-EDSports-Landing-Page/>

## Estado atual

- Layout responsivo com breakpoint em 760px. Verificado em navegador real na largura de desktop (1000px): sem rolagem horizontal, sem erro de console, sem requisição quebrada. O breakpoint móvel (até 760px) foi conferido no CSS e o comportamento do menu foi exercitado por script (abre, fecha e atualiza `aria-expanded`/`aria-label`); **a conferência visual em 360px ainda depende de um aparelho ou janela estreita**.
- Menu com `aria-expanded`, `aria-label` e foco visível; `prefers-reduced-motion` respeitado.
- Open Graph (`og:type`, `og:title`, `og:description`, `og:url`, `og:image`, `og:locale`) e `twitter:card` configurados no `<head>`, já servidos pela versão publicada. A imagem de `og:image` responde 200 (1376×742 px).
- Lighthouse na página publicada: **acessibilidade 100, boas práticas 100, SEO 100**.
- A versão publicada acompanha este diretório (commit `34b881e` em `main`).

## Observações

- Nenhum número de WhatsApp, perfil de Instagram, e-mail, endereço, preço, depoimento ou resultado é exibido.
- Não há formulário de contato; isso está fora do escopo atual.
- Não há licença definida para reutilização de textos, marca ou imagens. A origem e a autorização da imagem do hero devem ser confirmadas antes de qualquer uso comercial.
