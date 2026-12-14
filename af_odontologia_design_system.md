---
name: "AF Odontologia — Design System"
description: "Identidade visual institucional, acolhedora e contemporânea para a clínica AF Odontologia, com foco em confiança clínica, clareza e conversão."
---

## Overview

A linguagem visual da **AF Odontologia** combina rigor clínico, acolhimento humano e sofisticação contemporânea. O sistema foi projetado para transmitir credibilidade imediata a novos pacientes em busca de cuidados odontológicos em Fortaleza, equilibrando amplo espaço em branco, tipografia geométrica limpa e pontos focais em coral para ações de agendamento via WhatsApp.

O estilo segue uma abordagem **Minimalista Corporativa Contemporânea**: superfícies brancas e luminosas, hierarquia tipográfica clara, fotografia editorial natural e microinterações discretas.

## Colors

A paleta respeita rigorosamente as três cores institucionais da marca: **Azul Institucional (`#0E359D`)** como base de autoridade e confiança, **Branco (`#FFFFFF`)** para leveza e limpeza clínica, e **Coral (`#FF606A`)** reservado estrategicamente para botões de conversão, ícones de destaque e detalhes de atenção.

- **Primary (`#0E359D`):** Cor predominante para títulos de destaque, seções institucionais, rodapé e botões secundários.
- **Coral (`#FF606A`):** Cor de acabamento e destaque para CTAs principais ("Agende sua consulta"), marcadores sutis e ícones de ênfase. Usa texto escuro (`#001551`) para garantir contraste WCAG AA sobre o coral vibrante.
- **Surface (`#FFFFFF` / `#FAFCFE`):** Fundos claros que garantem respiração visual e leitura confortável.

```yaml
colors:
  primary: "#0E359D"
  on-primary: "#FFFFFF"
  primary-deep: "#001551"
  on-primary-deep: "#FFFFFF"
  primary-container: "#DCE1FF"
  on-primary-container: "#001551"
  primary-soft: "#EFEFFF"
  on-primary-soft: "#0E359D"
  coral: "#FF606A"
  on-coral: "#001551"
  coral-soft: "#FFEDEC"
  on-coral-soft: "#680015"
  surface: "#FFFFFF"
  on-surface: "#191C1E"
  surface-subtle: "#FAFCFE"
  on-surface-subtle: "#191C1E"
  surface-container: "#EFF1F3"
  on-surface-container: "#191C1E"
  on-surface-muted: "#444749"
  outline: "#C4C7C9"
  outline-subtle: "#E0E3E5"
  whatsapp: "#128C7E"
  on-whatsapp: "#121212"
```

## Typography

A estratégia tipográfica une **Wix Madefor Display** para títulos e chamadas de impacto com **Instrument Sans** para textos corridos, descrições de tratamentos e botões, garantindo legibilidade impecável em telas móveis e desktops. **Spline Sans Mono** é reservada para dados numéricos e rótulos técnicos quando necessário.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

O layout adota uma abordagem **mobile-first** com grade fluida em smartphones (`16px` a `20px` de margem lateral) e container centralizado em telas maiores (`max-w-6xl` / `1152px`). A escala de espaçamento segue múltiplos de `4px` e `8px`, mantendo separação generosa entre seções (`48px` a `80px`) para evitar poluição visual e destacar cada bloco de conteúdo.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  section: 72px
```

## Elevation & Depth

A profundidade é construída com **superfícies tonais limpas**, bordas sutis (`outline-subtle`) e sombras ambientes suaves em azul institucional de baixíssima opacidade. Cartões permanecem leves sobre fundos brancos ou `surface-subtle`, sem bordas pesadas ou efeitos de vidro excessivos.

## Shapes

Cantos arredondados suaves reforçam o caráter acolhedor da clínica. Cartões usam `rounded-xl` (`16px`), imagens em destaque usam `rounded-2xl` (`24px`), e botões principais de agendamento usam `rounded-full` para convite tátil imediato.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

As transições são rápidas, suaves e discretas, animando apenas `transform`, `opacity` e `color`. Botões respondem ao toque/hover em `150ms`, enquanto blocos de conteúdo surgem suavemente durante a rolagem em `400ms` com desaceleração natural, respeitando `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

A comunicação da AF Odontologia é **acolhedora, clara e ética**, escrita em português do Brasil com tom próximo e profissional. Evita jargões técnicos excessivos e promessas exageradas. Títulos usam sentence case natural, e chamadas para ação utilizam verbos claros voltados ao agendamento ("Agende sua consulta", "Quero agendar minha consulta", "Como chegar").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
